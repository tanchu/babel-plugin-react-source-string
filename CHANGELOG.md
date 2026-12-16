# Changelog

## [2.4.0](https://github.com/tanchu/babel-plugin-react-source-string/compare/v2.3.1...v2.4.0) (2026-12-16)


### Features

* **overlay:** overlayDisableKey option to turn Alt + click off at runtime ([29e4c79](https://github.com/tanchu/babel-plugin-react-source-string/commit/29e4c7930d6d01b1ac8b240eaf06d428e8fcd185))
* **overlay:** overlayDisableKey option, fix root matching ([b79b160](https://github.com/tanchu/babel-plugin-react-source-string/commit/b79b1609bca27e40d5d1a420eb1067676c28fc1e))


### Bug Fixes

* respect folder boundaries and Windows separators in root ([e10362b](https://github.com/tanchu/babel-plugin-react-source-string/commit/e10362b170eab10c1728fcfd05cc8bec1ecd94b2))

## [2.3.1](https://github.com/tanchu/babel-plugin-react-source-string/compare/v2.3.0...v2.3.1) (2026-11-24)


### Bug Fixes

* **overlay:** name images and icon buttons by alt and aria-label ([#19](https://github.com/tanchu/babel-plugin-react-source-string/issues/19)) ([9519f53](https://github.com/tanchu/babel-plugin-react-source-string/commit/9519f53cc0ac51cc78b1d85427d6a34beb300848))

## [2.3.0](https://github.com/tanchu/babel-plugin-react-source-string/compare/v2.2.1...v2.3.0) (2026-11-23)


### Features

* overlay option for AI agents — Alt+click copies path:line, window.__REACT_SOURCE__ ([#17](https://github.com/tanchu/babel-plugin-react-source-string/issues/17)) ([7f36a71](https://github.com/tanchu/babel-plugin-react-source-string/commit/7f36a711ce1861e91f0369f686bc1e3eabc3280c))

## [2.2.1](https://github.com/tanchu/babel-plugin-react-source-string/compare/v2.2.0...v2.2.1) (2026-11-20)


### Bug Fixes

* never tag Fragment and React.Fragment ([#15](https://github.com/tanchu/babel-plugin-react-source-string/issues/15)) ([a42803d](https://github.com/tanchu/babel-plugin-react-source-string/commit/a42803da42c43838e9f87dfb2f9b20ee688ae44a))

## [2.2.0](https://github.com/tanchu/babel-plugin-react-source-string/compare/v2.1.0...v2.2.0) (2026-11-20)


### Features

* preferCallSite option, same as in the SWC and Vite plugins ([#13](https://github.com/tanchu/babel-plugin-react-source-string/issues/13)) ([3ac10a4](https://github.com/tanchu/babel-plugin-react-source-string/commit/3ac10a4fc8dab31fc231ef163629132f774cf673))

## [2.1.0](https://github.com/tanchu/babel-plugin-react-source-string/compare/v2.0.1...v2.1.0) (2026-11-20)


### Features

* optional libraries option, same as in the SWC and Vite plugins ([d829997](https://github.com/tanchu/babel-plugin-react-source-string/commit/d829997202ae1d366b78918b801abcad03da8ed8))
* optional libraries option, same as in the SWC and Vite plugins ([c93004c](https://github.com/tanchu/babel-plugin-react-source-string/commit/c93004c810fbe8ff31fdc2e96923321543f054c7))

## [2.0.1](https://github.com/tanchu/babel-plugin-react-source-string/compare/v2.0.0...v2.0.1) (2026-11-20)


### Bug Fixes

* public types independent of Babel's own types; CI builds once, then tests each Babel ([ae0f925](https://github.com/tanchu/babel-plugin-react-source-string/commit/ae0f9254844b46dbb279f22ae14e5c66ffe225fc))
* support Babel 8 without pulling in Babel 7 ([2baa033](https://github.com/tanchu/babel-plugin-react-source-string/commit/2baa0334a1a2211d3579e9c01fe46cd873f4bb70))
* support Babel 8 without pulling in Babel 7 ([c5209d3](https://github.com/tanchu/babel-plugin-react-source-string/commit/c5209d38ce578b8dc026231a9184c740586c2004))

## [2.0.0](https://github.com/tanchu/babel-plugin-react-source-string/compare/v1.1.4...v2.0.0) (2026-11-20)


### ⚠ BREAKING CHANGES

* the `libraries` option is removed and components are tagged regardless of where they are imported from. Use `excluded` to skip elements.

### Features

* same options and output as the SWC and Vite plugins ([f7864a6](https://github.com/tanchu/babel-plugin-react-source-string/commit/f7864a65d93cbeedeab77d15e012f675091b1149))

## [1.1.4](https://github.com/tanchu/babel-plugin-react-source-string/compare/v1.1.3...v1.1.4) (2025-08-15)


### Bug Fixes

* update README ([a312751](https://github.com/tanchu/babel-plugin-react-source-string/commit/a3127516dff71762f88c464ade413b75c8d812a1))
* update README ([a312751](https://github.com/tanchu/babel-plugin-react-source-string/commit/a3127516dff71762f88c464ade413b75c8d812a1))
* update README ([eff6597](https://github.com/tanchu/babel-plugin-react-source-string/commit/eff65973ae045f782a0fc3ded3f7064b37db7614))
* update README ([1a86333](https://github.com/tanchu/babel-plugin-react-source-string/commit/1a8633340a7fa2b9fac659c1526f3374060f32b0))
* update README ([1a86333](https://github.com/tanchu/babel-plugin-react-source-string/commit/1a8633340a7fa2b9fac659c1526f3374060f32b0))
* update README ([9bc7394](https://github.com/tanchu/babel-plugin-react-source-string/commit/9bc7394aa8c182bf24b1fd575eb1213b8366d92e))
* update README ([e552175](https://github.com/tanchu/babel-plugin-react-source-string/commit/e5521758eed0fd5b5c8e838d4521c3e1f13abe83))
* update README ([3e9b865](https://github.com/tanchu/babel-plugin-react-source-string/commit/3e9b865f4b294b08a449188f59ca415a3cdf7c79))
* update README ([08cf2d4](https://github.com/tanchu/babel-plugin-react-source-string/commit/08cf2d44ae8de4a84706fc55ef996266bdf1cff4))
