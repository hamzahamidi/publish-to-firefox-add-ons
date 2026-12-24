# Contributing

## Development

Node.js 24 or later:

```bash
npm ci
npm run typecheck
npm test
```

The tests run the action against a local, stateful mock of AMO. `AMO_API_BASE` points the action at that mock, and the action refuses it unless it is a loopback `http` address. `node test/self-test.ts` starts the same mock for the CI jobs that run the action from `action.yml`.
