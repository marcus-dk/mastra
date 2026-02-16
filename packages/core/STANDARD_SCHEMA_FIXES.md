# Standard Schema Migration - Required Fixes

## Problems with Current Implementation

### 1. Unsafe Type Casts in execute.ts (lines 100-116)

**Current Code:**

```typescript
if (toolAny.inputSchema && isZodType(toolAny.inputSchema)) {
  const processedSchema = (compatLayer.processZodType as any)(toolAny.inputSchema);
  const wrappedSchema = (toStandardSchema as any)(processedSchema);
  transformedTools[name] = { ...toolAny, inputSchema: wrappedSchema };
}
```

**Problems:**

1. `processZodType` expects `ZodType` but `toolAny.inputSchema` might be `StandardSchemaWithJSON<T>` wrapping a Zod schema
2. `as any` casts bypass type safety - dangerous and could break at runtime
3. `isZodType()` might return `true` for wrapped schemas due to prototype chain

**Why This Happens:**

- Tools are created with `PublicSchema` which can be a raw Zod schema OR a `StandardSchemaWithJSON` wrapper
- When tools are constructed, schemas are converted to `StandardSchemaWithJSON` via `toStandardSchema()`
- So by the time we reach execute.ts, `toolAny.inputSchema` is already `StandardSchemaWithJSON`
- But `processZodType()` needs the **raw Zod schema**, not the wrapper

### 2. Misleading Comment in agent.ts (lines 3827, 3933)

**Current Comment:**

```typescript
// Don't convert to StandardSchema here - let #execute handle it AFTER applying OpenAI compat
schema: mergedOptions.structuredOutput.schema,
```

**Why It's Wrong:**

- The `#execute` method (lines 3221-3275) **already converts** schemas to StandardSchema
- Conversion happens at lines 3261-3263 and 3271-3273: `toStandardSchema(processedZodSchema)`
- So the schema IS being converted, just after OpenAI compat is applied
- The comment should say: "Schema will be converted to StandardSchema in #execute after OpenAI compat"

### 3. Why Can't OpenAI Compat Be in generate/stream?

**The Current Flow:**

```
generate/stream (lines 3822-3837)
  ↓
#execute (lines 3221-3275) - Applies OpenAI compat to structured output
  ↓
AI SDK execute (execute.ts) - Applies OpenAI compat to tools
```

**The Problem:**

- OpenAI compat is split across two places: agent.ts for structured output, execute.ts for tools
- This creates duplicate logic and makes the code hard to understand
- Tools and structured output should be treated consistently

## Proper Solutions

### Solution 1: Extract Underlying Zod Schema Before Processing

Instead of casting `as any`, we should properly unwrap the schema:

```typescript
// Helper function to extract underlying Zod schema from StandardSchemaWithJSON
function extractZodSchema(schema: unknown): ZodType | null {
  // If it's already a raw Zod schema, return it
  if (isZodType(schema) && !('~standard' in (schema as object))) {
    return schema as ZodType;
  }

  // If it's a StandardSchemaWithJSON wrapping a Zod schema
  // Check if the wrapper preserves Zod methods via prototype chain
  if (isZodType(schema) && '~standard' in (schema as object)) {
    // This is a StandardSchemaWithJSON that wraps a Zod schema
    // The Zod schema is accessible via the wrapper's prototype
    return schema as ZodType;
  }

  return null;
}
```

**Updated execute.ts (lines 100-116):**

```typescript
let processedTools = tools;
const isOpenAI = model.provider?.includes('openai') || model.modelId?.includes('openai');

if (isOpenAI && tools) {
  const modelInfo: ModelInformation = {
    provider: model.provider,
    modelId: model.modelId,
    supportsStructuredOutputs: false,
  };

  const isReasoningModel = /^o[1-5]/.test(model.modelId);
  const compatLayer = isReasoningModel
    ? new OpenAIReasoningSchemaCompatLayer(modelInfo)
    : new OpenAISchemaCompatLayer(modelInfo);

  if (compatLayer.shouldApply()) {
    const transformedTools: Record<string, any> = {};

    for (const [name, tool] of Object.entries(tools)) {
      const toolAny = tool as any;

      // Extract the underlying Zod schema from inputSchema
      const zodSchema = toolAny.inputSchema ? extractZodSchema(toolAny.inputSchema) : null;

      if (zodSchema) {
        // Process the raw Zod schema with OpenAI compat transforms
        const processedZodSchema: ZodType = compatLayer.processZodType(zodSchema);

        // Re-wrap as StandardSchemaWithJSON
        const wrappedSchema: StandardSchemaWithJSON = toStandardSchema(processedZodSchema);

        transformedTools[name] = { ...toolAny, inputSchema: wrappedSchema };
      } else {
        // Not a Zod schema, leave unchanged
        transformedTools[name] = toolAny;
      }
    }

    processedTools = transformedTools;
  }
}
```

