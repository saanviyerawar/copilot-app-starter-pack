---
applyTo: "lib/api/**,mocks/**"
---
- Contracts are the source of truth; change the contract first, then the client and the mock together.
- Every client function returns typed results and maps gateway errors to user-friendly messages.
- Keep the mock and live implementations behind the same interface (`API_MODE=mock|live`).
