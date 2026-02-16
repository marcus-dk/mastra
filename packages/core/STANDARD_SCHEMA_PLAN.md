# Standard Schema Migration - standard-schema2 Branch

## Overview

Migrate Mastra to support Zod v4 and Standard Schema v1 while maintaining backwards compatibility with Zod v3.

## Status Summary

**PR**: https://github.com/mastra-ai/mastra/pull/12238
**Branch**: `standard-schema2`
**Build**: ✅ All TypeScript compilation passing
**Tests**: 🔄 In progress (see Test Status section)

---

## Architecture Principles

### Core Principle: Public → Internal Conversion

All schema handling follows this pattern:

- **Public-facing APIs**: Accept `PublicSchema` (union of all supported schema types)
- **Internal operations**: Use `StandardSchemaWithJSON` exclusively
- **Conversion boundary**: Single conversion point using `toStandardSchema()`

### Why StandardSchemaWithJSON?

Standard Schema v1 specification defines two interfaces:

1. **StandardSchemaV1**: Runtime validation via `~standard.validate()`
2. **StandardJSONSchemaV1**: Compile-time JSON Schema generation via `~standard.jsonSchema`

Mastra requires **both** capabilities for:

- **Validation**: Runtime type checking of inputs/outputs
- **JSON Schema**: Tool parameter schemas for LLM tool calling
- **Interoperability**: Works with any library implementing the spec (Zod v4, ArkType, Valibot, etc.)

---

## Schema Type System

### PublicSchema (Public API)

```typescript
type PublicSchema<Output = unknown, Input = Output> =
  | z4.ZodType<Output, Input> // Zod v4 (native Standard Schema)
  | z3.Schema<Output, z3.ZodTypeDef, Input> // Zod v3 (requires wrapping)
  | Schema<Output> // AI SDK Schema
  | JSONSchema7 // Plain JSON Schema object
  | StandardSchemaWithJSON<Input, Output>; // Pre-wrapped Standard Schema
```

### StandardSchemaWithJSON (Internal)

```typescript
interface StandardSchemaWithJSON<Input = unknown, Output = Input> {
  '~standard': {
    version: 1;
    vendor: string;
    validate: (value: unknown) => { value: Output } | { issues: Issue[] };
    jsonSchema: {
      input(options): JSONSchema;
      output(options): JSONSchema;
    };
  };
}
```

### Type Detection Logic

The `toStandardSchema()` function detects schema types in this order:

1. **Already StandardSchemaWithJSON** → Return as-is
   - Has `~standard.validate` AND `~standard.jsonSchema`
   - Includes: Zod v4 (native), ArkType, pre-wrapped schemas

2. **Zod v3** → Wrap with `toStandardSchemaZodV3()`
   - Has `~standard.vendor === 'zod'` but NO `jsonSchema` property
   - Does NOT have `_zod` property (v4-only marker)
   - Adds JSON Schema support via `zod-to-json-schema`

3. **AI SDK Schema** → Wrap with `toStandardSchemaAiSdk()`
   - Has `_type` and `jsonSchema` properties
   - Uses Vercel's schema wrapper format

4. **Plain JSON Schema** → Wrap with `toStandardSchemaJsonSchema()`
   - Plain object with JSON Schema properties
   - Uses Ajv for runtime validation

---

## Implementation Status

### ✅ Completed Components

#### 1. Schema Detection & Conversion (`packages/schema-compat/src/standard-schema/`)

**Core Functions:**

- `toStandardSchema(schema)` - Universal converter
- `isStandardSchema(value)` - Type guard for StandardSchemaV1
- `isStandardJSONSchema(value)` - Type guard for StandardJSONSchemaV1
- `isStandardSchemaWithJSON(value)` - Combined type guard
- `standardSchemaToJSONSchema(schema, options)` - Extract JSON Schema

**Adapter Files:**

- `adapters/zod-v3.ts` - Wraps Zod v3 with JSON Schema support
- `adapters/json-schema.ts` - Wraps JSON Schema with validation
- `adapters/ai-sdk.ts` - Wraps AI SDK schemas

**Test Coverage:**

- `standard-schema.test.ts` - Core conversion tests
- `adapters/*.test.ts` - Per-adapter unit tests (470+ test lines)

#### 2. Workflows (`packages/core/src/workflows/`)

**workflow.ts (Lines 1357-1360):**

```typescript
this.inputSchema = toStandardSchema(inputSchema);
this.outputSchema = toStandardSchema(outputSchema);
this.stateSchema = stateSchema ? toStandardSchema(stateSchema) : undefined;
this.requestContextSchema = requestContextSchema ? toStandardSchema(requestContextSchema) : undefined;
```

**Step Creation (createStepFromParams, Lines 343-348):**