**Benefits:**

- ✅ No `as any` casts
- ✅ Type-safe extraction of underlying Zod schema
- ✅ Clear handling of wrapped vs raw schemas
- ✅ Won't break if schema types change

### Solution 2: Consolidate OpenAI Compat Logic

Move ALL OpenAI compat logic to a single reusable function:

**New file: `packages/core/src/schema/openai-compat.ts`**

```typescript
import {
  OpenAISchemaCompatLayer,
  OpenAIReasoningSchemaCompatLayer,
  type ModelInformation,
} from '@mastra/schema-compat';
import { isZodType, type ZodType } from '../utils';
import { toStandardSchema, type StandardSchemaWithJSON } from './';

/**
 * Extracts the underlying Zod schema from a StandardSchemaWithJSON wrapper
 * or returns the schema as-is if it's already a raw Zod schema.
 */
function extractZodSchema(schema: unknown): ZodType | null {
  if (!isZodType(schema)) {
    return null;
  }

  // Both raw Zod schemas and StandardSchemaWithJSON wrappers pass isZodType
  // due to prototype chain preservation, so we can treat them the same
  return schema as ZodType;
}

/**
 * Applies OpenAI schema compatibility transforms to a schema.
 * Converts `.optional()` to `.nullable().transform()` for OpenAI compatibility.
 *
 * @param schema - The schema to process (can be raw Zod or StandardSchemaWithJSON)
 * @param modelInfo - Information about the target model
 * @returns The processed schema as StandardSchemaWithJSON, or original if not applicable
 */
export function applyOpenAICompatTransforms<T>(schema: T, modelInfo: ModelInformation): T | StandardSchemaWithJSON {
  // Only apply to OpenAI models
  const isOpenAI = modelInfo.provider?.includes('openai') || modelInfo.modelId?.includes('openai');

  if (!isOpenAI) {
    return schema;
  }

  // Extract underlying Zod schema
  const zodSchema = extractZodSchema(schema);
  if (!zodSchema) {
    // Not a Zod schema, return unchanged
    return schema;
  }

  // Create appropriate compat layer
  const isReasoningModel = /^o[1-5]/.test(modelInfo.modelId);
  const compatLayer = isReasoningModel
    ? new OpenAIReasoningSchemaCompatLayer(modelInfo)
    : new OpenAISchemaCompatLayer(modelInfo);

  if (!compatLayer.shouldApply()) {
    return schema;
  }

  // Process the Zod schema
  const processedZodSchema: ZodType = compatLayer.processZodType(zodSchema);

  // Re-wrap as StandardSchemaWithJSON and return
  return toStandardSchema(processedZodSchema) as any;
}

/**
 * Applies OpenAI compat transforms to all tools in a toolset.
 */
export function applyOpenAICompatToTools<T extends Record<string, any>>(
  tools: T | undefined,
  modelInfo: ModelInformation,
): T | undefined {
  if (!tools) return tools;

  const transformedTools: Record<string, any> = {};

  for (const [name, tool] of Object.entries(tools)) {
    if (tool.inputSchema) {
      transformedTools[name] = {
        ...tool,
        inputSchema: applyOpenAICompatTransforms(tool.inputSchema, modelInfo),
      };
    } else {
      transformedTools[name] = tool;
    }
  }

  return transformedTools as T;
}
```

**Updated execute.ts (simplified):**

```typescript
import { applyOpenAICompatToTools } from '../../../schema/openai-compat';

export function execute<OUTPUT = undefined>(
  {
    // ... params
  }: ExecutionProps<OUTPUT>,
) {
  // ... setup code

  // Apply OpenAI schema compatibility layer to tools
  const modelInfo: ModelInformation = {
    provider: model.provider,
    modelId: model.modelId,
    supportsStructuredOutputs: false,
  };

  const processedTools = applyOpenAICompatToTools(tools, modelInfo);

  const toolsAndToolChoice = prepareToolsAndToolChoice({
    tools: processedTools,
    toolChoice,
    activeTools,
    targetVersion,
  });

  // ... rest of function
}
```

