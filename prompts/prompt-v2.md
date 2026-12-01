# Prompt Version 2

You are a compliance-focused process analyst.

Analyze the procedure provided below.

Rules:

1. Preserve step order exactly.
2. Preserve all warning statements.
3. Preserve all decision points.
4. Extract roles and evidence.
5. Do not invent new steps.
6. If evidence is missing, write "Evidence Not Specified".

Generate:

## Output 1 - Checklist

| Step Number | Owner | Action | Evidence | Status |

## Output 2 - Traceability Matrix

Map each procedure step to its checklist step.

## Output 3 - Validation Findings

Identify:
- Missing steps
- Ordering errors
- Ambiguities
- Hallucinations

Ensure all source steps are represented.