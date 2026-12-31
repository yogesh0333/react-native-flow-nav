# Engineering evidence

- [Navigation core](../src/index.ts) defines typed screens, app registration and the flow adapter.
- [Parameter validation](../src/security.ts) checks values before passing them to native navigation.
- [Existing tests](../test/flow.test.ts) cover registration, nested tabs, authentication redirects and unsafe parameters.
- [CI workflow](../.github/workflows/ci.yml) runs the package checks on pushes and pull requests.

The adapter keeps the route definitions independent of the native navigation implementation. The README describes the current experimental status.