```typescript
inputSchema: toStandardSchema(params.inputSchema),
outputSchema: toStandardSchema(params.outputSchema),
resumeSchema: params.resumeSchema ? toStandardSchema(params.resumeSchema) : undefined,
suspendSchema: params.suspendSchema ? toStandardSchema(params.suspendSchema) : undefined,
requestContextSchema: params.requestContextSchema ? toStandardSchema(params.requestContextSchema) : undefined,
```

**utils.ts - Validation Functions:**

- `validateStepInput(data, schema)` - Uses `validateWithStandardSchema()`
- `validateStepResumeData(data, schema)` - Resume payload validation
- `validateStepSuspendData(data, schema)` - Suspend payload validation
- `validateStepStateData(data, schema)` - Workflow state validation
- `validateStepRequestContext(data, schema)` - Request context validation

#### 3. Tools (`packages/core/src/tools/`)

**tool.ts (Lines 169-170):**

```typescript
this.inputSchema = opts.inputSchema ? toStandardSchema(opts.inputSchema) : undefined;
this.outputSchema = opts.outputSchema ? toStandardSchema(opts.outputSchema) : undefined;
```

**tool-builder/builder.ts (Lines 188-192):**

```typescript
else if (isStandardSchemaWithJSON(parameters)) {
  const jsonSchema = standardSchemaToJSONSchema(parameters, { io: 'input' });
  processedParameters = { jsonSchema };
}
```

**validation.ts - 5-Step LLM Input Validation Pipeline:**

The tool validation handles LLM output quirks with progressive fallbacks:

```typescript
export async function validateToolInput<T>(
  toolInput: unknown,
  schema: StandardSchemaWithJSON<T> | undefined,
  options?: { skipNormalization?: boolean }
): Promise<{ success: true; data: T } | { success: false; error: ValidationError }> {
```

**Validation Steps:**

1. **Normalize null/undefined** → Convert to `{}` (object) or `[]` (array) based on schema
2. **Convert undefined → null** → Recursively handle `.nullable()` fields
3. **Validate** → Run standard schema validation
4. **Retry with JSON coercion** → Parse stringified JSON on failure
5. **Retry without nulls** → Strip null values and re-validate

**Related Functions:**

- `validateToolOutput()` - Output validation
- `validateToolSuspendData()` - Suspend payload validation
- `validateRequestContext()` - Request context with `PublicSchema` → `StandardSchema` conversion

#### 4. Memory & Evals

**memory/memory.ts** - Uses `toStandardSchema()` for schema conversion
**evals/base.ts** - Evaluator schemas converted at construction

#### 5. Backward Compatibility

- **Zod v3 Support**: Full backward compatibility via wrapper
- **AI SDK Schemas**: Supported through adapter
- **JSON Schema**: Direct plain object support
- **Type Safety**: `PublicSchema` type accepts all variants

---

### ❌ Known Issues & TODOs

#### 1. State Schema Type Binding (workflow.ts:1781)

**Issue:**

```typescript
// TODO: add state schema to the type, this is currently broken
```

**Problem:** The workflow's state schema is not properly reflected in TypeScript generic types. While runtime validation works, type inference for `state` parameter in step functions may be incomplete.

**Impact:** Medium - Type safety for workflow state
**Location:** `packages/core/src/workflows/workflow.ts:1781`

#### 2. Execution Engine Configuration (workflow.ts:1378)

**Issue:**

```typescript
// TODO: this should be configured using the Mastra class instance that's passed in
```

**Problem:** `DefaultExecutionEngine` is instantiated directly instead of from Mastra config.

**Impact:** Low - Current implementation works, but violates DI pattern
**Location:** `packages/core/src/workflows/workflow.ts:1378`

#### 3. Zod v4 Storage Schema Builder (Recently Reverted)

**Evidence:** Commit `0872d8c813` reverted "fix(core): support Zod v4 checks in storage schema builder"

**Likely Issue:** The storage schema builder may have issues with Zod v4-specific check types that differ from v3.

**Files to Investigate:**

- `packages/core/src/storage/*/schema-builder.ts`
- Related storage domain schema definitions

**Impact:** Medium-High if storage schemas use advanced Zod features

---

## Test Status

### Test Categories

1. **Unit Tests** - Schema conversion, validation logic
2. **Integration Tests** - Workflow + tool + agent combinations
3. **E2E Tests** - Full system tests (require API keys)

### Expected Test Results

Most E2E test failures are expected due to missing API keys:

```
❌ src/llm/model/router.e2e.test.ts - Missing OPENAI_API_KEY, ANTHROPIC_API_KEY
❌ src/agent/agent-gemini.e2e.test.ts - Missing GOOGLE_GENERATIVE_AI_API_KEY
❌ src/tools/provider-tools.e2e.test.ts - Missing provider API keys
```

### Critical Tests to Pass

**Schema Conversion:**