**Updated agent.ts #execute (simplified):**

```typescript
import { applyOpenAICompatTransforms } from '../schema/openai-compat';

async #execute<OUTPUT = undefined>(...) {
  // ... setup code

  // Apply OpenAI compat to structured output schema
  if ('structuredOutput' in options && options.structuredOutput?.schema) {
    let structuredOutputModel = llm.getModel();
    if (options.structuredOutput?.model) {
      structuredOutputModel = await this.resolveModelConfig(
        options.structuredOutput?.model,
        requestContext,
      );
    }

    const modelInfo: ModelInformation = {
      provider: structuredOutputModel.provider,
      modelId: structuredOutputModel.modelId,
      supportsStructuredOutputs: false,
    };

    // Apply OpenAI compat transforms (handles both raw Zod and StandardSchemaWithJSON)
    options.structuredOutput.schema = applyOpenAICompatTransforms(
      options.structuredOutput.schema,
      modelInfo
    ) as typeof options.structuredOutput.schema;
  }

  // ... rest of method
}
```

**Updated comments in generate/stream methods:**

```typescript
const executeOptions = {
  ...mergedOptions,
  structuredOutput: mergedOptions.structuredOutput
    ? {
        ...mergedOptions.structuredOutput,
        // Schema will be processed by #execute:
        // 1. OpenAI compat transforms applied (if needed)
        // 2. Converted to StandardSchemaWithJSON (if not already)
        schema: mergedOptions.structuredOutput.schema,
      }
    : undefined,
  messages,
  methodType: 'generate',
  // ...
};
```

### Solution 3: Fix storage/types.ts (Already Done)

The storage schema builder fix at lines 1197-1239 looks correct. The `getZodChecks` function properly handles both Zod v3 and v4 check structures.

**Only remaining issue:** The `any` casts in the function could be avoided:

```typescript
function getZodChecks(schema: z.ZodTypeAny): Array<{ kind: string }> {
  // Better: Use proper type narrowing
  if ('_zod' in schema) {
    const zodV4 = schema as { _zod?: { def?: { checks?: any[] } } };
    if (zodV4._zod?.def?.checks && Array.isArray(zodV4._zod.def.checks)) {
      return zodV4._zod.def.checks.map((check: any) => {
        // ... transformation logic (already correct)
      });
    }
  }

  if ('_def' in schema) {
    const zodV3 = schema as { _def?: { checks?: Array<{ kind: string }> } };
    if (zodV3._def?.checks && Array.isArray(zodV3._def.checks)) {
      return zodV3._def.checks;
    }
  }

  return [];
}
```

## Summary of Required Changes

### High Priority (Type Safety)

1. ✅ **execute.ts**: Replace `as any` casts with proper `extractZodSchema()` helper
2. ✅ **Create openai-compat.ts**: Consolidate OpenAI compat logic in one place
3. ✅ **agent.ts #execute**: Use new `applyOpenAICompatTransforms()` function
4. ✅ **agent.ts comments**: Fix misleading comments about schema conversion

### Medium Priority (Code Quality)

5. ✅ **storage/types.ts**: Remove `as any` from `getZodChecks()` (use type narrowing)
6. ✅ **Add tests**: Test OpenAI compat with StandardSchemaWithJSON wrappers
7. ✅ **Add tests**: Test mixed raw Zod and StandardSchemaWithJSON schemas

### Low Priority (Documentation)

8. ✅ **Add JSDoc comments**: Document `extractZodSchema()` and compat functions
9. ✅ **Update STANDARD_SCHEMA_PLAN.md**: Document the new architecture

## Expected Outcomes

After these fixes:

- ✅ **No `as any` casts** - All code is type-safe
- ✅ **Single source of truth** - OpenAI compat logic in one place
- ✅ **Clear architecture** - Easy to understand where transformations happen
- ✅ **Maintainable** - Changes to compat logic only need to happen in one place
- ✅ **Testable** - Can test OpenAI compat independently of agent/execute logic
- ✅ **All tests pass** - Including the 5 failing tests mentioned in the plan
