# @jest/environment-jsdom-abstract

## 31.0.0-next.0

### Major Changes

- Drop support for Node.js versions 18, 20 and 25. The supported range is `^22.22.2 || ^24.15.0 || >=26.0.0` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Drop support for `typescript@5.4`, `5.5` and `5.6`, minimum version is now `5.7` ([#16628](https://github.com/jestjs/jest/pull/16628))

### Minor Changes

- Add `@napi-rs/canvas` as an optional peer dependency, which jsdom 31 and newer use instead of `canvas` ([#16745](https://github.com/jestjs/jest/pull/16745))

### Patch Changes

- Print each error that jsdom 27 and newer reports once instead of twice ([#16936](https://github.com/jestjs/jest/pull/16936))
- Pass the `userAgent` option to jsdom 28 and newer, which removed `ResourceLoader` ([#16630](https://github.com/jestjs/jest/pull/16630))
- Update `@types/node` to v22 and use `@tsconfig/node22` ([#16628](https://github.com/jestjs/jest/pull/16628))
- Updated dependencies [[`db6a696`](https://github.com/jestjs/jest/commit/db6a6961f1a04bc53a7eeadf02ebb98fa8fc18d4), [`14fe238`](https://github.com/jestjs/jest/commit/14fe238d578d2b5fbeccce02d67ab9bd9e544750), [`1da3bd6`](https://github.com/jestjs/jest/commit/1da3bd6868b2bff9776e6427e1c32b2646e72438), [`c2275e1`](https://github.com/jestjs/jest/commit/c2275e1b93856044c29e654108040e4f5437257b), [`d6ccf55`](https://github.com/jestjs/jest/commit/d6ccf5599a78c1cd61e768b8312a3f6b6e0f2e87), [`1bf9199`](https://github.com/jestjs/jest/commit/1bf9199d72b69213fb0420cf589ff5e2339b1bf9), [`6c7351a`](https://github.com/jestjs/jest/commit/6c7351af601646eee71f065d79ebd78304768776), [`80a8d15`](https://github.com/jestjs/jest/commit/80a8d1590af6dc7738f88f405094c0053a187e9f), [`411d7b6`](https://github.com/jestjs/jest/commit/411d7b65c4da5434d7190c193c5534b208b65e2b), [`d485ea8`](https://github.com/jestjs/jest/commit/d485ea87830722fcdf0cc059cab4bde1201a20ca), [`74e6593`](https://github.com/jestjs/jest/commit/74e6593d26f4d81e69f7e65afec1f4b4abad1bc2), [`6ec16f7`](https://github.com/jestjs/jest/commit/6ec16f7e16e5f71f6152e8aed45a038c78de43b3), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`8270228`](https://github.com/jestjs/jest/commit/827022885940ca31ce8260a5b0a1f807e1844364), [`1b333b7`](https://github.com/jestjs/jest/commit/1b333b71c7dc39309b5b94138d84cc904eefe88f), [`e64eb71`](https://github.com/jestjs/jest/commit/e64eb71e28356b7c5842588211da9ec05d5a1273), [`54d5f2d`](https://github.com/jestjs/jest/commit/54d5f2d4f14dd7a149b074c219e322c3204140d0), [`86198a0`](https://github.com/jestjs/jest/commit/86198a0f4d02efef2a9e4d941cd73b53a9878f53), [`d2aeb11`](https://github.com/jestjs/jest/commit/d2aeb11505c785ade8de97420cc39a274d6da28f), [`4b85fca`](https://github.com/jestjs/jest/commit/4b85fca625bcb71a9b21d43972c3a99a0c717eee), [`4bc7fa5`](https://github.com/jestjs/jest/commit/4bc7fa54635c5a3e67529460ec6946d041d4a329), [`d32ea8b`](https://github.com/jestjs/jest/commit/d32ea8b6b9210f9fb951c9931f32074f3273491e), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`b79dd04`](https://github.com/jestjs/jest/commit/b79dd04c554d7257707e76ad23f930cbe104f8af), [`e26bf47`](https://github.com/jestjs/jest/commit/e26bf47060f0ffde2d50aafe4595706d4702f3a8), [`33fa276`](https://github.com/jestjs/jest/commit/33fa2760b6edadef28b4cc00834cf2801aaa74e8), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`c2275e1`](https://github.com/jestjs/jest/commit/c2275e1b93856044c29e654108040e4f5437257b), [`8ab5fe0`](https://github.com/jestjs/jest/commit/8ab5fe07e2e38b3ea1ee2e93551381c8613efd47), [`d2aeb11`](https://github.com/jestjs/jest/commit/d2aeb11505c785ade8de97420cc39a274d6da28f), [`d485ea8`](https://github.com/jestjs/jest/commit/d485ea87830722fcdf0cc059cab4bde1201a20ca), [`e0c48c2`](https://github.com/jestjs/jest/commit/e0c48c21d776e0fa9b6c1d1cad945673463ec376), [`43b07b0`](https://github.com/jestjs/jest/commit/43b07b063bd0ebb9a1b2e149c9f86fb1c81c4bd7), [`449920c`](https://github.com/jestjs/jest/commit/449920c5387dba1dbbd551dbfbd3c9f4085f044d)]:
  - jest-mock@31.0.0-next.0
  - jest-util@31.0.0-next.0
  - @jest/environment@31.0.0-next.0
  - @jest/fake-timers@31.0.0-next.0
  - @jest/types@31.0.0-next.0