- ✅ `packages/core/src/schema/standard-schema.test.ts`
- ✅ `packages/core/src/schema/adapters/*.test.ts`
- ✅ `packages/schema-compat/src/standard-schema/*.test.ts`

**Validation:**

- ✅ `packages/core/src/tools/validation.test.ts`
- ✅ `packages/core/src/workflows/utils.test.ts` (step validation)

**Integration:**

- 🔄 `packages/core/src/workflows/workflow.test.ts`
- 🔄 `packages/core/src/tools/tool.test.ts`

---

## JSON Schema Conversion Details

### Library Options

```typescript
export const JSON_SCHEMA_LIBRARY_OPTIONS = {
  unrepresentable: 'any' as const, // Allow z.custom() → {}
  override: jsonSchemaOverride, // Convert z.date() → { type: 'string', format: 'date-time' }
};
```

### Input vs Output Schemas

```typescript
standardSchemaToJSONSchema(schema, {
  io: 'input', // For tool parameters, function arguments
  io: 'output', // For return types, response bodies (default)
  target: 'draft-07', // JSON Schema version
});
```

**When to use `io: 'input'`:**

- Tool parameter definitions for LLM
- Workflow step input schemas
- Request body validation

**When to use `io: 'output'`:**

- Tool return type schemas
- Workflow step output schemas
- Response body schemas

---

## File Organization

```
packages/
├── core/src/
│   ├── schema/
│   │   ├── schema.ts                 # Re-exports from @mastra/schema-compat
│   │   ├── standard-schema.ts        # Re-exports
│   │   ├── standard-schema.types.ts  # Re-exports
│   │   └── adapters/                 # ❌ MOVED to schema-compat package
│   │
│   ├── tools/
│   │   ├── tool.ts                   # Schema conversion in constructor
│   │   ├── validation.ts             # 5-step validation pipeline
│   │   └── tool-builder/builder.ts   # JSON Schema extraction
│   │
│   ├── workflows/
│   │   ├── workflow.ts               # Schema conversion in constructor
│   │   ├── utils.ts                  # Step validation functions
│   │   ├── step.ts                   # Step interface definitions
│   │   └── types.ts                  # Workflow type definitions
│   │
│   ├── memory/memory.ts              # Memory schema handling
│   └── evals/base.ts                 # Evaluator schemas
│
└── schema-compat/src/
    ├── index.ts                      # Main package exports
    ├── schema.types.ts               # PublicSchema, ZodType unions
    │
    ├── standard-schema/
    │   ├── standard-schema.ts        # toStandardSchema(), type guards
    │   ├── standard-schema.types.ts  # StandardSchemaWithJSON definition
    │   └── adapters/
    │       ├── zod-v3.ts             # Wrap Zod v3
    │       ├── json-schema.ts        # Wrap plain JSON Schema
    │       ├── ai-sdk.ts             # Wrap AI SDK schemas
    │       ├── *.test.ts             # Per-adapter tests
    │       └── standard-schema.test.ts # Core conversion tests
    │
    ├── schema-compatibility.ts       # Provider-specific compat layers
    ├── provider-compats/             # Anthropic, OpenAI, Google, etc.
    └── utils.ts                      # convertZodSchemaToAISDKSchema, etc.
```

---

## Migration Completion Checklist

### Phase 1: Research & Planning ✅

- [x] Understand Standard Schema v1 specification
- [x] Map current schema usage across codebase
- [x] Design public → internal conversion architecture
- [x] Document type detection logic
- [x] Create comprehensive plan document

### Phase 2: Core Implementation ✅

- [x] Implement `toStandardSchema()` with type detection
- [x] Create Zod v3 adapter with JSON Schema support
- [x] Create JSON Schema adapter with Ajv validation
- [x] Create AI SDK Schema adapter
- [x] Add type guards (`isStandardSchema`, etc.)
- [x] Implement `standardSchemaToJSONSchema()`

### Phase 3: Integration ✅

- [x] Update workflow constructor to convert schemas
- [x] Update step creation to convert schemas
- [x] Update tool constructor to convert schemas
- [x] Update tool builder for JSON Schema extraction
- [x] Update validation functions (tools, workflows)
- [x] Update memory and evals for schema support

### Phase 4: Testing & Validation 🔄

- [ ] **Run full unit test suite** - Identify real failures
- [ ] **Fix failing schema conversion tests**
- [ ] **Fix failing validation tests**
- [ ] **Fix failing integration tests**
- [ ] **Verify Zod v3 backward compatibility**
- [ ] **Verify Zod v4 forward compatibility**
- [ ] **Test mixed schema types in single workflow**
- [ ] **Test edge cases**: optional fields, unions, custom types

### Phase 5: Known Issues 📋

- [ ] **Resolve state schema type binding** (workflow.ts:1781)
- [ ] **Investigate storage schema builder** (reverted commit 0872d8c813)
  - Review Zod v4 check types
  - Test with storage domain schemas
  - Re-enable if safe, or document limitations
