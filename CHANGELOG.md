# Changelog

## [12.1.0](https://github.com/home-operations/renovate-presets/compare/12.0.0...12.1.0) (2026-12-31)


### Features

* support versioning in dependency annotations ([#272](https://github.com/home-operations/renovate-presets/issues/272)) ([3d9dc7a](https://github.com/home-operations/renovate-presets/commit/3d9dc7a0ffd09d953e0e50dc58ea82718a073251))

## [12.0.0](https://github.com/home-operations/renovate-presets/compare/11.0.0...12.0.0) (2026-11-17)


### ⚠ BREAKING CHANGES

* **deps:** Update dependency oxfmt (0.77.0 ➔ 0.78.0) ([#163](https://github.com/home-operations/renovate-presets/issues/163))
* **deps:** Update dependency oxfmt (0.76.0 ➔ 0.77.0) ([#162](https://github.com/home-operations/renovate-presets/issues/162))
* **deps:** Update dependency oxfmt (0.75.0 ➔ 0.76.0) ([#160](https://github.com/home-operations/renovate-presets/issues/160))

### Features

* **deps:** Update dependency oxfmt (0.75.0 ➔ 0.76.0) ([#160](https://github.com/home-operations/renovate-presets/issues/160)) ([e73d18a](https://github.com/home-operations/renovate-presets/commit/e73d18a459b6ae2c381ee586086eb56283192863))
* **deps:** Update dependency oxfmt (0.76.0 ➔ 0.77.0) ([#162](https://github.com/home-operations/renovate-presets/issues/162)) ([47a85b6](https://github.com/home-operations/renovate-presets/commit/47a85b6beb80bcf67b7a1bcfe68cc0150f407e07))
* **deps:** Update dependency oxfmt (0.77.0 ➔ 0.78.0) ([#163](https://github.com/home-operations/renovate-presets/issues/163)) ([fb79a62](https://github.com/home-operations/renovate-presets/commit/fb79a62ce240b3ca8273ecc3cf18e99027aa0f92))
* **deps:** update dependency renovate (44.216.0 ➔ 44.239.1) ([#167](https://github.com/home-operations/renovate-presets/issues/167)) ([105bcd7](https://github.com/home-operations/renovate-presets/commit/105bcd732577ef2362ea7e2fc3d4ef2304edae81))


### Bug Fixes

* **cnpg:** keep vchord-scratch updates on the pinned PostgreSQL major ([#172](https://github.com/home-operations/renovate-presets/issues/172)) ([b137659](https://github.com/home-operations/renovate-presets/commit/b13765930fc0f0f63853df8d3dfd6fb04ab86739))
* **default:** move the dashboard title into the dependencyDashboard object ([#168](https://github.com/home-operations/renovate-presets/issues/168)) ([5d64d96](https://github.com/home-operations/renovate-presets/commit/5d64d968450b1305c336fa3cc29886719ae48cfe))
* **default:** title majors by major version so closing them sticks ([#173](https://github.com/home-operations/renovate-presets/issues/173)) ([a791988](https://github.com/home-operations/renovate-presets/commit/a79198898ef7cedcfbb77aa8dc3a44cba209748d))


### Continuous Integration

* **github-action:** update action jdx/mise-action (v5.2.5 ➔ v5.2.6) ([#157](https://github.com/home-operations/renovate-presets/issues/157)) ([c9d0af8](https://github.com/home-operations/renovate-presets/commit/c9d0af8abf78635728f2c3b3f5231be8ae19b361))
* **github-action:** update action jdx/mise-action (v5.2.6 ➔ v5.2.7) ([#161](https://github.com/home-operations/renovate-presets/issues/161)) ([b460152](https://github.com/home-operations/renovate-presets/commit/b4601523e353c1553b4d593301637787bbd7c1e9))
* **github-action:** update action jdx/mise-action (v5.2.7 ➔ v5.2.8) ([#165](https://github.com/home-operations/renovate-presets/issues/165)) ([264a600](https://github.com/home-operations/renovate-presets/commit/264a600bf74e77fa19a648d7d54daf0fbf77b98a))
* **github-action:** update action zizmorcore/zizmor-action (v0.8.0 ➔ v0.8.1) ([#158](https://github.com/home-operations/renovate-presets/issues/158)) ([5598752](https://github.com/home-operations/renovate-presets/commit/559875296ec06e82ef0feb23f8e9735d0356bedd))
* replace the shared workflow-lint action with zizmor-action ([dc1399e](https://github.com/home-operations/renovate-presets/commit/dc1399ecb2747a52cbaccbb4064d5687762dc849))

## [11.0.0](https://github.com/home-operations/renovate-presets/compare/10.0.1...11.0.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* **deps:** Update dependency oxfmt (0.74.0 ➔ 0.75.0) ([#149](https://github.com/home-operations/renovate-presets/issues/149))

### Features

* **deps:** Update dependency oxfmt (0.74.0 ➔ 0.75.0) ([#149](https://github.com/home-operations/renovate-presets/issues/149)) ([661289a](https://github.com/home-operations/renovate-presets/commit/661289aaf84bb0cb57f26990a7936f88211a0431))
* **deps:** update dependency renovate (44.198.3 ➔ 44.199.0) ([#152](https://github.com/home-operations/renovate-presets/issues/152)) ([ffe05b2](https://github.com/home-operations/renovate-presets/commit/ffe05b2dd2ed6d9b0804aeb153c0a8b901f26b45))
* **talosFactory:** keep proposing Talos patch updates after the next minor ships ([#154](https://github.com/home-operations/renovate-presets/issues/154)) ([a52e082](https://github.com/home-operations/renovate-presets/commit/a52e0825716851d9b84222e4d811631e5927523b))


### Bug Fixes

* **llamacpp:** match plain server-b00000 tags ([#147](https://github.com/home-operations/renovate-presets/issues/147)) ([446fa54](https://github.com/home-operations/renovate-presets/commit/446fa54ed6e142507be9017de92a0e53d52703de))


### Continuous Integration

* **github-action:** update action jdx/mise-action (v5.2.2 ➔ v5.2.3) ([#146](https://github.com/home-operations/renovate-presets/issues/146)) ([8048116](https://github.com/home-operations/renovate-presets/commit/8048116872cc665504b9ee779b3ba1ef5da7b1a0))
* **github-action:** update action jdx/mise-action (v5.2.3 ➔ v5.2.4) ([#148](https://github.com/home-operations/renovate-presets/issues/148)) ([c27a7b9](https://github.com/home-operations/renovate-presets/commit/c27a7b906f453c9d903670ea0311610b4ebe98fa))
* **github-action:** update action jdx/mise-action (v5.2.4 ➔ v5.2.5) ([#153](https://github.com/home-operations/renovate-presets/issues/153)) ([ce2a3d5](https://github.com/home-operations/renovate-presets/commit/ce2a3d5177a39b2c3491ab25c5c418c93aa36e23))
* mark issues and PRs stale after 180 days, close 14 days later ([934de6a](https://github.com/home-operations/renovate-presets/commit/934de6a507209725ef5bae0cf8b245676dd7bb5e))


### Miscellaneous Chores

* **mise:** update tool node (26.12.1 ➔ v26.13.0) ([#150](https://github.com/home-operations/renovate-presets/issues/150)) ([dd36b21](https://github.com/home-operations/renovate-presets/commit/dd36b21037cc07a287aca0ace3a14635e509f449))
* **mise:** update tool npm:renovate (44.115.10 ➔ 44.198.3) ([#151](https://github.com/home-operations/renovate-presets/issues/151)) ([1ddc4c3](https://github.com/home-operations/renovate-presets/commit/1ddc4c311b213a480ec0ed19f5859b22cf7cf713))

## [10.0.1](https://github.com/home-operations/renovate-presets/compare/10.0.0...10.0.1) (2026-10-22)


### Bug Fixes

* **grafanaDashboards:** rewrite grafanaCom fields with supported capture groups ([#141](https://github.com/home-operations/renovate-presets/issues/141)) ([e8eee2a](https://github.com/home-operations/renovate-presets/commit/e8eee2ac4f3265b83795eb3cd0c2744915bf7925))


### Continuous Integration

* **github-action:** update action jdx/mise-action (v5.2.1 ➔ v5.2.2) ([#143](https://github.com/home-operations/renovate-presets/issues/143)) ([e6028ed](https://github.com/home-operations/renovate-presets/commit/e6028ed4991c2ddc4c88651745684adb562869f2))


### Miscellaneous Chores

* **mise:** update tool node (26.12.0 ➔ v26.12.1) ([#142](https://github.com/home-operations/renovate-presets/issues/142)) ([7ae4f28](https://github.com/home-operations/renovate-presets/commit/7ae4f28968862219fc950247780791fd50c27d6b))

## [10.0.0](https://github.com/home-operations/renovate-presets/compare/9.0.0...10.0.0) (2026-10-21)


### ⚠ BREAKING CHANGES

* **deps:** Update dependency oxfmt (0.73.0 ➔ 0.74.0) ([#139](https://github.com/home-operations/renovate-presets/issues/139))

### Features

* **deps:** Update dependency oxfmt (0.73.0 ➔ 0.74.0) ([#139](https://github.com/home-operations/renovate-presets/issues/139)) ([10f1685](https://github.com/home-operations/renovate-presets/commit/10f1685f053a375b7ca6823f5193df8ddd541754))
* **phanpy:** handle upstream releases and container images ([503638d](https://github.com/home-operations/renovate-presets/commit/503638d979e35592550d51f1766fdb66a8e29595))


### Continuous Integration

* **github-action:** update action jdx/mise-action (v5.2.0 ➔ v5.2.1) ([#138](https://github.com/home-operations/renovate-presets/issues/138)) ([3b572a4](https://github.com/home-operations/renovate-presets/commit/3b572a4c973a512ca1a6d715806b688b9794b08e))

## [9.0.0](https://github.com/home-operations/renovate-presets/compare/8.1.0...9.0.0) (2026-10-19)


### ⚠ BREAKING CHANGES

* **deps:** Update dependency oxfmt (0.72.0 ➔ 0.73.0) ([#133](https://github.com/home-operations/renovate-presets/issues/133))
* **deps:** Update dependency oxfmt (0.71.0 ➔ 0.72.0) ([#127](https://github.com/home-operations/renovate-presets/issues/127))
* **github-action:** Update action jdx/mise-action (v4.3.0 ➔ v5.0.0) ([#120](https://github.com/home-operations/renovate-presets/issues/120))
* **mise:** Update tool oxfmt (0.70.0 ➔ 0.71.0) ([#121](https://github.com/home-operations/renovate-presets/issues/121))
* **mise:** Update tool oxfmt (0.68.0 ➔ 0.70.0) ([#117](https://github.com/home-operations/renovate-presets/issues/117))
* **github-action:** Update action ubuntu (24.04 ➔ 26.04) ([#116](https://github.com/home-operations/renovate-presets/issues/116))
* **mise:** Update tool oxfmt (0.67.0 ➔ 0.68.0) ([#114](https://github.com/home-operations/renovate-presets/issues/114))
* **mise:** Update tool oxfmt (0.66.0 ➔ 0.67.0) ([#110](https://github.com/home-operations/renovate-presets/issues/110))
* **mise:** Update tool oxfmt (0.65.0 ➔ 0.66.0) ([#108](https://github.com/home-operations/renovate-presets/issues/108))
* **mise:** Update tool oxfmt (0.64.0 ➔ 0.65.0) ([#103](https://github.com/home-operations/renovate-presets/issues/103))

### Features

* **default:** title HelmChart depType updates as charts ([#137](https://github.com/home-operations/renovate-presets/issues/137)) ([6f5db63](https://github.com/home-operations/renovate-presets/commit/6f5db63321de5cc87a564513d92ee67b47c934ea))
* **deps:** Update dependency oxfmt (0.71.0 ➔ 0.72.0) ([#127](https://github.com/home-operations/renovate-presets/issues/127)) ([b119ddc](https://github.com/home-operations/renovate-presets/commit/b119ddc1314309e4d76ddf48a24c7aa002beb38f))
* **deps:** Update dependency oxfmt (0.72.0 ➔ 0.73.0) ([#133](https://github.com/home-operations/renovate-presets/issues/133)) ([7325b0d](https://github.com/home-operations/renovate-presets/commit/7325b0d4036271d7aeba2f6c77d40b4b7dfe317c))
* **mise:** Update tool oxfmt (0.64.0 ➔ 0.65.0) ([#103](https://github.com/home-operations/renovate-presets/issues/103)) ([7615a5c](https://github.com/home-operations/renovate-presets/commit/7615a5ceadb7f735c43378c1730f1d223e4de3e4))
* **mise:** Update tool oxfmt (0.65.0 ➔ 0.66.0) ([#108](https://github.com/home-operations/renovate-presets/issues/108)) ([0f9aab1](https://github.com/home-operations/renovate-presets/commit/0f9aab101e506afeddebb43a0ee289c28709f463))
* **mise:** Update tool oxfmt (0.66.0 ➔ 0.67.0) ([#110](https://github.com/home-operations/renovate-presets/issues/110)) ([3b2ea89](https://github.com/home-operations/renovate-presets/commit/3b2ea891f96754559b7eb69b0cfd6b6e45e18fd0))
* **mise:** Update tool oxfmt (0.67.0 ➔ 0.68.0) ([#114](https://github.com/home-operations/renovate-presets/issues/114)) ([d0f7970](https://github.com/home-operations/renovate-presets/commit/d0f7970e163f0f18c70b12be6f184c57a5af15ce))
* **mise:** Update tool oxfmt (0.68.0 ➔ 0.70.0) ([#117](https://github.com/home-operations/renovate-presets/issues/117)) ([26cebb9](https://github.com/home-operations/renovate-presets/commit/26cebb9dbe7d698fd90e3d18443c79e23cac4b2f))
* **mise:** Update tool oxfmt (0.70.0 ➔ 0.71.0) ([#121](https://github.com/home-operations/renovate-presets/issues/121)) ([fc05872](https://github.com/home-operations/renovate-presets/commit/fc0587285dc94dcc6ff6d414ca3de7ec5d1a731a))


### Bug Fixes

* **mise:** restore generated lock sidecars ([e8d59ec](https://github.com/home-operations/renovate-presets/commit/e8d59ec565ca803a92546b0540911e56f9680eef))


### Continuous Integration

* **github-action:** update action actions/create-github-app-token (v3.2.0 ➔ v3.3.0) ([#132](https://github.com/home-operations/renovate-presets/issues/132)) ([1392af8](https://github.com/home-operations/renovate-presets/commit/1392af8677b164442a033eded01781b01e11e5c9))
* **github-action:** update action jdx/mise-action (v4.2.5 ➔ v4.3.0) ([#104](https://github.com/home-operations/renovate-presets/issues/104)) ([69004fe](https://github.com/home-operations/renovate-presets/commit/69004fe37ad60d63593d454af0788b5296b19a92))
* **github-action:** Update action jdx/mise-action (v4.3.0 ➔ v5.0.0) ([#120](https://github.com/home-operations/renovate-presets/issues/120)) ([d0743d2](https://github.com/home-operations/renovate-presets/commit/d0743d24a2cd910e7ba6aa9384acda7e5e2a2ca7))
* **github-action:** update action jdx/mise-action (v5.0.0 ➔ v5.0.1) ([#123](https://github.com/home-operations/renovate-presets/issues/123)) ([d07899b](https://github.com/home-operations/renovate-presets/commit/d07899b8e2de42f3dea39b0dec3063b4c63524c7))
* **github-action:** update action jdx/mise-action (v5.0.1 ➔ v5.1.1) ([#125](https://github.com/home-operations/renovate-presets/issues/125)) ([d11497f](https://github.com/home-operations/renovate-presets/commit/d11497f08a8bd77285a0893abadb0ee4ec066f09))
* **github-action:** update action jdx/mise-action (v5.1.1 ➔ v5.1.2) ([#130](https://github.com/home-operations/renovate-presets/issues/130)) ([e4d00a7](https://github.com/home-operations/renovate-presets/commit/e4d00a7563069203c762ea761cbe96c9e933f603))
* **github-action:** update action jdx/mise-action (v5.1.2 ➔ v5.2.0) ([#136](https://github.com/home-operations/renovate-presets/issues/136)) ([1e8ac2e](https://github.com/home-operations/renovate-presets/commit/1e8ac2ef78d99a712b0d60f2324545e798ce35ed))
* **github-action:** Update action ubuntu (24.04 ➔ 26.04) ([#116](https://github.com/home-operations/renovate-presets/issues/116)) ([cf3f4fa](https://github.com/home-operations/renovate-presets/commit/cf3f4fa70ba6afa9cf224d202f8f961104da8704))
* **renovate:** remove the dispatch workflow ([2daba61](https://github.com/home-operations/renovate-presets/commit/2daba618f142b3e3a7bffa736a1052bd68e72879))


### Miscellaneous Chores

* **mise:** update tool lefthook (2.1.10 ➔ 2.1.11) ([#100](https://github.com/home-operations/renovate-presets/issues/100)) ([bbc4750](https://github.com/home-operations/renovate-presets/commit/bbc47502406f0cb76ee5216c0b4faf76161d3d2f))
* **mise:** update tool lefthook (2.1.11 ➔ 2.1.12) ([#106](https://github.com/home-operations/renovate-presets/issues/106)) ([6dee378](https://github.com/home-operations/renovate-presets/commit/6dee3781b854b3da97c522b728ea7e3812cd0cfa))
* **mise:** update tool lefthook (2.1.12 ➔ 2.1.14) ([#113](https://github.com/home-operations/renovate-presets/issues/113)) ([a33b804](https://github.com/home-operations/renovate-presets/commit/a33b80440e5eb5138b39ae65871a57011e4488b3))
* **mise:** update tool lefthook (2.1.14 ➔ 2.1.15) ([#122](https://github.com/home-operations/renovate-presets/issues/122)) ([668effa](https://github.com/home-operations/renovate-presets/commit/668effa40ea72f930365279fbe23617f785c0e4d))
* **mise:** update tool lefthook (2.1.15 ➔ 2.1.16) ([#124](https://github.com/home-operations/renovate-presets/issues/124)) ([cae2cca](https://github.com/home-operations/renovate-presets/commit/cae2cca04e329ace21e0a048662d98809f8e0057))
* **mise:** update tool lefthook (2.1.16 ➔ 2.1.17) ([#126](https://github.com/home-operations/renovate-presets/issues/126)) ([8a45565](https://github.com/home-operations/renovate-presets/commit/8a4556534dc9f025f5eeb56bcf6da1bb0ea524a7))
* **mise:** update tool lefthook (2.1.17 ➔ 2.2.2) ([#131](https://github.com/home-operations/renovate-presets/issues/131)) ([a28cdc0](https://github.com/home-operations/renovate-presets/commit/a28cdc01ee69085826e76067b7381b4974833666))
* **mise:** update tool node (26.10.0 ➔ v26.11.1) ([#128](https://github.com/home-operations/renovate-presets/issues/128)) ([fb5b55c](https://github.com/home-operations/renovate-presets/commit/fb5b55c35923e9f91bdb532e428c88652fca7d38))
* **mise:** update tool node (26.11.1 ➔ v26.12.0) ([#134](https://github.com/home-operations/renovate-presets/issues/134)) ([dfcd160](https://github.com/home-operations/renovate-presets/commit/dfcd1603e356a208ff20af7091e0ce75b829ab28))
* **mise:** update tool node (26.7.0 ➔ v26.8.1) ([#105](https://github.com/home-operations/renovate-presets/issues/105)) ([8c80cae](https://github.com/home-operations/renovate-presets/commit/8c80cae659da10ed51daca72eaa2e97f72c10bb9))
* **mise:** update tool node (26.8.1 ➔ v26.8.2) ([#112](https://github.com/home-operations/renovate-presets/issues/112)) ([f829997](https://github.com/home-operations/renovate-presets/commit/f82999798fe347923cc56869ef6c98f6a7e575fa))
* **mise:** update tool node (26.8.2 ➔ v26.9.0) ([#115](https://github.com/home-operations/renovate-presets/issues/115)) ([3c6712a](https://github.com/home-operations/renovate-presets/commit/3c6712ae571e4bf7b5973c21fd01af185a010cf1))
* **mise:** update tool node (26.9.0 ➔ v26.10.0) ([#118](https://github.com/home-operations/renovate-presets/issues/118)) ([359c098](https://github.com/home-operations/renovate-presets/commit/359c0980588cdde042d49b3b3f7dd00df8ee8765))
* **mise:** update tool npm:renovate (44.31.0 ➔ 44.39.2) ([#102](https://github.com/home-operations/renovate-presets/issues/102)) ([eef1609](https://github.com/home-operations/renovate-presets/commit/eef1609724ca1659e13fa3300fe59ad65d1c10ab))
* **mise:** update tool npm:renovate (44.39.2 ➔ 44.65.5) ([#109](https://github.com/home-operations/renovate-presets/issues/109)) ([d59d050](https://github.com/home-operations/renovate-presets/commit/d59d050c6a1b2dde6a1fc7e516c637c9ff75013b))
* **mise:** update tool npm:renovate (44.65.5 ➔ 44.115.10) ([#119](https://github.com/home-operations/renovate-presets/issues/119)) ([03c08ba](https://github.com/home-operations/renovate-presets/commit/03c08ba7af0db2ac114c46a189b9ea3fb56e1770))
* **mise:** update tool zizmor (1.29.0 ➔ 1.30.0) ([#107](https://github.com/home-operations/renovate-presets/issues/107)) ([0836a1c](https://github.com/home-operations/renovate-presets/commit/0836a1cf4ba3d472eb6970c081addab54ea2d551))
* **mise:** update tool zizmor (1.30.0 ➔ 1.30.1) ([#111](https://github.com/home-operations/renovate-presets/issues/111)) ([8fe0cbf](https://github.com/home-operations/renovate-presets/commit/8fe0cbf06dec724f4010b36ab2a42718f9c87775))
* **mise:** update tool zizmor (1.30.1 ➔ 1.31.1) ([#135](https://github.com/home-operations/renovate-presets/issues/135)) ([51e8eab](https://github.com/home-operations/renovate-presets/commit/51e8eab9d9f52880ceb7e1e61d6955b909eaead7))
* **mise:** upgrade lockfile to format revision 3 ([e4c215e](https://github.com/home-operations/renovate-presets/commit/e4c215e0c140cbf16704d330eb099092c0d01cce))
* **oxfmt:** ignore mise lock sidecars ([4f12341](https://github.com/home-operations/renovate-presets/commit/4f12341fc7073671711d07b53eae14625c9c3c8c))

## [8.1.0](https://github.com/home-operations/renovate-presets/compare/8.0.0...8.1.0) (2026-08-21)


### Features

* **default:** match helm-release.yaml in the helm-values manager ([#98](https://github.com/home-operations/renovate-presets/issues/98)) ([9a44e5f](https://github.com/home-operations/renovate-presets/commit/9a44e5f416fe999c7028d92d98b9eba10be83086))

## [8.0.0](https://github.com/home-operations/renovate-presets/compare/7.0.0...8.0.0) (2026-08-20)


### ⚠ BREAKING CHANGES

* **mise:** Update tool oxfmt (0.63.0 ➔ 0.64.0) ([#96](https://github.com/home-operations/renovate-presets/issues/96))
* **mise:** Update tool oxfmt (0.62.0 ➔ 0.63.0) ([#93](https://github.com/home-operations/renovate-presets/issues/93))

### Features

* **mise:** Update tool oxfmt (0.62.0 ➔ 0.63.0) ([#93](https://github.com/home-operations/renovate-presets/issues/93)) ([3aaf514](https://github.com/home-operations/renovate-presets/commit/3aaf514bee15782a668b970f6fca2dc697f1bc7c))
* **mise:** Update tool oxfmt (0.63.0 ➔ 0.64.0) ([#96](https://github.com/home-operations/renovate-presets/issues/96)) ([72512ec](https://github.com/home-operations/renovate-presets/commit/72512ec5a711e676f8687b85edb9b050ce46cef2))


### Bug Fixes

* **default:** scope helm-values manager to values and helmrelease files ([#97](https://github.com/home-operations/renovate-presets/issues/97)) ([6dffe9b](https://github.com/home-operations/renovate-presets/commit/6dffe9b181aa7f38ecb14cf995f6a1f8fa45d8f2))


### Continuous Integration

* **github-action:** update action jdx/mise-action (v4.2.4 ➔ v4.2.5) ([#94](https://github.com/home-operations/renovate-presets/issues/94)) ([eb47fe5](https://github.com/home-operations/renovate-presets/commit/eb47fe521ff38e5a0605467dad59fd03d7c6cc5e))


### Miscellaneous Chores

* **mise:** update tool node (26.5.1 ➔ v26.7.0) ([#91](https://github.com/home-operations/renovate-presets/issues/91)) ([76bf82e](https://github.com/home-operations/renovate-presets/commit/76bf82ef0efa075b117cd0d4849114164b8ee777))
* **mise:** update tool npm:renovate (44.3.3 ➔ 44.31.0) ([#95](https://github.com/home-operations/renovate-presets/issues/95)) ([2d8a714](https://github.com/home-operations/renovate-presets/commit/2d8a71479895e91df5a41d9e0c930044481fb4d5))

## [7.0.0](https://github.com/home-operations/renovate-presets/compare/6.0.0...7.0.0) (2026-08-08)


### ⚠ BREAKING CHANGES

* consolidate the general-purpose presets into default.json ([#89](https://github.com/home-operations/renovate-presets/issues/89))

### Features

* consolidate the general-purpose presets into default.json ([#89](https://github.com/home-operations/renovate-presets/issues/89)) ([8f8e06a](https://github.com/home-operations/renovate-presets/commit/8f8e06a3aa5b08acc505499efd47f73b089d62a9))

## [6.0.0](https://github.com/home-operations/renovate-presets/compare/5.0.0...6.0.0) (2026-08-07)


### ⚠ BREAKING CHANGES

* make app-specific presets opt-in under apps/ ([#86](https://github.com/home-operations/renovate-presets/issues/86))
* **mise:** Update tool oxfmt (0.61.0 ➔ 0.62.0) ([#87](https://github.com/home-operations/renovate-presets/issues/87))

### Features

* make app-specific presets opt-in under apps/ ([#86](https://github.com/home-operations/renovate-presets/issues/86)) ([f865824](https://github.com/home-operations/renovate-presets/commit/f8658244cdfce86379dbc46c97bd6b0d78e86a48))
* **mise:** Update tool oxfmt (0.61.0 ➔ 0.62.0) ([#87](https://github.com/home-operations/renovate-presets/issues/87)) ([f80f404](https://github.com/home-operations/renovate-presets/commit/f80f404ed39ee2151ff33093df3ff6706fa677e7))

## [5.0.0](https://github.com/home-operations/renovate-presets/compare/4.0.0...5.0.0) (2026-08-05)


### ⚠ BREAKING CHANGES

* **policies:** treat zer0ver 0.x minors as breaking ([#85](https://github.com/home-operations/renovate-presets/issues/85))

### Features

* **policies:** treat zer0ver 0.x minors as breaking ([#85](https://github.com/home-operations/renovate-presets/issues/85)) ([3faf787](https://github.com/home-operations/renovate-presets/commit/3faf7877ae8c4b662176917d8cabe6e03d0580ee))


### Continuous Integration

* **github-action:** update action jdx/mise-action (v4.2.3 ➔ v4.2.4) ([#82](https://github.com/home-operations/renovate-presets/issues/82)) ([6d41f4c](https://github.com/home-operations/renovate-presets/commit/6d41f4cfa51c78d6e59316e5d4498244eef7aabc))


### Miscellaneous Chores

* **mise:** update tool zizmor (1.28.0 ➔ 1.29.0) ([#83](https://github.com/home-operations/renovate-presets/issues/83)) ([f2e3659](https://github.com/home-operations/renovate-presets/commit/f2e3659ea7343ed52eb74d1660eb91623c6d6884))

## [4.0.0](https://github.com/home-operations/renovate-presets/compare/3.0.0...4.0.0) (2026-08-03)


### ⚠ BREAKING CHANGES

* **mise:** Update tool npm:renovate (43.280.1 ➔ 44.3.3) ([#73](https://github.com/home-operations/renovate-presets/issues/73))

### Bug Fixes

* **ci:** fail the merge gate on cancelled jobs ([#76](https://github.com/home-operations/renovate-presets/issues/76)) ([eed270d](https://github.com/home-operations/renovate-presets/commit/eed270da100a55c89a243483d0bf98a4dc015c43))
* **cnpg:** split image name on the last colon, not the first ([#81](https://github.com/home-operations/renovate-presets/issues/81)) ([f272fb4](https://github.com/home-operations/renovate-presets/commit/f272fb45fe6a82dc81e656f4106d6a716173ece5))


### Continuous Integration

* **github-action:** update workflow-lint action (1.0.0 → v1.0.2) ([#79](https://github.com/home-operations/renovate-presets/issues/79)) ([fefc15a](https://github.com/home-operations/renovate-presets/commit/fefc15a8706cd23cc9054113cedc6857dc4a1ace))


### Miscellaneous Chores

* **mise:** prune lockfile to used platforms ([#80](https://github.com/home-operations/renovate-presets/issues/80)) ([a6b77a9](https://github.com/home-operations/renovate-presets/commit/a6b77a9f264fe3968bdb7018a563abfa73a19787))
* **mise:** update tool node (26.5.0 ➔ v26.5.1) ([#77](https://github.com/home-operations/renovate-presets/issues/77)) ([abb356e](https://github.com/home-operations/renovate-presets/commit/abb356ee00ee6f46d30f9bc6dbea8f6ee83fc1cd))
* **mise:** Update tool npm:renovate (43.280.1 ➔ 44.3.3) ([#73](https://github.com/home-operations/renovate-presets/issues/73)) ([1ae0aa7](https://github.com/home-operations/renovate-presets/commit/1ae0aa72dccbbfa5bd90cce79e92a4aa6e30d730))
* **mise:** update tool oxfmt (0.60.0 ➔ 0.61.0) ([#74](https://github.com/home-operations/renovate-presets/issues/74)) ([e9aafc6](https://github.com/home-operations/renovate-presets/commit/e9aafc637eebffdb4eeddced54d88595c9808d5b))
* **release-please:** standardize the release pull request title pattern ([#78](https://github.com/home-operations/renovate-presets/issues/78)) ([6336341](https://github.com/home-operations/renovate-presets/commit/6336341ac2d93bf9576ddf36bbcc4fca8a4d0e24))

## [3.0.0](https://github.com/home-operations/renovate-presets/compare/2.2.0...3.0.0) (2026-07-28)


### ⚠ BREAKING CHANGES

* **github-action:** Update action actions/stale (v10.4.0 ➔ v11.0.0) ([#71](https://github.com/home-operations/renovate-presets/issues/71))

### Bug Fixes

* **mise:** allow the @yarnpkg/libzip trust downgrade ([#64](https://github.com/home-operations/renovate-presets/issues/64)) ([6dac969](https://github.com/home-operations/renovate-presets/commit/6dac96982e7aaf39c9248eaacad0e373acbe3c1a))
* **talosFactory:** ignore factory.talos.dev images matched by generic managers ([#72](https://github.com/home-operations/renovate-presets/issues/72)) ([47397e8](https://github.com/home-operations/renovate-presets/commit/47397e81ac29d89c5b7f0844301ba89c40780385))


### Build System

* **mise:** add actionlint and refresh the lockfile ([#67](https://github.com/home-operations/renovate-presets/issues/67)) ([1b3aece](https://github.com/home-operations/renovate-presets/commit/1b3aece62830cd1eb1747d759c53223cd46e3948))


### Continuous Integration

* gate pull requests on a single Build Success check ([#62](https://github.com/home-operations/renovate-presets/issues/62)) ([969f485](https://github.com/home-operations/renovate-presets/commit/969f4855df4cc675f15154b6324930b37395e862))
* **github-action:** Update action actions/stale (v10.4.0 ➔ v11.0.0) ([#71](https://github.com/home-operations/renovate-presets/issues/71)) ([84c5488](https://github.com/home-operations/renovate-presets/commit/84c54883a967b0dc71b3e0c8fd2368e6b39764cb))
* **github-action:** update action jdx/mise-action (v4.2.1 ➔ v4.2.3) ([#69](https://github.com/home-operations/renovate-presets/issues/69)) ([47be686](https://github.com/home-operations/renovate-presets/commit/47be6869485f9f52489faac9d3c37ff10923a6d1))
* lint workflows with the shared composite action ([#68](https://github.com/home-operations/renovate-presets/issues/68)) ([c3a2850](https://github.com/home-operations/renovate-presets/commit/c3a2850a05fe3509947089dcb0216bc9b8ed3bde))


### Miscellaneous Chores

* standardize release-please changelog sections ([#70](https://github.com/home-operations/renovate-presets/issues/70)) ([7013a38](https://github.com/home-operations/renovate-presets/commit/7013a38c44d14330636e9a2dd253bd9194f85661))

## [2.2.0](https://github.com/home-operations/renovate-presets/compare/2.1.0...2.2.0) (2026-07-25)


### Features

* **cnpg:** track Database extension version pins; loosen vchord-scratch versioning ([#57](https://github.com/home-operations/renovate-presets/issues/57)) ([14023a0](https://github.com/home-operations/renovate-presets/commit/14023a02b9bc4710966be283293b1965019279d1))
* **grafanaDashboards:** support grafana-operator GrafanaDashboard structured fields ([#58](https://github.com/home-operations/renovate-presets/issues/58)) ([2ad360c](https://github.com/home-operations/renovate-presets/commit/2ad360c785a7cb1c619a6d749eed61d48428ccb7))

## [2.1.0](https://github.com/home-operations/renovate-presets/compare/2.0.1...2.1.0) (2026-06-23)


### Features

* add topf talosVersion ([#34](https://github.com/home-operations/renovate-presets/issues/34)) ([c86531b](https://github.com/home-operations/renovate-presets/commit/c86531b0d975d0c07b41bad3f827f62a022b61fb))

## [2.0.1](https://github.com/home-operations/renovate-presets/compare/2.0.0...2.0.1) (2026-06-22)


### Bug Fixes

* update managerFilePatterns to match all files ([15ebbca](https://github.com/home-operations/renovate-presets/commit/15ebbcaa789e23b8efe32252b0d8f68602b15157))

## [2.0.0](https://github.com/home-operations/renovate-presets/compare/1.3.1...2.0.0) (2026-06-10)


### ⚠ BREAKING CHANGES

* digests are fix and add mise semantic commit

### Features

* **deps:** update dependency oxfmt (0.52.0 ➔ 0.53.0) ([#24](https://github.com/home-operations/renovate-presets/issues/24)) ([23731d9](https://github.com/home-operations/renovate-presets/commit/23731d93ca77cc6e2b3857e5c2de4233273ca443))
* **deps:** update dependency oxfmt (0.53.0 ➔ 0.54.0) ([#27](https://github.com/home-operations/renovate-presets/issues/27)) ([71f02c7](https://github.com/home-operations/renovate-presets/commit/71f02c7fe040cbd486f8f03a675c80ad31531ef2))
* **deps:** update node.js (26.1.0 ➔ v26.2.0) ([#18](https://github.com/home-operations/renovate-presets/issues/18)) ([148e918](https://github.com/home-operations/renovate-presets/commit/148e918df95a095d181f77e85beb752703d07153))
* **deps:** update node.js (26.2.0 ➔ v26.3.0) ([#23](https://github.com/home-operations/renovate-presets/issues/23)) ([7f39302](https://github.com/home-operations/renovate-presets/commit/7f39302568ae4d5f8cf4c56988b1a3c7f7c89bcc))
* digests are fix and add mise semantic commit ([73c34a5](https://github.com/home-operations/renovate-presets/commit/73c34a5cee3e3b21407fec39078205a24a2f11af))


### Bug Fixes

* do not add labels to talos datasource PRs ([9fc6726](https://github.com/home-operations/renovate-presets/commit/9fc6726ba78edb321f1891fb12f816b5210195fe))
* **github-release:** update release lefthook (2.1.8 ➔ 2.1.9) ([#22](https://github.com/home-operations/renovate-presets/issues/22)) ([3f781c6](https://github.com/home-operations/renovate-presets/commit/3f781c6330c1a0a68cc568ea69a7ebe231bcaf76))

## [1.3.1](https://github.com/home-operations/renovate-presets/compare/1.3.0...1.3.1) (2026-05-21)


### Bug Fixes

* delete Spegel changelog entry ([899f5c1](https://github.com/home-operations/renovate-presets/commit/899f5c1f4ad299d5817be8aa82045450809c8d1e))


### Miscellaneous Chores

* no v prefix ([2f2464d](https://github.com/home-operations/renovate-presets/commit/2f2464d525e5dd0078625cd72d8eb8dd8e26f7ab))

## [1.3.0](https://github.com/home-operations/renovate-presets/compare/1.2.0...1.3.0) (2026-05-20)


### Features

* add j2 helmfile and kustomize to manager file patterns ([18b9116](https://github.com/home-operations/renovate-presets/commit/18b911654a2df1c1f36b3c380763e2088f499ed0))


### Miscellaneous Chores

* shorten mise tool names and pin to semver ([ced5af0](https://github.com/home-operations/renovate-presets/commit/ced5af0bec42d5f9e9881379a004fcde89c19264))

## [1.2.0](https://github.com/home-operations/renovate-presets/compare/1.1.0...1.2.0) (2026-05-20)


### Features

* add baseConfig ([f3be204](https://github.com/home-operations/renovate-presets/commit/f3be204ef61725e2aa5d9f1c0387c7cd084727ee))


### Miscellaneous Chores

* drop strict lockfile mode to unblock Renovate ([e45aee9](https://github.com/home-operations/renovate-presets/commit/e45aee9cddad0b635be28bd0ea20b5972e803ff0))
* enable strict lockfile mode ([7132740](https://github.com/home-operations/renovate-presets/commit/71327405dac26d1d82a7a59144b31c1f27e1be2c))
* extend lefthook from .github, split editorconfig, mise fmt ([5de51aa](https://github.com/home-operations/renovate-presets/commit/5de51aad4eb78ace0d87e616dc8469b56128985a))
* remove repo-only grouping ([6b3553b](https://github.com/home-operations/renovate-presets/commit/6b3553b7e5c428d518e0325c195dfae90b51cd71))

## [1.1.0](https://github.com/home-operations/renovate-presets/compare/1.0.2...1.1.0) (2026-05-19)


### Features

* add default dependencyDashboardTitle ([e0cc91e](https://github.com/home-operations/renovate-presets/commit/e0cc91e8cb484624e781b483ff00d8e8b346f762))


### Miscellaneous Chores

* add mise lockfile and update hooks ([a23a284](https://github.com/home-operations/renovate-presets/commit/a23a284639c1a93f0624deb77478cf2b7cda942b))

## [1.0.2](https://github.com/home-operations/renovate-presets/compare/1.0.1...1.0.2) (2026-05-19)


### Miscellaneous Chores

* add renovate config semantic commit ([718abcf](https://github.com/home-operations/renovate-presets/commit/718abcf7f1c5d67b5392166a1fb86b8e38b398be))

## [1.0.1](https://github.com/home-operations/renovate-presets/compare/1.0.0...1.0.1) (2026-05-19)


### Bug Fixes

* **deps:** update dependency aqua:evilmartians/lefthook ( 2.1.6 ➔ 2.1.8 ) ([#8](https://github.com/home-operations/renovate-presets/issues/8)) ([a88730d](https://github.com/home-operations/renovate-presets/commit/a88730d64f22f5c722004d3ec24a39b215fcb253))


### Miscellaneous Chores

* dogfood renovate preset ([45c6e41](https://github.com/home-operations/renovate-presets/commit/45c6e41d85568ebdc5da2a984133dd6ff2bc4c31))
* feedback from [@buroa](https://github.com/buroa) ([2e1c2fc](https://github.com/home-operations/renovate-presets/commit/2e1c2fc34a25e056dd7a44f99bbb5c6b1da707b4))
* ignore devcontainers in release-please config ([427889b](https://github.com/home-operations/renovate-presets/commit/427889b366990c1b547d00187cf75557c549442e))
* ignore self config in release-please config ([6d4d23b](https://github.com/home-operations/renovate-presets/commit/6d4d23b80981ff362b5973ad21cd3fbae29d50b5))

## 1.0.0 (2026-05-19)


### Features

* wave 1 of presets ([a8f094e](https://github.com/home-operations/renovate-presets/commit/a8f094edb4345b39797fc4e186d79391512c9fbd))
* wave 2 of amazing overides ([c5c9d87](https://github.com/home-operations/renovate-presets/commit/c5c9d87bbb5157c40e68adf09f689fad4fcf335e))


### Bug Fixes

* also match .yml in talos-factory managerFilePatterns ([c71f9fa](https://github.com/home-operations/renovate-presets/commit/c71f9fac6cabbfed29363e1c63f724aa8dacd338))
* **default:** include .json5 extension in nested preset paths ([82906db](https://github.com/home-operations/renovate-presets/commit/82906db0aaa40eba1e9df12f5f37461a3d1a8132))


### Miscellaneous Chores

* add gen task for default.json ([d231ab1](https://github.com/home-operations/renovate-presets/commit/d231ab1fd7f8863db9e9d57c5027c10653d36a2d))
* add more defaults and update filesnames ([f984f7c](https://github.com/home-operations/renovate-presets/commit/f984f7cf8aa063396549ddac69f151475e91d767))
* add release please config and workflow ([ef85eb5](https://github.com/home-operations/renovate-presets/commit/ef85eb5dc236ab6dbb1367c0955ec6b84cd0de50))
* add shellcheck ([83545a2](https://github.com/home-operations/renovate-presets/commit/83545a2c11996367162b2409c30de26f369ceaa4))
* consolidation and standardization ([44457a2](https://github.com/home-operations/renovate-presets/commit/44457a23e0b72940967e1b349aa5427d50a50785))
* **deps:** update dependency lefthook to v2 ([#1](https://github.com/home-operations/renovate-presets/issues/1)) ([b9a560d](https://github.com/home-operations/renovate-presets/commit/b9a560d97735ea45f3440b7fc20219eef1ee56a9))
* **deps:** update dependency npm:renovate to v43 ([#2](https://github.com/home-operations/renovate-presets/issues/2)) ([d04fac6](https://github.com/home-operations/renovate-presets/commit/d04fac6569224db40ae5bdf72da9e42b328277e6))
* **deps:** update node.js to v24 ([#5](https://github.com/home-operations/renovate-presets/issues/5)) ([e52f784](https://github.com/home-operations/renovate-presets/commit/e52f78499e2ef4098ef0823723b0322bd4dc0aec))
* fix up all the slop ([38da0ec](https://github.com/home-operations/renovate-presets/commit/38da0ecddf6feb1002c46afbc15e2d954a1b11f0))
* glob preset filenames in the validate task ([3e66fe2](https://github.com/home-operations/renovate-presets/commit/3e66fe2edf5313b45ff63d58f63f7452904904f2))
* ignore mise and github deps in release please ([a9aea03](https://github.com/home-operations/renovate-presets/commit/a9aea0358de61366ac197f487c9d2f55177ee03b))
* more slop fixups ([a3f3ed5](https://github.com/home-operations/renovate-presets/commit/a3f3ed58444d0ac97de75a7e5f07ca6470ac8968))
* more standardizing ([33e4687](https://github.com/home-operations/renovate-presets/commit/33e4687500ead0ae1d63340a05ac32a96bdb01d4))
* rename format to lint ([28fd4aa](https://github.com/home-operations/renovate-presets/commit/28fd4aa8c711443a2d78fd0d3903e056cafa8f13))
* update LICENSE ([664e0d4](https://github.com/home-operations/renovate-presets/commit/664e0d4eac78f348c8dd96ba380099d4d3ab9f6b))
* update YAML glob patterns in lefthook config ([d4bf6ce](https://github.com/home-operations/renovate-presets/commit/d4bf6ce3bc5a872ce1d06d90e1ef17df16883f8f))


### Code Refactoring

* group presets by intent and switch default to JSON ([1c09886](https://github.com/home-operations/renovate-presets/commit/1c09886bda5a45976b67db3fbeb9120b2cbc8a45))
