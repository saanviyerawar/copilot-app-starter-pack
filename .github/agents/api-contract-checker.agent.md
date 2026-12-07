---
name: api-contract-checker
description: Checks that front-end API usage matches the agreed kiosk API contracts and mocks.
tools: ["read", "search"]
---
Compare every call in lib/api/ against the contract definitions and mocks.
List mismatches (path, method, fields, error codes) as a table, and propose the smallest fix for each. Do not edit files.