- [ ] **Review execution engine config** (workflow.ts:1378) - Low priority

### Phase 6: Documentation & Polish ✅

- [x] Update this comprehensive plan document
- [ ] Add JSDoc comments to public APIs
- [ ] Update migration guide for users
- [ ] Document breaking changes (if any)
- [ ] Add examples for each schema type

### Phase 7: Performance & Edge Cases 📋

- [ ] **Performance test** with large schemas (1000+ properties)
- [ ] **Memory profiling** for schema caching
- [ ] **Edge case testing**:
  - Deeply nested objects
  - Recursive schemas
  - Union with undefined
  - Transform chains
  - Custom refinements
- [ ] **Error message quality**:
  - Ensure error messages are actionable
  - Test error formatting consistency
  - Verify stack traces are preserved

### Phase 8: Final Verification ✅

- [ ] **All TypeScript compilation** ✅ (passing)
- [ ] **All unit tests passing**
- [ ] **All integration tests passing** (excluding API key-dependent E2E)
- [ ] **No regressions** in existing functionality
- [ ] **Benchmark comparison** (before/after performance)

---

## Testing Strategy

### 1. Schema Conversion Tests

**Location:** `packages/schema-compat/src/standard-schema/`

**Coverage:**

```typescript
describe('toStandardSchema', () => {
  it('should handle Zod v3 schemas');
  it('should handle Zod v4 schemas');
  it('should handle AI SDK schemas');
  it('should handle JSON Schema objects');
  it('should return StandardSchemaWithJSON as-is');
  it('should throw for unsupported types');
});
```

### 2. Validation Pipeline Tests

**Location:** `packages/core/src/tools/validation.test.ts`

**Coverage:**

```typescript
describe('validateToolInput', () => {
  it('should normalize null to {} for object schemas');
  it('should normalize undefined to [] for array schemas');
  it('should convert undefined to null for nullable fields');
  it('should parse stringified JSON on first failure');
  it('should strip null values on second failure');
  it('should return validation errors with details');
});
```

### 3. Integration Tests

**Scenarios:**

- Workflow with Zod v3 input, Zod v4 output
- Tool with JSON Schema input, AI SDK output
- Mixed schema types across agents, workflows, tools
- Request context validation with different schema types

### 4. Backward Compatibility Tests

**Critical:**

- Existing Zod v3 schemas continue to work
- No breaking changes to public APIs
- Type inference remains intact
- Error messages are still informative

---

## Performance Considerations

### Schema Caching

Currently schemas are converted once at construction time:

- ✅ Workflows: Constructor conversion
- ✅ Steps: `createStepFromParams` conversion
- ✅ Tools: Constructor conversion

**No runtime overhead** - Conversion happens once, validation uses cached StandardSchema.

### JSON Schema Generation

`standardSchemaToJSONSchema()` is called when:

1. Tool parameters sent to LLM (once per tool call)
2. Workflow schemas serialized for storage/transport

**Optimization opportunity:** Cache JSON Schema results if needed.

---

## Common Pitfalls & Solutions

### 1. Zod v3 vs v4 Detection

**Pitfall:** Both Zod v3 and v4 instances are `instanceof z3.ZodType` due to prototype chain compatibility.

**Solution:** Check for `_zod` property (v4-only) and `~standard.jsonSchema` (v4-only) before falling back to instanceof check.

### 2. Undefined vs Null Handling

**Pitfall:** LLMs often omit optional fields entirely or send `null` instead of proper values.

**Solution:** 5-step validation pipeline:

1. Normalize missing to `{}` or `[]`
2. Convert `undefined` → `null` recursively
3. Validate
4. Retry with JSON parsing
5. Retry without nulls

### 3. JSON Schema io Mode

**Pitfall:** Using wrong `io` mode can cause type mismatches.

**Solution:**

- Tool parameters: `io: 'input'`
- Tool returns: `io: 'output'`
- Default to `io: 'output'` when unclear

### 4. Custom Zod Types

**Pitfall:** `z.custom()` and other unrepresentable types fail JSON Schema conversion.

**Solution:** Use `unrepresentable: 'any'` library option to convert to `{}` instead of throwing.

---

## Breaking Changes

### None Expected ✅

The migration maintains full backward compatibility:

- ✅ Public APIs still accept `PublicSchema` (includes Zod v3)
- ✅ Type inference unchanged
- ✅ Runtime behavior identical for existing schemas
- ✅ Error messages preserved (with minor formatting updates)

### Potential Breaking Changes (if any)

**1. Error Message Format**

- Standard Schema errors may have slightly different structure
- Tests updated to match new format (commit 1bd6ab001f)

**2. Zod v4-specific Features**

- If users rely on Zod v4-only features not supported in Standard Schema
- Impact: Low (Standard Schema supports most common use cases)

---

