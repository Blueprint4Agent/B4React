# Commit Title

refactor(api): consume the shared Swagger contract

# Changed File Scope

OpenAPI snapshot, generated client types and CSRF request options.

# Reason

Keep the client aligned with the errors and request inputs documented in Swagger.

# Design

Generate types from the reviewed provider contract. Send the bootstrap header through typed parameters and let the browser supply HttpOnly cookies.

# Verification Plan

Run make api-generate, make verify-plan, make verify and the parent contract check.

# Impact

The request keeps the same URL, header and credentials. The token form reports username errors under the submitted field.

# Loop Alignment

Check API request handling. Realtime, desktop recovery and UI composition are unchanged.

# State Ownership

The existing client owns refresh handling. No new state.

# Memoization

No component changes.

# Performance Evidence

Check regressions and generated types. No performance claim.

# Verification

make api-generate, make verify-plan and make verify passed. The 214 unit and component tests, 253 UI tests and 18 production tests passed. The CSRF integration test checks the outgoing bootstrap header. The snapshot matches the local provider export. Provider commit recorded in contracts/source.json: f631f7a0a71ea8e8bed86f147974e396eb5c9fb0.
