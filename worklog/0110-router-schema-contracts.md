# Commit Title

refactor(api): adopt strict request and shared response contracts

# Changed File Scope

Contract snapshot, generated TypeScript, auth API type references and contract notes.

# Reason

Keep the consumer aligned with strict JSON requests, profile updates and named responses.

# Design

Regenerate types from the reviewed B4FastAPI schema. Retain the public auth helper names and use the shared message and verification code models. Record the provider commit and schema path in contracts/source.json.

# Verification Plan

Run make api-generate, make verify-plan and make verify. Check the parent contract against the updated snapshot.

# Impact

Profile names can be omitted but cannot be null. Use the photo endpoint for photo writes. Extra JSON fields are rejected.

# Loop Alignment

Check API inputs and result typing. Realtime, desktop recovery and UI composition have no behavior changes.

# State Ownership

No runtime state changes. Server data remains owned by the existing callers.

# Memoization

No render or component changes.

# Performance Evidence

No performance claim. Check generated types, compilation and regressions.

# Verification

make api-generate, make verify-plan and make verify passed. Checked 214 unit and component tests, 253 UI tests and 18 production route tests. The parent contract check passed against this snapshot. Provider source commit: 82e37763bb2b0db09bf67b41a1f0bc90d27d8d58.