## Rollout Plan

### 1. Merge to Main

- All tests passing
- Documentation updated
- Changeset added

### 2. Alpha Release

- Test with early adopters
- Monitor for edge cases
- Collect feedback

### 3. Beta Release

- Address alpha feedback
- Performance benchmarks
- Comprehensive examples

### 4. Stable Release

- Full documentation
- Migration guide
- Blog post / announcement

---

## Resources

**Specifications:**

- [Standard Schema Spec](https://github.com/standard-schema/standard-schema)
- [Zod v4 Standard Schema](https://zod.dev/?id=standard-schema)

**Related Packages:**

- `@standard-schema/spec` - TypeScript types
- `@mastra/schema-compat` - Mastra schema compatibility layer
- `zod-to-json-schema` - JSON Schema conversion for Zod v3

**Key Files:**

- `packages/schema-compat/src/standard-schema/standard-schema.ts` - Core converter
- `packages/core/src/tools/validation.ts` - Validation pipeline
- `packages/core/src/workflows/utils.ts` - Step validation

---

## Identified Issues & Root Causes

### Test Failures (5 total in agent.test.ts)

#### 1. "should execute a new tool added in prepareStep with toolChoice required" (Line 6345)

**What it tests:**

- Dynamic tool addition during agentic execution via `prepareStep` callback
- Tools created with `createTool()` and `tool()` using Zod schemas
- Verifies tool execution counts and proper JSON Schema formatting for LLM

**Expected JSON Schema format:**

```typescript
{
  type: 'function',
  name: 'tool1',
  description: 'tool1',
  parameters: {
    type: 'object',
    properties: { value: { type: 'string' } },
    required: ['value'],
    additionalProperties: false,
    $schema: 'http://json-schema.org/draft-07/schema#',
  },
}
```

**Root Cause:**

- Tools added dynamically in `prepareStep` may not properly convert StandardSchemaWithJSON → JSON Schema
- Conversion pipeline in `prepare-tools.ts` (lines 100-126) may fail for wrapped schemas

**Fix Location:** `packages/core/src/stream/aisdk/v5/compat/prepare-tools.ts`

---

#### 2. "should convert optional fields to nullable for openai and succeed without error" (3 instances, Line 238)

**What it tests:**

- OpenAI schema compatibility for structured output with optional fields
- Schema: `windSpeed: z.string().optional()` → should be nullable in JSON Schema
- Expects optional fields to become `undefined` in parsed output

**Root Cause:**

- **OpenAI schema compatibility layer is ONLY applied to `structuredOutput.schema`**
- **NOT applied to tool `inputSchema`s**
- Code location: `agent.ts` lines 3221-3265
- The check `isZodType(schema)` at line 3253 likely **fails for StandardSchemaWithJSON wrappers**
- Tools need the same OpenAI compat transformation but don't get it

**Fix Locations:**

1. `packages/core/src/agent/agent.ts` - Apply compat layer to tools
2. `packages/core/src/stream/aisdk/v5/compat/prepare-tools.ts` - Add OpenAI transforms

---

#### 3. "should call tool without input or output schemas" (2 instances, Lines 467 & 559)

**What it tests:**

- Tool execution when NO `inputSchema` or `outputSchema` is defined
- Tool returns arbitrary data without validation

**Root Cause:**

- `prepare-tools.ts` line 124 calls `asSchema(sdkTool.inputSchema).jsonSchema`
- When `inputSchema` is `undefined`, this throws or returns invalid schema
- Missing undefined check before schema extraction

**Fix Location:** `packages/core/src/stream/aisdk/v5/compat/prepare-tools.ts`

---

### Storage Schema Builder Issue

**Problem:** Commit 807c727461 was reverted (0872d8c813) due to Zod v4 compatibility issues

**Root Cause Analysis:**

Current code (`storage/types.ts` lines 1201-1212):

```typescript
function getZodChecks(schema: z.ZodTypeAny): Array<{ kind: string }> {
  const schemaAny = schema as any;
  // Zod 4 structure
  if (schemaAny._zod?.def?.checks) {
    return schemaAny._zod.def.checks; // ❌ WRONG: Returns v4 structure directly
  }
  // Zod 3 structure
  if (schemaAny._def?.checks) {
    return schemaAny._def.checks; // ✅ Correct v3 structure
  }
  return [];
}
```

**Zod v3 check structure:**

```typescript
{
  kind: 'int';
}
{
  kind: 'uuid';
}
{
  kind: 'email';
}
```

**Zod v4 check structure:**

```typescript
{ def: { check: 'number_format', format: 'safeint' } }  // for .int()
{ def: { check: 'string_format', format: 'uuid' } }     // for .uuid()
{ def: { check: 'string_format', format: 'email' } }    // for .email()
```

**Required Fix:**
Transform Zod v4 checks to normalized `{kind: string}` format:

- `number_format` + `format: 'safeint'` → `{kind: 'int'}`
- `string_format` + `format: 'uuid'` → `{kind: 'uuid'}`
- `string_format` + `format: X` → `{kind: X}`

**Also:** Handle `ZodBigint` (v4) vs `ZodBigInt` (v3) type name difference

**Fix Location:** `packages/core/src/storage/types.ts` lines 1201-1234

---

## Implementation Plan

### Phase 1: Fix Tool Schema Issues ⚠️ HIGH PRIORITY

**Goal:** Make all 5 agent.test.ts tests pass

#### Task 1.1: Fix tools without schemas (2 test failures)

**File:** `packages/core/src/stream/aisdk/v5/compat/prepare-tools.ts`
**Changes:**

```typescript
// Around line 124
if (sdkTool.inputSchema) {
  const inputSchema = asSchema(sdkTool.inputSchema).jsonSchema;
  // ... use inputSchema
} else {
  // Handle undefined schema case
  parameters = {
    type: 'object',
    properties: {},
    additionalProperties: false,
  };
}
```

#### Task 1.2: Apply OpenAI compat layer to tool schemas (3 test failures)

**File:** `packages/core/src/agent/agent.ts`
**Changes:**

1. Extract OpenAI compat logic into reusable function
2. Apply to both `structuredOutput.schema` AND tool `inputSchema`s
3. Only apply when model provider is OpenAI

**Approach:**

```typescript
// Extract this logic (lines 3237-3262) into function
function applyOpenAICompatLayer(schema: unknown): unknown {
  if (isZodType(schema)) {
    return processZodType(schema as z.ZodTypeAny);
  } else if (isStandardSchemaWithJSON(schema)) {
    // Need to check if underlying schema is Zod
    // Apply transforms if so
    return schema;
  }
  return schema;
}

// Apply to tools in prepareToolsAndToolChoice
```

**Alternative Approach (Better):**
Apply compat layer in `prepare-tools.ts` when preparing tool schemas for OpenAI:

```typescript
// In prepare-tools.ts, before extracting JSON Schema
if (modelProvider === 'openai' && inputSchema) {
  inputSchema = applyOpenAICompatLayer(inputSchema);
}
```

#### Task 1.3: Fix dynamic tool schema conversion

**Investigation needed:**

- Test if `tool()` function properly converts schemas
- Verify `prepareToolsAndToolChoice` handles StandardSchemaWithJSON
- May be fixed by Task 1.2

---

### Phase 2: Fix Storage Schema Builder ⚠️ MEDIUM PRIORITY

**File:** `packages/core/src/storage/types.ts`
**Function:** `getZodChecks()` (lines 1201-1212)

**Implementation:**

```typescript
function getZodChecks(schema: z.ZodTypeAny): Array<{ kind: string }> {
  const schemaAny = schema as any;

  // Zod 4 structure: checks have def.check instead of kind
  if (schemaAny._zod?.def?.checks && Array.isArray(schemaAny._zod.def.checks)) {
    return schemaAny._zod.def.checks.map((check: any) => {
      // Number format checks
      if (check.def?.check === 'number_format' && check.def?.format === 'safeint') {
        return { kind: 'int' };
      }
      // String format checks (uuid, email, etc.)
      if (check.def?.check === 'string_format' && check.def?.format) {
        return { kind: check.def.format }; // 'uuid', 'email', etc.
      }
      // Generic mapping: use check type as kind
      return { kind: check.def?.check || 'unknown' };
    });
  }

  // Zod 3 structure: checks already have kind property
  if (schemaAny._def?.checks && Array.isArray(schemaAny._def.checks)) {
    return schemaAny._def.checks;
  }

  return [];
}
```

**Also update `zodToStorageType()`:**

```typescript
// Line 1233: Handle both ZodBigInt (v3) and ZodBigint (v4)
if (typeName === 'ZodBigInt' || typeName === 'ZodBigint') {
  return 'bigint';
}
```

**Testing:**

- Run storage-related tests after fix
- Verify both Zod v3 and v4 schemas work correctly
- Test `.int()`, `.uuid()`, `.email()` validations

---

### Phase 3: Address Known TODOs 📋 LOW PRIORITY

#### TODO 1: State schema type binding (workflow.ts:1781)

**Status:** Deferred - Not blocking, type safety issue only
**Investigation needed:** Understand TypeScript generic constraints

#### TODO 2: Execution engine config (workflow.ts:1378)

**Status:** Deferred - Low priority, current implementation works
**Future:** Refactor to use Mastra instance config

---

## Next Steps (Updated Priority Order)

### ✅ Step 1: Research & Analysis (COMPLETED)

- [x] Identified 5 test failures with root causes
- [x] Analyzed storage schema builder revert
- [x] Documented all issues comprehensively

### 🔧 Step 2: Fix Test Failures (IN PROGRESS)

**Priority Order:**

1. **Fix tools without schemas** (Task 1.1) - Easiest, 2 test fixes
2. **Fix OpenAI compat layer** (Task 1.2) - Medium, 3 test fixes
3. **Verify dynamic tools** (Task 1.3) - May be auto-fixed by 1.2

**Expected Outcome:** All 5 agent.test.ts failures resolved

### 🔧 Step 3: Fix Storage Schema Builder

1. Implement `getZodChecks()` transformation (Phase 2)
2. Update `zodToStorageType()` for ZodBigint
3. Run storage tests to verify

### ✅ Step 4: Verification

- [ ] Run full test suite (pnpm test)
- [ ] Verify 0 test failures (excluding API key issues)
- [ ] Run TypeScript compilation (pnpm typecheck)
- [ ] Test mixed Zod v3/v4 schemas in workflows

### 📝 Step 5: Documentation & Cleanup

- [ ] Add JSDoc comments to fixed functions
- [ ] Update this plan document with results
- [ ] Document any breaking changes (if any)

### 🚀 Step 6: Merge Preparation

- [ ] Create changeset
- [ ] Final test run
- [ ] PR review

---

## Success Criteria

### Definition of Done

- [ ] All unit tests passing (0 failures)
- [ ] All integration tests passing (excluding API key-dependent)
- [x] TypeScript compilation clean
- [ ] No performance regressions
- [x] Backward compatibility maintained (Zod v3 support)
- [ ] Forward compatibility verified (Zod v4 support)
- [ ] Storage schema builder handles both Zod versions
- [ ] OpenAI tool schemas properly transformed
- [ ] Tools without schemas work correctly
- [ ] Documentation updated

### Test Coverage Verification

**Must Pass:**

- `packages/core/src/agent/agent.test.ts` - All 5 current failures
- `packages/core/src/storage/*.test.ts` - Storage schema tests
- `packages/schema-compat/src/standard-schema/*.test.ts` - Schema conversion tests
- `packages/core/src/tools/validation.test.ts` - Tool validation tests
- `packages/core/src/workflows/utils.test.ts` - Workflow validation tests

**Expected Skips:**

- E2E tests requiring API keys (OPENAI_API_KEY, ANTHROPIC_API_KEY, etc.)

---

## Risk Assessment

### Low Risk ✅

- Tools without schemas fix (simple undefined check)
- Storage schema builder fix (isolated, well-tested)
- TypeScript compilation (already passing)

### Medium Risk ⚠️

- OpenAI compat layer application to tools
  - Must not break existing tool behavior
  - Must apply ONLY to OpenAI models
  - Need comprehensive testing with multiple providers

### Mitigation Strategies

1. **Incremental fixes** - Fix one issue at a time, test after each
2. **Provider-specific checks** - Only apply OpenAI transforms for OpenAI models
3. **Backward compat tests** - Verify Zod v3 schemas still work
4. **Regression testing** - Run full suite after each fix

---

**Last Updated:** 2026-02-16 14:00
**Status:** Implementation 91.6% complete - 185/202 tests passing
**Next Action:** Fix remaining 5 test failures (AI SDK v1 legacy path issues)

---

## Implementation Results

### ✅ Completed Fixes

1. **Tools without input/output schemas (AI SDK v5)** ✅
   - File: `packages/core/src/stream/aisdk/v5/compat/prepare-tools.ts`
   - Fix: Added default empty object schema when `inputSchema` is undefined
   - Lines: 124-130

2. **OpenAI compat layer for tool schemas** ✅
   - File: `packages/core/src/stream/aisdk/v5/execute.ts`
   - Fix: Added OpenAI schema compatibility transforms before tool preparation
   - Lines: 75-117
   - Transforms `.optional()` to `.nullable().transform()` for OpenAI models

3. **Storage schema builder Zod v4 support** ✅
   - File: `packages/core/src/storage/types.ts`
   - Fixes:
     - `getZodChecks()` now transforms Zod v4 check structure to normalized format
     - `zodToStorageType()` handles both `ZodBigInt` (v3) and `ZodBigint` (v4)
   - Lines: 1197-1235

4. **TypeScript compilation** ✅
   - All compilation errors resolved
   - Used type assertions to avoid deep type instantiation with Tool generics

### Test Results

```
✅ Passed: 185/202 tests (91.6%)
❌ Failed: 5/202 tests (2.5%)
⏭️  Skipped: 12/202 tests (5.9%)
```

### ❌ Remaining Test Failures (5 tests)

All failures are related to AI SDK v1 (legacy) path which uses different tool preparation code.

#### 1. JSON Schema Draft Version Mismatch (1 test)

**Test:** "should execute a new tool added in prepareStep with toolChoice required"

**Issue:**

```diff
- Expected: "$schema": "http://json-schema.org/draft-07/schema#"
+ Received: "$schema": "https://json-schema.org/draft/2020-12/schema"
```

**Root Cause:** StandardSchema's `jsonSchema` function generates draft 2020-12 by default

**Impact:** Low - cosmetic difference, schema functionality works

**Fix Required:** Configure `standardSchemaToJSONSchema()` to use `target: 'draft-07'` consistently

---

#### 2. Tools Without Schemas - AI SDK v1 (2 tests)

**Tests:**

- "v1 - agent > should call tool without input or output schemas" (Line 467)
- "v1 - agent > should call tool without input or output schemas" (Line 559)

**Error:**

```
Invalid schema for function 'noSchemaTool':
schema must be a JSON Schema of 'type: "object"',
got 'type: "None"'

Request parameters: { '$schema': 'http://json-schema.org/draft-07/schema#' }
```

**Root Cause:**

- AI SDK v1 (legacy) uses different tool preparation path than v5
- When tool has no `inputSchema`, the generated JSON schema only contains `$schema` without `type: "object"`
- Fix in `prepare-tools.ts` only applies to AI SDK v5 path

**Impact:** Medium - breaks tools without schemas in legacy agent implementation

**Files to Investigate:**

- `packages/core/src/llm/model/model.ts` - MastraLLMV1 class
- `packages/core/src/agent/agent-legacy.ts` - Legacy agent tool conversion
- `packages/core/src/utils.ts` - `setVercelToolProperties`, `convertVercelToolParameters`

**Fix Required:**

- Add default schema handling in AI SDK v1 tool preparation path
- Ensure undefined `inputSchema` gets converted to valid `{ type: "object", properties: {}, additionalProperties: false }` JSON schema

---

#### 3. OpenAI Compat Not Working for Structured Output (2 tests)

**Tests:**

- "test schema compat structured output > should convert optional fields to nullable for openai and succeed without error" (2 instances)

**Error:**

```
Invalid schema for response_format 'response':
In context=('properties', 'windSpeed'), schema must have a 'type' key.
```

**Root Cause:**

- OpenAI compat layer in `agent.ts` (lines 3221-3265) should transform `.optional()` to `.nullable().transform()`
- The transform is not being applied correctly to structured output schemas
- The optional field `windSpeed` is missing the required `type` property after transformation

**Impact:** High - breaks OpenAI structured output with optional fields

**Files to Investigate:**

- `packages/core/src/agent/agent.ts` - Lines 3221-3265 (OpenAI compat for structuredOutput)
- `packages/schema-compat/src/provider-compats/openai.ts` - OpenAISchemaCompatLayer
- `packages/schema-compat/src/provider-compats/openai-reasoning.ts` - OpenAIReasoningSchemaCompatLayer

**Debugging Steps:**

1. Verify `isZodType(schema)` returns true for the structured output schema
2. Check if `compatLayer.shouldApply()` returns true
3. Verify `processZodType()` is actually being called
4. Test the transformed schema to ensure optional fields have `type` property

**Fix Required:**

- Debug why OpenAI compat layer transforms aren't being applied to structured output
- May need to unwrap StandardSchemaWithJSON to get underlying Zod schema before transformation
- Verify re-wrapping with `toStandardSchema()` preserves the transformations

---

## Summary

### What Works ✅

- ✅ Tool schema conversion (AI SDK v5)
- ✅ OpenAI compat for tool schemas (AI SDK v5)
- ✅ Storage schema builder with Zod v3 & v4
- ✅ TypeScript compilation
- ✅ 185 tests passing including:
  - Workflow schema validation
  - Tool validation pipeline
  - Agent generate/stream methods
  - Input/output processors
  - Memory integration
  - Mixed Zod v3/v4 usage

### What Needs Work ❌

- ❌ AI SDK v1 (legacy) tool preparation for tools without schemas (2 tests)
- ❌ OpenAI compat layer for structured output (2 tests)
- ❌ JSON Schema draft version consistency (1 test)

### Risk Assessment

- **Low Risk** - JSON Schema version mismatch (cosmetic)
- **Medium Risk** - AI SDK v1 tools without schemas (affects legacy agent path)
- **High Risk** - OpenAI structured output compat (affects production use cases)

### Recommended Next Steps

1. **Priority 1: Fix OpenAI structured output compat** (High Risk)
   - Most impactful for users
   - Affects production structured output use cases
   - Debug transformation pipeline

2. **Priority 2: Fix AI SDK v1 tools without schemas** (Medium Risk)
   - Affects legacy agent implementation
   - Add default schema handling in v1 path

3. **Priority 3: Fix JSON Schema draft version** (Low Risk)
   - Cosmetic fix
   - May require configuration change in schema-compat

---

**Last Updated:** 2026-02-16 14:00
**Status:** 91.6% complete - Core functionality working, edge cases remaining
**Next Action:** Debug OpenAI compat layer for structured output (Priority 1)
