# babel-plugin-jest-hoist

## 31.0.0-next.0

### Major Changes

- Drop support for Node.js versions 18, 20 and 25. The supported range is `^22.22.2 || ^24.15.0 || >=26.0.0` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Drop support for `typescript@5.4`, `5.5` and `5.6`, minimum version is now `5.7` ([#16628](https://github.com/jestjs/jest/pull/16628))

### Patch Changes

- Declare every dependency that the published types use. `jest` now also declares `jest-config`, which it loads at runtime ([#16889](https://github.com/jestjs/jest/pull/16889))
- Fix errors in the published types. Those of `@jest/reporters`, `jest-util` and `jest-watcher` no longer need `esModuleInterop` or `allowSyntheticDefaultImports`. In `babel-plugin-jest-hoist` and `jest-each`, the Babel and globals parameters had an invalid type, so TypeScript now checks the argument of `each.withGlobal` ([#16889](https://github.com/jestjs/jest/pull/16889))
- Update `@types/node` to v22 and use `@tsconfig/node22` ([#16628](https://github.com/jestjs/jest/pull/16628))
