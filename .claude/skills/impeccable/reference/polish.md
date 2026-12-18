> **Additional context needed**: quality bar and shipping constraints.

Polish is refinement, never concealed redesign. Preserve the incumbent visual world, content, behavior, and everything outside scope. If the concept itself is wrong, say so and recommend redesign or `bolder` instead of smuggling in a replacement.

A detector result is defect evidence, not proof of quality. Inspect the rendered experience and real interaction path.

## 1. Establish the system

Read DESIGN.md, representative tokens, shared components, patterns, and neighboring flows, or follow coherent project conventions when no formal system exists. Classify each drift before fixing it: a **missing token** that needs a reusable value, a **one-off implementation** that a shared component should replace, a **conceptual mismatch** against comparable product areas, or a **local defect** that is incomplete or inconsistent. Fix the cause at the narrowest correct level, and ask whenever a binding system principle cannot be inferred.

## 2. Gather the evidence

Use the feature yourself at its representative sizes: desktop and mobile on the web, or shipped device classes on native platforms per the platform reference. Check functional completeness, quality bar, time and scope constraints, and real states, content lengths, roles, and input methods.

Walk the complete path again with mouse, keyboard, and touch across all supported web viewports or native device classes and orientations. Confirm every state, zoom, contrast, focus, screen-reader name, console health, layout shift, interaction latency, image loading, supported browser or OS behavior, and agreement with DESIGN.md and scope.

Run the relevant QA commands of the project. Fix real defects, document only narrow intentional exceptions, and finish with a clean source diff free of accidental churn or temporary artifacts.
