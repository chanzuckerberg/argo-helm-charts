# Changelog

## [2.72.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.72.0...stack-v2.72.1) (2026-12-21)


### Bug Fixes

* **stack:** drop the nginx targets from the service dashboard ([#668](https://github.com/chanzuckerberg/argo-helm-charts/issues/668)) ([ded6fc0](https://github.com/chanzuckerberg/argo-helm-charts/commit/ded6fc05368d9a185f1a74f670f990c9615bc005))

## [2.72.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.71.0...stack-v2.72.0) (2026-12-16)


### Features

* **stack:** render securityContext in cron jobs ([#659](https://github.com/chanzuckerberg/argo-helm-charts/issues/659)) ([e73c1ef](https://github.com/chanzuckerberg/argo-helm-charts/commit/e73c1ef6519418143b038c36244165846d9481bd))

## [2.71.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.70.1...stack-v2.71.0) (2026-12-11)


### Features

* **stack:** support named HTTPRoute path rules ([#664](https://github.com/chanzuckerberg/argo-helm-charts/issues/664)) ([f978fff](https://github.com/chanzuckerberg/argo-helm-charts/commit/f978fffb74aeb57fcec2e378f5909ec8a30da4af))

## [2.70.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.70.0...stack-v2.70.1) (2026-12-08)


### Bug Fixes

* **stack:** resolve vanity ListenerSet ownership under fullnameOverride ([#662](https://github.com/chanzuckerberg/argo-helm-charts/issues/662)) ([53f01bb](https://github.com/chanzuckerberg/argo-helm-charts/commit/53f01bbb7dc4189299d99b68914f5d9d86dedaab))

## [2.70.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.69.0...stack-v2.70.0) (2026-12-07)


### Features

* **stack:** add GitOps Agent resources and networking ([#644](https://github.com/chanzuckerberg/argo-helm-charts/issues/644)) ([0da1adc](https://github.com/chanzuckerberg/argo-helm-charts/commit/0da1adc8009685cc500b43c59d99723c026c4d85))

## [2.69.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.68.2...stack-v2.69.0) (2026-11-20)


### Features

* **stack:** add gateway.authentication, with explicit public or protected routing using protectedPaths ([#594](https://github.com/chanzuckerberg/argo-helm-charts/issues/594)) ([5244520](https://github.com/chanzuckerberg/argo-helm-charts/commit/524452027717e43ed89567315d6e5dddb79102fc))


### Bug Fixes

* **stack:** include the skipAuth -public route in dashboard Envoy panels ([#641](https://github.com/chanzuckerberg/argo-helm-charts/issues/641)) ([79d0f6f](https://github.com/chanzuckerberg/argo-helm-charts/commit/79d0f6fafb6334b0e25e50020cf7aca737e6f741))

## [2.68.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.68.1...stack-v2.68.2) (2026-11-19)


### Bug Fixes

* **stack:** refuse SecurityPolicies that Envoy Gateway would drop for pass-through auth ([#637](https://github.com/chanzuckerberg/argo-helm-charts/issues/637)) ([ae64c37](https://github.com/chanzuckerberg/argo-helm-charts/commit/ae64c37926645fd2edf53ece9a59a9cbb321f977))

## [2.68.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.68.0...stack-v2.68.1) (2026-11-11)


### Bug Fixes

* **stack:** strip oauth2-proxy identity headers on the skipAuth public route ([#610](https://github.com/chanzuckerberg/argo-helm-charts/issues/610)) ([bcd956b](https://github.com/chanzuckerberg/argo-helm-charts/commit/bcd956b25cb8a6ba72be2820e8282552a98ea6cc))

## [2.68.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.67.0...stack-v2.68.0) (2026-11-11)


### Features

* **stack:** pin the basic-auth realm with a route-scoped responseOverride ([#631](https://github.com/chanzuckerberg/argo-helm-charts/issues/631)) ([bb06173](https://github.com/chanzuckerberg/argo-helm-charts/commit/bb06173c45f575c18200d51364965d2402fe6434))

## [2.67.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.66.1...stack-v2.67.0) (2026-11-10)


### Features

* **stack:** gateway equivalents for nginx use-regex and rewrite-target ([#629](https://github.com/chanzuckerberg/argo-helm-charts/issues/629)) ([7111ee8](https://github.com/chanzuckerberg/argo-helm-charts/commit/7111ee8464c7141c9b7fd4ad32264d366f963e42))

## [2.66.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.66.0...stack-v2.66.1) (2026-11-06)


### Bug Fixes

* **stack:** fail the render when a gateway-only service routes to a disabled oauth2-proxy ([#626](https://github.com/chanzuckerberg/argo-helm-charts/issues/626)) ([48d9eaa](https://github.com/chanzuckerberg/argo-helm-charts/commit/48d9eaaf3c60363615f9efa09f2d6322661d0adc))

## [2.66.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.65.0...stack-v2.66.0) (2026-11-04)


### Features

* **stack:** attach platform registry credentials ([#620](https://github.com/chanzuckerberg/argo-helm-charts/issues/620)) ([5ddb307](https://github.com/chanzuckerberg/argo-helm-charts/commit/5ddb30743f5bb1c96a5a66f610a7875102fe214f))

## [2.65.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.64.0...stack-v2.65.0) (2026-10-29)


### Features

* **stack:** add gateway.requestBuffer for proxy-body-size parity (CCIE-7631) ([#612](https://github.com/chanzuckerberg/argo-helm-charts/issues/612)) ([b59ea60](https://github.com/chanzuckerberg/argo-helm-charts/commit/b59ea607a94a05a2fc97873230a5f9f43a3b4fb9))

## [2.64.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.63.0...stack-v2.64.0) (2026-10-28)


### Features

* **stack:** let gateway.skipAuth express Exact paths ([#607](https://github.com/chanzuckerberg/argo-helm-charts/issues/607)) ([ef806c8](https://github.com/chanzuckerberg/argo-helm-charts/commit/ef806c8e43f71c1aa328605a284ce74ca65ceff1))
* **stack:** render volumes and volumeMounts in cron jobs (CCIE-7636) ([#609](https://github.com/chanzuckerberg/argo-helm-charts/issues/609)) ([9c53443](https://github.com/chanzuckerberg/argo-helm-charts/commit/9c534433e803ee947ab6999b8c448a22b42b7ddd))


### Bug Fixes

* **stack:** gateway.skipAuth had no effect for non-OIDC policies ([#608](https://github.com/chanzuckerberg/argo-helm-charts/issues/608)) ([50303ec](https://github.com/chanzuckerberg/argo-helm-charts/commit/50303ecd86e221daf15b4bf72b62bdc4f65b94e6))
* **stack:** stop oauth2-proxy trusting client-supplied forwarded headers ([#597](https://github.com/chanzuckerberg/argo-helm-charts/issues/597)) ([b3bc090](https://github.com/chanzuckerberg/argo-helm-charts/commit/b3bc090f23ca911c3e0d5c3d43913c6687c65f13))

## [2.63.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.62.1...stack-v2.63.0) (2026-10-26)


### Features

* **stack:** stop rendering GrafanaFolder CRs and use Argus's grafanaFolderUID (CCIE-7593) ([#603](https://github.com/chanzuckerberg/argo-helm-charts/issues/603)) ([d3b0f2f](https://github.com/chanzuckerberg/argo-helm-charts/commit/d3b0f2f02da8a7fd23af4a4c254857a97ee00423))

## [2.62.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.62.0...stack-v2.62.1) (2026-10-21)


### Bug Fixes

* **stack:** render one vanity ListenerSet per host, not per service (CCIE-7595) ([#601](https://github.com/chanzuckerberg/argo-helm-charts/issues/601)) ([410a784](https://github.com/chanzuckerberg/argo-helm-charts/commit/410a7841b150af6b1d245c9d264e1e67b4d5d85e))

## [2.62.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.61.1...stack-v2.62.0) (2026-10-16)


### Features

* **stack:** let an OIDC policy pass bearer-token clients to its JWT provider ([#587](https://github.com/chanzuckerberg/argo-helm-charts/issues/587)) ([6ca6bef](https://github.com/chanzuckerberg/argo-helm-charts/commit/6ca6bef2445252e004205bdf8a5a0583525e5c0f))

## [2.61.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.61.0...stack-v2.61.1) (2026-10-15)


### Bug Fixes

* **stack:** anchor skipAuth paths so a query string cannot bypass auth [CCIE-7552] ([#588](https://github.com/chanzuckerberg/argo-helm-charts/issues/588)) ([e335d27](https://github.com/chanzuckerberg/argo-helm-charts/commit/e335d27df3729a4783b66345914ac3546b2cfc0c))

## [2.61.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.60.0...stack-v2.61.0) (2026-10-08)


### Features

* **stack:** render JWT claimToHeaders and add an identity-header policy ([#582](https://github.com/chanzuckerberg/argo-helm-charts/issues/582)) ([e661e92](https://github.com/chanzuckerberg/argo-helm-charts/commit/e661e9265fae1d3dca2e6c69a4385306e41b9d02))

## [2.60.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.59.1...stack-v2.60.0) (2026-10-02)


### Features

* **stack:** project a policy's OIDC client secret under Envoy's key name ([#580](https://github.com/chanzuckerberg/argo-helm-charts/issues/580)) ([1281acd](https://github.com/chanzuckerberg/argo-helm-charts/commit/1281acd7c32acbae7b7052280ac10c1db5c180ec))

## [2.59.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.59.0...stack-v2.59.1) (2026-09-30)


### Bug Fixes

* **stack:** stop one stack's teardown deleting a shared S3 claim ([#578](https://github.com/chanzuckerberg/argo-helm-charts/issues/578)) ([d8f4f6e](https://github.com/chanzuckerberg/argo-helm-charts/commit/d8f4f6e9e0f7f66b85aad4850dda70fdcec48142))

## [2.59.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.58.0...stack-v2.59.0) (2026-09-30)


### Features

* **stack:** restore the HTTP-to-HTTPS redirect lost when moving to the gateway ([#576](https://github.com/chanzuckerberg/argo-helm-charts/issues/576)) ([d57adff](https://github.com/chanzuckerberg/argo-helm-charts/commit/d57adff09904a8425c84a60484ea234138c22b98))

## [2.58.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.57.1...stack-v2.58.0) (2026-09-29)


### Features

* **stack:** allow upstream TLS without certificate verification ([#574](https://github.com/chanzuckerberg/argo-helm-charts/issues/574)) ([121fd0c](https://github.com/chanzuckerberg/argo-helm-charts/commit/121fd0c789ab0306ce83463d57be398597153ff6))

## [2.57.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.57.0...stack-v2.57.1) (2026-09-16)


### Bug Fixes

* **stack:** make skipAuth paths public on per-rule vanity hosts ([#564](https://github.com/chanzuckerberg/argo-helm-charts/issues/564)) ([18352f6](https://github.com/chanzuckerberg/argo-helm-charts/commit/18352f6f64a3b9eb352b95d6e56dc855a2f6ff7d))

## [2.57.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.56.0...stack-v2.57.0) (2026-09-16)


### Features

* add terminationGracePeriodSeconds ([#562](https://github.com/chanzuckerberg/argo-helm-charts/issues/562)) ([fc8b544](https://github.com/chanzuckerberg/argo-helm-charts/commit/fc8b544ff8f723157e20426819457bb869193cf0))

## [2.56.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.55.0...stack-v2.56.0) (2026-09-08)


### Features

* **stack:** default forwardIDToken so apps need no identity config ([#560](https://github.com/chanzuckerberg/argo-helm-charts/issues/560)) ([dfc83ae](https://github.com/chanzuckerberg/argo-helm-charts/commit/dfc83ae85b5cba00460e417d805611ec6890dc4d))
* **stack:** expose oidc.forwardIDToken to unblock identity-header apps ([#557](https://github.com/chanzuckerberg/argo-helm-charts/issues/557)) ([5e6496d](https://github.com/chanzuckerberg/argo-helm-charts/commit/5e6496da2b585e796a7552851538518f836f2648))

## [2.55.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.54.0...stack-v2.55.0) (2026-09-04)


### Features

* **stack:** named SecurityPolicies so services can share an OIDC session ([#549](https://github.com/chanzuckerberg/argo-helm-charts/issues/549)) ([fbb1746](https://github.com/chanzuckerberg/argo-helm-charts/commit/fbb17467861f7159ba33e66767b6f3725956101d))

## [2.54.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.53.0...stack-v2.54.0) (2026-08-28)


### Features

* **stack:** serve dashboard routing panels from Envoy metrics on gateway stacks (CCIE-7210) ([#547](https://github.com/chanzuckerberg/argo-helm-charts/issues/547)) ([2a41a18](https://github.com/chanzuckerberg/argo-helm-charts/commit/2a41a1807548c3d91300fcad6c0a3035739cc018))

## [2.53.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.52.0...stack-v2.53.0) (2026-08-27)


### Features

* **stack:** expose the Deployment update strategy so services can set maxSurge (CCIE-7240) ([#545](https://github.com/chanzuckerberg/argo-helm-charts/issues/545)) ([7f10294](https://github.com/chanzuckerberg/argo-helm-charts/commit/7f102943a0c07de372cb196bdcba98c8134fe087))

## [2.52.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.51.0...stack-v2.52.0) (2026-08-27)


### Features

* **stack:** add pdb.minAvailable and repair multi-service PDB rendering (CCIE-7240) ([#544](https://github.com/chanzuckerberg/argo-helm-charts/issues/544)) ([be44d91](https://github.com/chanzuckerberg/argo-helm-charts/commit/be44d911cc52a5b4b03e7ea051e4177327ae2fd6))

## [2.51.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.50.1...stack-v2.51.0) (2026-08-26)


### Features

* **stack:** ADI-259 - Add support for multiple JWT providers ([#540](https://github.com/chanzuckerberg/argo-helm-charts/issues/540)) ([6e5e32b](https://github.com/chanzuckerberg/argo-helm-charts/commit/6e5e32bd6f385b8e6a44a12add4a6f1ef78e8a6c))

## [2.50.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.50.0...stack-v2.50.1) (2026-08-25)


### Bug Fixes

* **stack:** dedupe rendered env entries by name, later holders win ([#537](https://github.com/chanzuckerberg/argo-helm-charts/issues/537)) ([9f8f3d4](https://github.com/chanzuckerberg/argo-helm-charts/commit/9f8f3d43890cda1adcd665f60d19292bb3170c41))

## [2.50.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.49.1...stack-v2.50.0) (2026-08-24)


### Features

* **stack:** default Strict-Transport-Security on gateway HTTPRoutes ([#535](https://github.com/chanzuckerberg/argo-helm-charts/issues/535)) ([2aec633](https://github.com/chanzuckerberg/argo-helm-charts/commit/2aec63309545e8d7ec97a84d99bc1f22dae3ca92))

## [2.49.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.49.0...stack-v2.49.1) (2026-07-30)


### Bug Fixes

* **stack:** drop per-service OIDC credential merging ([#527](https://github.com/chanzuckerberg/argo-helm-charts/issues/527)) ([fb072cb](https://github.com/chanzuckerberg/argo-helm-charts/commit/fb072cb17d7c393decbcbfc81ca222c195a6b4b1))

## [2.49.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.48.0...stack-v2.49.0) (2026-07-30)


### Features

* **stack:** read global OIDC base credentials from cluster secret ([#525](https://github.com/chanzuckerberg/argo-helm-charts/issues/525)) ([00d2f19](https://github.com/chanzuckerberg/argo-helm-charts/commit/00d2f199e36a335e6ad5a6e05d1c39abcb972486))

## [2.48.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.47.0...stack-v2.48.0) (2026-07-30)


### Features

* **stack:** opt-in gateway.jwt for Bearer-token auth on the Envoy SecurityPolicy ([#518](https://github.com/chanzuckerberg/argo-helm-charts/issues/518)) ([7448977](https://github.com/chanzuckerberg/argo-helm-charts/commit/74489771e5971ea20f4b8d301d3947c47e633dff))


### Bug Fixes

* **oidc:** stop adding redundant root HTTPRoute rule when callback already covered ([#522](https://github.com/chanzuckerberg/argo-helm-charts/issues/522)) ([c756557](https://github.com/chanzuckerberg/argo-helm-charts/commit/c75655789c01fcd5da1e956b7c5f79d89bb3ffff))

## [2.47.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.46.0...stack-v2.47.0) (2026-07-27)


### Features

* **oidc:** let argus set secret override the gateway OIDC client ([#520](https://github.com/chanzuckerberg/argo-helm-charts/issues/520)) ([349d55b](https://github.com/chanzuckerberg/argo-helm-charts/commit/349d55b34135e311d6301cb0016bab65165e4157))


### Bug Fixes

* Remove default sticky sessions ([#465](https://github.com/chanzuckerberg/argo-helm-charts/issues/465)) ([9c45d9d](https://github.com/chanzuckerberg/argo-helm-charts/commit/9c45d9d9f7ba863e16b92a14eaf84fa5bd9c0d2b))

## [2.46.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.45.0...stack-v2.46.0) (2026-07-17)


### Features

* **stack:** gateway OIDC 401 semantics (denyRedirect + apiRoutes), deterministic cookie names ([#513](https://github.com/chanzuckerberg/argo-helm-charts/issues/513)) ([a55f917](https://github.com/chanzuckerberg/argo-helm-charts/commit/a55f9177f2ac609b826cc05df13273ae7e8c7404))

## [2.45.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.44.0...stack-v2.45.0) (2026-07-16)


### Features

* **stack:** right-size oidcProxy default resources ([#514](https://github.com/chanzuckerberg/argo-helm-charts/issues/514)) ([9429b84](https://github.com/chanzuckerberg/argo-helm-charts/commit/9429b848a9006bfb9730fc07a18565319c7fa146))

## [2.44.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.43.2...stack-v2.44.0) (2026-07-14)


### Features

* **stack:** relax Grafana CR resync and default dashboard refresh [CCIE-6793] ([#508](https://github.com/chanzuckerberg/argo-helm-charts/issues/508)) ([9e544d0](https://github.com/chanzuckerberg/argo-helm-charts/commit/9e544d04dbdab8773ebee149b1987cff9e474fbd))


### Misc

* gateway.oidcProtected works with zero extra configuration ([#510](https://github.com/chanzuckerberg/argo-helm-charts/issues/510)) ([3ddfef0](https://github.com/chanzuckerberg/argo-helm-charts/commit/3ddfef0f0950a09a32d1fdea02f479c10234af7c))

## [2.43.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.43.1...stack-v2.43.2) (2026-07-09)


### Bug Fixes

* **stack:** oidc-proxy envFrom and skipAuth render errors, vanity OIDC route attachment ([#506](https://github.com/chanzuckerberg/argo-helm-charts/issues/506)) ([ad8cb63](https://github.com/chanzuckerberg/argo-helm-charts/commit/ad8cb6329475b2816f32fbb200860cf516052591))

## [2.43.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.43.0...stack-v2.43.1) (2026-07-09)


### Bug Fixes

* **stack:** fix YAML parse error in gateway-oidc when paths lack a root entry ([#504](https://github.com/chanzuckerberg/argo-helm-charts/issues/504)) ([8bc92e5](https://github.com/chanzuckerberg/argo-helm-charts/commit/8bc92e5e31c0efc484007fe5626683f5c27e3043))

## [2.43.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.42.0...stack-v2.43.0) (2026-07-08)


### Features

* ingress/gateway coexistence with a gateway.dnsOwner DNS flip ([#500](https://github.com/chanzuckerberg/argo-helm-charts/issues/500)) ([3a61ee9](https://github.com/chanzuckerberg/argo-helm-charts/commit/3a61ee9511314b43dc7f13ffa0f83d10b90eb81c))


### Bug Fixes

* **stack:** count 3xx as success in service dashboard rate panels ([#472](https://github.com/chanzuckerberg/argo-helm-charts/issues/472)) ([16427e2](https://github.com/chanzuckerberg/argo-helm-charts/commit/16427e255056ab62fd1042d1b85701c4b44a104e))

## [2.42.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.41.0...stack-v2.42.0) (2026-07-06)


### Features

* **oidc:** default OIDC config from global secret ([#496](https://github.com/chanzuckerberg/argo-helm-charts/issues/496)) ([c2ad274](https://github.com/chanzuckerberg/argo-helm-charts/commit/c2ad274f67a9decacf83695dc9dc0fa8dc11746c))

## [2.41.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.40.0...stack-v2.41.0) (2026-06-30)


### Features

* first-class gateway values for nginx-annotation parity ([#490](https://github.com/chanzuckerberg/argo-helm-charts/issues/490)) ([673c648](https://github.com/chanzuckerberg/argo-helm-charts/commit/673c6482a0c47fea22e71ffd0f147c7f04cd2160))
* per-rule vanity hosts (a ListenerSet per gateway.rules entry) ([#489](https://github.com/chanzuckerberg/argo-helm-charts/issues/489)) ([61c213b](https://github.com/chanzuckerberg/argo-helm-charts/commit/61c213be55595cf244f9bf6d8ff55950621677e3))
* Self-serve vanity-domain TLS via Gateway API ListenerSet (CCIE-6643) ([#488](https://github.com/chanzuckerberg/argo-helm-charts/issues/488)) ([3e6257c](https://github.com/chanzuckerberg/argo-helm-charts/commit/3e6257c8aa9b3cfc6a2bcbbbc213597c39ea30c4))
* **stack:** default 60s DNS TTL on Ingress and HTTPRoute records (CCIE-6707) ([#483](https://github.com/chanzuckerberg/argo-helm-charts/issues/483)) ([e4e2637](https://github.com/chanzuckerberg/argo-helm-charts/commit/e4e26376105a402f54a377021d9d86de65f6438c))

## [2.40.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.39.0...stack-v2.40.0) (2026-06-10)


### Features

* add cpu and memory usage as default charts in per-stack grafana dashboards ([#473](https://github.com/chanzuckerberg/argo-helm-charts/issues/473)) ([b3fb6b8](https://github.com/chanzuckerberg/argo-helm-charts/commit/b3fb6b8ef2fe310ea4808d9c5c7bcdb5dfebecfd))

## [2.39.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.38.0...stack-v2.39.0) (2026-06-02)


### Features

* **stack:** forward ttlSecondsAfterFinished to CronJob jobTemplate ([#466](https://github.com/chanzuckerberg/argo-helm-charts/issues/466)) ([26ba225](https://github.com/chanzuckerberg/argo-helm-charts/commit/26ba22508651c79ae41ab0c5fa890219b52abaaa))

## [2.38.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.37.0...stack-v2.38.0) (2026-05-21)


### Features

* **stack:** render podAnnotations + podLabels on CronJob jobTemplate ([#463](https://github.com/chanzuckerberg/argo-helm-charts/issues/463)) ([d049da3](https://github.com/chanzuckerberg/argo-helm-charts/commit/d049da3f20c8f3fcb371321be25b35e40c80a1aa))

## [2.37.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.36.0...stack-v2.37.0) (2026-05-20)


### Features

* **stack:** forward suspend/completions/parallelism/completionMode to CronJob ([#460](https://github.com/chanzuckerberg/argo-helm-charts/issues/460)) ([9ec53f7](https://github.com/chanzuckerberg/argo-helm-charts/commit/9ec53f788894bd4225cd44518caec3c80a9e872b))

## [2.36.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.35.2...stack-v2.36.0) (2026-05-19)


### Features

* **stack:** expose Job spec.completionMode ([#458](https://github.com/chanzuckerberg/argo-helm-charts/issues/458)) ([7abc479](https://github.com/chanzuckerberg/argo-helm-charts/commit/7abc47996f4f8467f63f1b756bbc6655b3cabbf5))

## [2.35.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.35.1...stack-v2.35.2) (2026-04-28)


### Misc

* use uids for referencing folders ([#452](https://github.com/chanzuckerberg/argo-helm-charts/issues/452)) ([912bd00](https://github.com/chanzuckerberg/argo-helm-charts/commit/912bd008fe9d95b23720a69b38aa17ebc1e97b8f))

## [2.35.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.35.0...stack-v2.35.1) (2026-04-28)


### Bug Fixes

* replace grafana folder uid with checksum when it is too long ([#450](https://github.com/chanzuckerberg/argo-helm-charts/issues/450)) ([b4defa7](https://github.com/chanzuckerberg/argo-helm-charts/commit/b4defa7eb063b162154e72a2381596044f353066))

## [2.35.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.34.0...stack-v2.35.0) (2026-04-22)


### Features

* upgrade ESO api versions in stack chart dependencies ([#448](https://github.com/chanzuckerberg/argo-helm-charts/issues/448)) ([6f42fc0](https://github.com/chanzuckerberg/argo-helm-charts/commit/6f42fc01382fbdf673ed9cc77312beded9f8e3ac))

## [2.34.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.33.5...stack-v2.34.0) (2026-04-22)


### Features

* upgrade ESO api versions ([#447](https://github.com/chanzuckerberg/argo-helm-charts/issues/447)) ([325aee1](https://github.com/chanzuckerberg/argo-helm-charts/commit/325aee13e3e48a37f66faab84dd3d36e9ed0029e))

## [2.33.5](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.33.4...stack-v2.33.5) (2026-04-21)


### Bug Fixes

* release please version release broken ([#443](https://github.com/chanzuckerberg/argo-helm-charts/issues/443)) ([1ae5eb1](https://github.com/chanzuckerberg/argo-helm-charts/commit/1ae5eb12be74719b571b443f0bff2c97ad3a58df))

## [2.33.4](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.33.3...stack-v2.33.4) (2026-04-16)


### Bug Fixes

* prevent grafana folder deletion ([#436](https://github.com/chanzuckerberg/argo-helm-charts/issues/436)) ([28c9a54](https://github.com/chanzuckerberg/argo-helm-charts/commit/28c9a54efb721a0e4c9a814b24cdee6d229d2f63))

## [2.33.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.33.2...stack-v2.33.3) (2026-04-14)


### Bug Fixes

* remove sync waves that didn't have intended fix ([#438](https://github.com/chanzuckerberg/argo-helm-charts/issues/438)) ([50aca54](https://github.com/chanzuckerberg/argo-helm-charts/commit/50aca545592aba161752924ac77c1b31e3e04a6a))

## [2.33.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.33.1...stack-v2.33.2) (2026-04-14)


### Bug Fixes

* use ingress label instead of service label so panels still work when oidc is used ([#437](https://github.com/chanzuckerberg/argo-helm-charts/issues/437)) ([b028f77](https://github.com/chanzuckerberg/argo-helm-charts/commit/b028f77328283abb0b5a3a8d75cf4cb42bbd8188))

## [2.33.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.33.0...stack-v2.33.1) (2026-04-07)


### Bug Fixes

* add sync waves to fix 'Dashboard could not be read' errors ([#432](https://github.com/chanzuckerberg/argo-helm-charts/issues/432)) ([ea5238d](https://github.com/chanzuckerberg/argo-helm-charts/commit/ea5238d3b2efe6e6a4412cc61c17c3fb1112e6ac))

## [2.33.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.32.0...stack-v2.33.0) (2026-04-02)


### Features

* **stack:** support Helm templating in KEDA trigger metadata ([#427](https://github.com/chanzuckerberg/argo-helm-charts/issues/427)) ([1af2f49](https://github.com/chanzuckerberg/argo-helm-charts/commit/1af2f499c9f6aae9a516cc4fc15b674889cf84cd))

## [2.32.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.31.0...stack-v2.32.0) (2026-04-02)


### Features

* Add MaxMind GeoIP blocking and gateway auto-enable logic ([#417](https://github.com/chanzuckerberg/argo-helm-charts/issues/417)) ([f34e01e](https://github.com/chanzuckerberg/argo-helm-charts/commit/f34e01ef7c42e272589ca39eaf47ba038fb0d604))
* **stack:** add native KEDA autoscaling support ([#424](https://github.com/chanzuckerberg/argo-helm-charts/issues/424)) ([6ebbb43](https://github.com/chanzuckerberg/argo-helm-charts/commit/6ebbb43cfd93febf53353b60c134db0e62f104c8))

## [2.31.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.30.0...stack-v2.31.0) (2026-03-23)


### Features

* Auto-disable conflicting routing methods per service ([#413](https://github.com/chanzuckerberg/argo-helm-charts/issues/413)) ([68f46c5](https://github.com/chanzuckerberg/argo-helm-charts/commit/68f46c5e73aebb534c95a48c19fadc6fde20c988))

## [2.30.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.29.4...stack-v2.30.0) (2026-03-20)


### Features

* allow vanity urls ([#410](https://github.com/chanzuckerberg/argo-helm-charts/issues/410)) ([9ad847c](https://github.com/chanzuckerberg/argo-helm-charts/commit/9ad847c5f362ba1eb05d9d0ac0457cd1e89bd70c))

## [2.29.4](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.29.3...stack-v2.29.4) (2026-03-19)


### Bug Fixes

* Enforce mutual exclusivity between gateway and ingress ([#406](https://github.com/chanzuckerberg/argo-helm-charts/issues/406)) ([0bb9060](https://github.com/chanzuckerberg/argo-helm-charts/commit/0bb90606d1b4a0086d9c244228ac7aa3d9ad35ac))

## [2.29.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.29.2...stack-v2.29.3) (2026-03-19)


### Bug Fixes

* Use data field in ExternalSecret and fix cookieNames null value ([#404](https://github.com/chanzuckerberg/argo-helm-charts/issues/404)) ([d9e524b](https://github.com/chanzuckerberg/argo-helm-charts/commit/d9e524bb97b8231ab6e794068ae980bddfc1f295))

## [2.29.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.29.1...stack-v2.29.2) (2026-03-18)


### Bug Fixes

* Remove clientSecret.key and create ExternalSecret for Envoy Gateway OIDC ([#402](https://github.com/chanzuckerberg/argo-helm-charts/issues/402)) ([8389785](https://github.com/chanzuckerberg/argo-helm-charts/commit/83897859fd908b9737e1af90e91ccfbb26c213fb))

## [2.29.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.29.0...stack-v2.29.1) (2026-03-18)


### Bug Fixes

* Require explicit clientID/issuer config for oidcProxyGateway ([#400](https://github.com/chanzuckerberg/argo-helm-charts/issues/400)) ([036ea23](https://github.com/chanzuckerberg/argo-helm-charts/commit/036ea23019d0f81f199144ebb8ba56f4b09abcb4))

## [2.29.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.28.0...stack-v2.29.0) (2026-03-18)


### Features

* Auto-discover OIDC issuer and add skipAuth support for oidcProxyGateway ([#398](https://github.com/chanzuckerberg/argo-helm-charts/issues/398)) ([6fcfce3](https://github.com/chanzuckerberg/argo-helm-charts/commit/6fcfce3a0d32d016d4deea19531deee7336caafc))

## [2.28.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.27.0...stack-v2.28.0) (2026-03-17)


### Features

* Auto-generate redirectURL for oidcProxyGateway ([#396](https://github.com/chanzuckerberg/argo-helm-charts/issues/396)) ([5931bab](https://github.com/chanzuckerberg/argo-helm-charts/commit/5931babc1dc3e194b3277eb62edad20c7a7b6c5a))

## [2.27.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.26.1...stack-v2.27.0) (2026-03-17)


### Features

* redo client id and secret entry for envoy oidc ([#392](https://github.com/chanzuckerberg/argo-helm-charts/issues/392)) ([7dc154f](https://github.com/chanzuckerberg/argo-helm-charts/commit/7dc154fdcd46f34b03a56d033503ad7af5b41eef))

## [2.26.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.26.0...stack-v2.26.1) (2026-03-16)


### Bug Fixes

* use on() group_left for error percent chart ([#393](https://github.com/chanzuckerberg/argo-helm-charts/issues/393)) ([191e390](https://github.com/chanzuckerberg/argo-helm-charts/commit/191e390923c7b390e65adbc0fdc603ce90311a7a))

## [2.26.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.25.0...stack-v2.26.0) (2026-03-13)


### Features

* HTTPRoute support for stack chart ([#391](https://github.com/chanzuckerberg/argo-helm-charts/issues/391)) ([0599b22](https://github.com/chanzuckerberg/argo-helm-charts/commit/0599b22e1dbb34a8ccbab51f06dc6e9c98af26eb))

## [2.25.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.24.1...stack-v2.25.0) (2026-02-18)


### Features

* set sync-wave annotation on critical resources to a very low number to ensure they are created first ([#384](https://github.com/chanzuckerberg/argo-helm-charts/issues/384)) ([44673a6](https://github.com/chanzuckerberg/argo-helm-charts/commit/44673a6b991ce58bdce15341f34fbd3ff028e3b3))

## [2.24.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.24.0...stack-v2.24.1) (2026-01-16)


### Bug Fixes

* panel sections assumed static height when it should be dynamically calculated ([#356](https://github.com/chanzuckerberg/argo-helm-charts/issues/356)) ([4aa9c3a](https://github.com/chanzuckerberg/argo-helm-charts/commit/4aa9c3ac8d2a8db5838c36ed308c70986d60f665))
* wrong number of args for round ([#358](https://github.com/chanzuckerberg/argo-helm-charts/issues/358)) ([8998efb](https://github.com/chanzuckerberg/argo-helm-charts/commit/8998efbc330d2ab56c65de1b9094bd1ab0874b0d))

## [2.24.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.23.1...stack-v2.24.0) (2026-01-15)


### Features

* allow adding custom charts to per-stack dashboards ([#355](https://github.com/chanzuckerberg/argo-helm-charts/issues/355)) ([68ead54](https://github.com/chanzuckerberg/argo-helm-charts/commit/68ead542ca9124a792e7f97aa521568d6259203e))

## [2.23.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.23.0...stack-v2.23.1) (2026-01-05)


### Bug Fixes

* allow users to pass in stackName into volume ([#350](https://github.com/chanzuckerberg/argo-helm-charts/issues/350)) ([6af8212](https://github.com/chanzuckerberg/argo-helm-charts/commit/6af8212b09ce4fcbd5ba134062db3697b472592c))
* pin unit test chart version to avoid release breaking snapshot ([#346](https://github.com/chanzuckerberg/argo-helm-charts/issues/346)) ([6d73c2b](https://github.com/chanzuckerberg/argo-helm-charts/commit/6d73c2b76086a3488b5075aca19aeab4d48e2a19))

## [2.23.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.22.0...stack-v2.23.0) (2025-11-26)


### Features

* automatically configure Argus Event annotations in per-stack Grafana Dashboards ([#332](https://github.com/chanzuckerberg/argo-helm-charts/issues/332)) ([29a696e](https://github.com/chanzuckerberg/argo-helm-charts/commit/29a696e5af16329024dc29e3c0357206e66f0474))

## [2.22.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.21.0...stack-v2.22.0) (2025-11-24)


### Features

* Enable grafana dashboards by default ([#324](https://github.com/chanzuckerberg/argo-helm-charts/issues/324)) ([a963c9b](https://github.com/chanzuckerberg/argo-helm-charts/commit/a963c9bdca3cdf6a588685793340ef74dcdf870d))
* migrate per stack dashboards to central-grafana ([#330](https://github.com/chanzuckerberg/argo-helm-charts/issues/330)) ([0307e9d](https://github.com/chanzuckerberg/argo-helm-charts/commit/0307e9d833b3a623a4ef0da282241cb14a3f4ecf))

## [2.21.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.20.1...stack-v2.21.0) (2025-11-19)


### Features

* make stack dashboards have a deterministic url ([#325](https://github.com/chanzuckerberg/argo-helm-charts/issues/325)) ([91f3a97](https://github.com/chanzuckerberg/argo-helm-charts/commit/91f3a9710b266d88861961383c31057427da23da))

## [2.20.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.20.0...stack-v2.20.1) (2025-11-19)


### Misc

* remove linkerd from future stacks ([#319](https://github.com/chanzuckerberg/argo-helm-charts/issues/319)) ([7a17078](https://github.com/chanzuckerberg/argo-helm-charts/commit/7a170782a0f2d46d268c82cab96aab8dcbc14445))

## [2.20.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.19.1...stack-v2.20.0) (2025-11-19)


### Features

* add argus metadata to selector labels to prepare for policies ([#321](https://github.com/chanzuckerberg/argo-helm-charts/issues/321)) ([d74c5f5](https://github.com/chanzuckerberg/argo-helm-charts/commit/d74c5f5f1d22ec80ae341dd9fce24484271925e2))

## [2.19.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.19.0...stack-v2.19.1) (2025-11-14)


### Bug Fixes

* use patched argus-config ([#316](https://github.com/chanzuckerberg/argo-helm-charts/issues/316)) ([44c255b](https://github.com/chanzuckerberg/argo-helm-charts/commit/44c255b49cbc34cb8752a2ec3a7cb18f2e57dbb5))

## [2.19.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.18.0...stack-v2.19.0) (2025-11-14)


### Features

* add default grafana dashboard charts for cronjobs ([#311](https://github.com/chanzuckerberg/argo-helm-charts/issues/311)) ([6178212](https://github.com/chanzuckerberg/argo-helm-charts/commit/61782127de2cf17cde41c9b5422f441b80f14159))
* bump argus-config version ([#313](https://github.com/chanzuckerberg/argo-helm-charts/issues/313)) ([1267ad9](https://github.com/chanzuckerberg/argo-helm-charts/commit/1267ad9b2be2fcc9fa4b2167f632a4a46907ceda))

## [2.18.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.17.1...stack-v2.18.0) (2025-11-12)


### Features

* add a default grafana dashboard to the "stack" helm chart ([#309](https://github.com/chanzuckerberg/argo-helm-charts/issues/309)) ([1f5c6ca](https://github.com/chanzuckerberg/argo-helm-charts/commit/1f5c6cafa932fb1f7275d067b4093b851e0c549a))

## [2.17.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.17.0...stack-v2.17.1) (2025-11-03)


### Bug Fixes

* make the default cookie domain the stack's domain ([#307](https://github.com/chanzuckerberg/argo-helm-charts/issues/307)) ([2cd19f4](https://github.com/chanzuckerberg/argo-helm-charts/commit/2cd19f4f8aa014ea564f2e33a701a0fa1f0321c5))

## [2.17.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.16.0...stack-v2.17.0) (2025-10-21)


### Features

* rollout object integration ([#294](https://github.com/chanzuckerberg/argo-helm-charts/issues/294)) ([d6340b7](https://github.com/chanzuckerberg/argo-helm-charts/commit/d6340b70642e86712e51c1d92ebdabf07da14595))

## [2.16.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.15.0...stack-v2.16.0) (2025-09-29)


### Features

* Add s3 support to stack chart ([#283](https://github.com/chanzuckerberg/argo-helm-charts/issues/283)) ([46a08cd](https://github.com/chanzuckerberg/argo-helm-charts/commit/46a08cd73d894d04d5cdc069ee51ff13af8837d4))

## [2.15.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.14.0...stack-v2.15.0) (2025-09-23)


### Features

* enable cluster-wide secrets in stack helm chart ([#279](https://github.com/chanzuckerberg/argo-helm-charts/issues/279)) ([6efc717](https://github.com/chanzuckerberg/argo-helm-charts/commit/6efc7172dc3d3bb6cd674f9d5283874fb36ce1bd))

## [2.14.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.13.0...stack-v2.14.0) (2025-09-23)


### Features

* Allow other accessModes for PVCs ([#277](https://github.com/chanzuckerberg/argo-helm-charts/issues/277)) ([4ec501b](https://github.com/chanzuckerberg/argo-helm-charts/commit/4ec501ba903b6310e927bc683a33fde85110127f))

## [2.13.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.12.0...stack-v2.13.0) (2025-09-05)


### Features

* Add volume snapshot support for pvc ([#273](https://github.com/chanzuckerberg/argo-helm-charts/issues/273)) ([9b7c290](https://github.com/chanzuckerberg/argo-helm-charts/commit/9b7c290cbbf72d112a7fda69210987f1d235318b))

## [2.12.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.11.0...stack-v2.12.0) (2025-06-17)


### Features

* create PodDisruptionBudget even when autoscaling is off ([#237](https://github.com/chanzuckerberg/argo-helm-charts/issues/237)) ([91e6604](https://github.com/chanzuckerberg/argo-helm-charts/commit/91e660426639a42dab6ffec632e354c856ef199e))

## [2.11.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.10.3...stack-v2.11.0) (2025-06-04)


### Features

* Adding support for enable field in cronJobs ([#235](https://github.com/chanzuckerberg/argo-helm-charts/issues/235)) ([a9cd6d6](https://github.com/chanzuckerberg/argo-helm-charts/commit/a9cd6d6634313717c971d583236fe975a9856248))


### Misc

* Preventing cron job disruption from karpenter ([#236](https://github.com/chanzuckerberg/argo-helm-charts/issues/236)) ([c2c293e](https://github.com/chanzuckerberg/argo-helm-charts/commit/c2c293e418bb6e41446299615578590e41dab79f))

## [2.10.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.10.2...stack-v2.10.3) (2025-04-29)


### Misc

* Update argus-config to 1.4.2 ([#228](https://github.com/chanzuckerberg/argo-helm-charts/issues/228)) ([686db4a](https://github.com/chanzuckerberg/argo-helm-charts/commit/686db4a3c32b67c8447b25d6075e01742a37feeb))

## [2.10.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.10.1...stack-v2.10.2) (2025-03-26)


### Bug Fixes

* bumped argus config chart ([#212](https://github.com/chanzuckerberg/argo-helm-charts/issues/212)) ([0dbb576](https://github.com/chanzuckerberg/argo-helm-charts/commit/0dbb576c8cc9df0a0de9f91a17ab27028364b7dd))

## [2.10.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.10.0...stack-v2.10.1) (2025-03-25)


### Misc

* bump argus-config in stack ([#208](https://github.com/chanzuckerberg/argo-helm-charts/issues/208)) ([ec4b84e](https://github.com/chanzuckerberg/argo-helm-charts/commit/ec4b84ecf337830fba1386f29d7dcb58a5047d49))

## [2.10.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.9.0...stack-v2.10.0) (2025-03-25)


### Features

* Grafana chart (deploys Grafana using Grafana Operator) ([#201](https://github.com/chanzuckerberg/argo-helm-charts/issues/201)) ([7e7e4c4](https://github.com/chanzuckerberg/argo-helm-charts/commit/7e7e4c457ffe97a952fdfcd2ac0376a2b9c94cd3))

## [2.9.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.8.0...stack-v2.9.0) (2025-03-15)


### Features

* use new argus-config chart in stack chart ([#203](https://github.com/chanzuckerberg/argo-helm-charts/issues/203)) ([43d32b7](https://github.com/chanzuckerberg/argo-helm-charts/commit/43d32b7df16be508fefa0ec55f42595a3b43dba2))

## [2.8.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.7.0...stack-v2.8.0) (2025-03-15)


### Features

* use more flexible tool for generating helm values schema ([#200](https://github.com/chanzuckerberg/argo-helm-charts/issues/200)) ([2a16bda](https://github.com/chanzuckerberg/argo-helm-charts/commit/2a16bda9cef52c527b23dfa57518fd09b75d1b9f))

## [2.7.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.6.1...stack-v2.7.0) (2025-03-12)


### Features

* enable readiness and liveness probe in cronjob yaml ([#196](https://github.com/chanzuckerberg/argo-helm-charts/issues/196)) ([073972a](https://github.com/chanzuckerberg/argo-helm-charts/commit/073972aa780d135b25de7abfbb782b8baaef795b))

## [2.6.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.6.0...stack-v2.6.1) (2025-03-11)


### Bug Fixes

* enable sidecar in cronjob ([#194](https://github.com/chanzuckerberg/argo-helm-charts/issues/194)) ([63b6782](https://github.com/chanzuckerberg/argo-helm-charts/commit/63b6782fe9da226ac48101933cf1f9d10f2c06c1))

## [2.6.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.5.3...stack-v2.6.0) (2025-03-03)


### Features

* add support for k8s jobs to stack helm chart ([#190](https://github.com/chanzuckerberg/argo-helm-charts/issues/190)) ([2a396e0](https://github.com/chanzuckerberg/argo-helm-charts/commit/2a396e0078d5e481d149dc266318c2160a2f686a))

## [2.5.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.5.2...stack-v2.5.3) (2025-01-22)


### Bug Fixes

* fixed whitespace for adding annotations ([#187](https://github.com/chanzuckerberg/argo-helm-charts/issues/187)) ([848ac28](https://github.com/chanzuckerberg/argo-helm-charts/commit/848ac288b6a0d274a087a87e5f304db07d8614d3))

## [2.5.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.5.1...stack-v2.5.2) (2025-01-16)


### Bug Fixes

* sync chart.lock ([#184](https://github.com/chanzuckerberg/argo-helm-charts/issues/184)) ([2242ee4](https://github.com/chanzuckerberg/argo-helm-charts/commit/2242ee45649c5c937e9addbb06deafc1df50f2cf))

## [2.5.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.5.0...stack-v2.5.1) (2025-01-16)


### Bug Fixes

* bump argus dependency ([#181](https://github.com/chanzuckerberg/argo-helm-charts/issues/181)) ([f3de9ce](https://github.com/chanzuckerberg/argo-helm-charts/commit/f3de9ce5adc8800500da9d6977905adb7fb9a163))

## [2.5.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.4.1...stack-v2.5.0) (2025-01-15)


### Features

* enabled creating service account for cronjob ([#176](https://github.com/chanzuckerberg/argo-helm-charts/issues/176)) ([ed82e35](https://github.com/chanzuckerberg/argo-helm-charts/commit/ed82e35d8dc366920b2c391bdcc85d5a4d42f217))


### Misc

* fix unit test for release ([#180](https://github.com/chanzuckerberg/argo-helm-charts/issues/180)) ([57a5a7a](https://github.com/chanzuckerberg/argo-helm-charts/commit/57a5a7a53cf906cf4e87931f801d8d15eea2e77e))

## [2.4.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.4.0...stack-v2.4.1) (2025-01-15)


### Bug Fixes

* wrong indent layer for oidc topology constraint ([#177](https://github.com/chanzuckerberg/argo-helm-charts/issues/177)) ([ebddef2](https://github.com/chanzuckerberg/argo-helm-charts/commit/ebddef201ff1870e3827c59a316542ac413954d1))

## [2.4.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.3.0...stack-v2.4.0) (2024-12-05)


### Features

* create topology constraints for OIDC proxy ([#175](https://github.com/chanzuckerberg/argo-helm-charts/issues/175)) ([8f44d4d](https://github.com/chanzuckerberg/argo-helm-charts/commit/8f44d4df8ae84a7d6edeac8c2f8cfa80661f760e))
* have OAuth2 Proxy refresh the access token before it expires ([#173](https://github.com/chanzuckerberg/argo-helm-charts/issues/173)) ([81188df](https://github.com/chanzuckerberg/argo-helm-charts/commit/81188df2c1c946ba7640b3d3f4ca510c8798bad1))


### Misc

* add tests for HPA ([#171](https://github.com/chanzuckerberg/argo-helm-charts/issues/171)) ([cdbd064](https://github.com/chanzuckerberg/argo-helm-charts/commit/cdbd064a1372d4351b97658aa636f83c0d8b4482))

## [2.3.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.2.4...stack-v2.3.0) (2024-11-08)


### Features

* allow image tag to be specified separately for sidecars ([#169](https://github.com/chanzuckerberg/argo-helm-charts/issues/169)) ([18144a3](https://github.com/chanzuckerberg/argo-helm-charts/commit/18144a3f952286c27766e6fb17632c2c0d7cdf5d))


### Misc

* add test for disabled ingress upstream ([#168](https://github.com/chanzuckerberg/argo-helm-charts/issues/168)) ([e08816b](https://github.com/chanzuckerberg/argo-helm-charts/commit/e08816bc9679e38f203455860a0026ff571650dd))

## [2.2.4](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.2.3...stack-v2.2.4) (2024-11-08)


### Bug Fixes

* issue where oidc proxy is configured on disabled ingresses ([#166](https://github.com/chanzuckerberg/argo-helm-charts/issues/166)) ([cdea455](https://github.com/chanzuckerberg/argo-helm-charts/commit/cdea455b79990892f4c3710b5108fd4e17788df6))

## [2.2.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.2.2...stack-v2.2.3) (2024-10-30)


### Bug Fixes

* double slash when users add a trailing slash ([#162](https://github.com/chanzuckerberg/argo-helm-charts/issues/162)) ([36a2999](https://github.com/chanzuckerberg/argo-helm-charts/commit/36a29993e83579740b4f1c35f54c2432e4e5aad9))

## [2.2.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.2.1...stack-v2.2.2) (2024-10-25)


### Misc

* generate readme/schemas for changes charts ([#156](https://github.com/chanzuckerberg/argo-helm-charts/issues/156)) ([fb8c9ad](https://github.com/chanzuckerberg/argo-helm-charts/commit/fb8c9adfeaac1c24f6374a0d62bb7d070649c56d))

## [2.2.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.2.0...stack-v2.2.1) (2024-10-25)


### Bug Fixes

* trailing slash on upstreams ([#159](https://github.com/chanzuckerberg/argo-helm-charts/issues/159)) ([ed0ef29](https://github.com/chanzuckerberg/argo-helm-charts/commit/ed0ef29f6725c9d47191aadb5945539b56b184e5))

## [2.2.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.1.3...stack-v2.2.0) (2024-10-25)


### Features

* allow for overwritting the cookie-domain flag on the oidc proxy ([#157](https://github.com/chanzuckerberg/argo-helm-charts/issues/157)) ([23a7471](https://github.com/chanzuckerberg/argo-helm-charts/commit/23a747163e37d831c4551ad79c60b42d6de3e483))


### Bug Fixes

* broken oauth2_proxy flags; change the behavior of oauth2_proxy to be used as proxy ([#149](https://github.com/chanzuckerberg/argo-helm-charts/issues/149)) ([271aabe](https://github.com/chanzuckerberg/argo-helm-charts/commit/271aabe8032722a4bb16351c62561b2d5b42b553))

## [2.1.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.1.2...stack-v2.1.3) (2024-10-24)


### Bug Fixes

* bump argus-config dep ([#154](https://github.com/chanzuckerberg/argo-helm-charts/issues/154)) ([59cd79b](https://github.com/chanzuckerberg/argo-helm-charts/commit/59cd79b5a5af3ca27027a5f4c8a59357a4f33360))

## [2.1.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.1.1...stack-v2.1.2) (2024-10-10)


### Bug Fixes

* for custom hosts use the http solver ([#146](https://github.com/chanzuckerberg/argo-helm-charts/issues/146)) ([e987c7a](https://github.com/chanzuckerberg/argo-helm-charts/commit/e987c7a62d5f5d9fd8722278acb185d39ba3aead))
* skip auth for letsencrypt verification ([#148](https://github.com/chanzuckerberg/argo-helm-charts/issues/148)) ([e51902e](https://github.com/chanzuckerberg/argo-helm-charts/commit/e51902ed292839392e38e5dbbe1fabbcdc9412ae))

## [2.1.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.1.0...stack-v2.1.1) (2024-10-10)


### Bug Fixes

* issue with letsencrypt rate limits ([#144](https://github.com/chanzuckerberg/argo-helm-charts/issues/144)) ([f2aeb81](https://github.com/chanzuckerberg/argo-helm-charts/commit/f2aeb81b37318cc58d3e14f138d2cb06ee687e47))

## [2.1.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v2.0.0...stack-v2.1.0) (2024-10-10)


### Features

* share wildcard certificate for czi.team domains ([#142](https://github.com/chanzuckerberg/argo-helm-charts/issues/142)) ([d9915eb](https://github.com/chanzuckerberg/argo-helm-charts/commit/d9915eb2b41dbe1e52a6afe9cc944ad59776a8d3))

## [2.0.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.20.2...stack-v2.0.0) (2024-10-09)


### ⚠ BREAKING CHANGES

* route traffic to NLB instead of ALB ([#138](https://github.com/chanzuckerberg/argo-helm-charts/issues/138))

### Features

* route traffic to NLB instead of ALB ([#138](https://github.com/chanzuckerberg/argo-helm-charts/issues/138)) ([650c2d7](https://github.com/chanzuckerberg/argo-helm-charts/commit/650c2d72eb7131827486886ff0389c6ddc2d6d06))

## [1.20.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.20.1...stack-v1.20.2) (2024-10-09)


### Bug Fixes

* add additional hosts to the oidc proxy ingress ([#139](https://github.com/chanzuckerberg/argo-helm-charts/issues/139)) ([846d837](https://github.com/chanzuckerberg/argo-helm-charts/commit/846d837be438d96f14b12f8bacd6ccbb1ddadf0c))

## [1.20.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.20.0...stack-v1.20.1) (2024-10-04)


### Bug Fixes

* allow overwritting ingress annotations ([#136](https://github.com/chanzuckerberg/argo-helm-charts/issues/136)) ([29c8c30](https://github.com/chanzuckerberg/argo-helm-charts/commit/29c8c3093627ff90a81746c9d22596ef9baaaaa3))

## [1.20.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.19.0...stack-v1.20.0) (2024-10-04)


### Features

* add new annotations to oidc-proxy ([#134](https://github.com/chanzuckerberg/argo-helm-charts/issues/134)) ([0ff11ab](https://github.com/chanzuckerberg/argo-helm-charts/commit/0ff11ab50a588506bd280e9c6072375561e571cd))

## [1.19.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.18.0...stack-v1.19.0) (2024-10-03)


### Features

* allow volumes and volume mounts in oidc proxy ([#132](https://github.com/chanzuckerberg/argo-helm-charts/issues/132)) ([5c03a5a](https://github.com/chanzuckerberg/argo-helm-charts/commit/5c03a5ac5fe0f0b6353bd4356bb1ca98dff60044))

## [1.18.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.17.0...stack-v1.18.0) (2024-10-02)


### Features

* use certmanager rather than self-signed TLS certificate ([#129](https://github.com/chanzuckerberg/argo-helm-charts/issues/129)) ([9b9445d](https://github.com/chanzuckerberg/argo-helm-charts/commit/9b9445d576cb8ee452905ecc2284f01f27953866))


### Misc

* readd back in the tests I commented out ([#131](https://github.com/chanzuckerberg/argo-helm-charts/issues/131)) ([fb59e19](https://github.com/chanzuckerberg/argo-helm-charts/commit/fb59e191329fb0898cff995fbc8cb8283ff35de0))

## [1.17.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.16.4...stack-v1.17.0) (2024-09-27)


### Features

* add --skip-jwt-bearer-tokens by default ([#125](https://github.com/chanzuckerberg/argo-helm-charts/issues/125)) ([3b63e52](https://github.com/chanzuckerberg/argo-helm-charts/commit/3b63e52222285426b9c58ff79899083d9557c12f))


### Bug Fixes

* oidc proxy fullname override ([#126](https://github.com/chanzuckerberg/argo-helm-charts/issues/126)) ([4e18948](https://github.com/chanzuckerberg/argo-helm-charts/commit/4e1894846e8ca6539fdd2b761e11e745deb0ee17))

## [1.16.4](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.16.3...stack-v1.16.4) (2024-09-25)


### Bug Fixes

* fullname override to work ([#123](https://github.com/chanzuckerberg/argo-helm-charts/issues/123)) ([3fbc2bf](https://github.com/chanzuckerberg/argo-helm-charts/commit/3fbc2bf12b7d880cf14230a27e7a72d75f8ef933))

## [1.16.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.16.2...stack-v1.16.3) (2024-09-18)


### Bug Fixes

* move concurrencyPolicy to correct part of spec ([#121](https://github.com/chanzuckerberg/argo-helm-charts/issues/121)) ([cf712a7](https://github.com/chanzuckerberg/argo-helm-charts/commit/cf712a746ddeb11b80a34dbc1da48225fb452e15))

## [1.16.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.16.1...stack-v1.16.2) (2024-09-17)


### Bug Fixes

* forward auth headers ([#119](https://github.com/chanzuckerberg/argo-helm-charts/issues/119)) ([341a5ff](https://github.com/chanzuckerberg/argo-helm-charts/commit/341a5ff7b46cd8083161542a5a1930d013cdabf3))

## [1.16.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.16.0...stack-v1.16.1) (2024-09-17)


### Bug Fixes

* need a dollar sign for the variable name ([#117](https://github.com/chanzuckerberg/argo-helm-charts/issues/117)) ([abf5c26](https://github.com/chanzuckerberg/argo-helm-charts/commit/abf5c26b7681a44bb7f082bde30fad595caaaf36))

## [1.16.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.15.0...stack-v1.16.0) (2024-09-17)


### Features

* don't use nonchars in variable name ([#115](https://github.com/chanzuckerberg/argo-helm-charts/issues/115)) ([ac47ece](https://github.com/chanzuckerberg/argo-helm-charts/commit/ac47ece75fdb79c3d16cc447aa4fea8875944be3))

## [1.15.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.14.0...stack-v1.15.0) (2024-09-16)


### Features

* make the method a regex match ([#113](https://github.com/chanzuckerberg/argo-helm-charts/issues/113)) ([a03150f](https://github.com/chanzuckerberg/argo-helm-charts/commit/a03150fb9ce11a76e1e219957d091d47d31d0dc3))

## [1.14.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.13.0...stack-v1.14.0) (2024-09-13)


### Features

* skipAuth values ([3fe70ae](https://github.com/chanzuckerberg/argo-helm-charts/commit/3fe70ae4f08cf9af78509c1646b5a072198d4ad7))

## [1.13.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.12.0...stack-v1.13.0) (2024-09-13)


### Features

* copy values from X-Auth to X-Forward ([#110](https://github.com/chanzuckerberg/argo-helm-charts/issues/110)) ([d413771](https://github.com/chanzuckerberg/argo-helm-charts/commit/d413771b4c51585c6d2c601c175f9004f4fed722))

## [1.12.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.11.1...stack-v1.12.0) (2024-09-13)


### Features

* by default include other idp helper headers ([#108](https://github.com/chanzuckerberg/argo-helm-charts/issues/108)) ([bbd7ef3](https://github.com/chanzuckerberg/argo-helm-charts/commit/bbd7ef3b3c5cecdf5e2634b7a2c65f2e74d90b14))

## [1.11.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.11.0...stack-v1.11.1) (2024-09-13)


### Bug Fixes

* missing headers set by oauth2_proxy ([#106](https://github.com/chanzuckerberg/argo-helm-charts/issues/106)) ([36e1444](https://github.com/chanzuckerberg/argo-helm-charts/commit/36e14441caac3a0c3e57e7be5580e86ce1e7b874))

## [1.11.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.10.3...stack-v1.11.0) (2024-09-09)


### Features

* Support shareProcessNamespace (defaults to false) ([#103](https://github.com/chanzuckerberg/argo-helm-charts/issues/103)) ([66853b0](https://github.com/chanzuckerberg/argo-helm-charts/commit/66853b0b79f57c4c168dcd73128d4fe47c30a284))


### Misc

* Increment chart version to 1.10.4 ([#105](https://github.com/chanzuckerberg/argo-helm-charts/issues/105)) ([a51d5ff](https://github.com/chanzuckerberg/argo-helm-charts/commit/a51d5ff5020b3a37bf82a5c8a4c91b8039dc6f22))

## [1.10.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.10.2...stack-v1.10.3) (2024-09-05)


### Bug Fixes

* make extra args an array ([#102](https://github.com/chanzuckerberg/argo-helm-charts/issues/102)) ([8bb6668](https://github.com/chanzuckerberg/argo-helm-charts/commit/8bb66688cc5b643ee3abe53fb05dd2ca70fc543b))
* unique domain names for oidcProxy per stack ([2f42b13](https://github.com/chanzuckerberg/argo-helm-charts/commit/2f42b136d8c2effd442ba0a3b85afdfeb422ac25))

## [1.10.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.10.1...stack-v1.10.2) (2024-09-05)


### Bug Fixes

* bump argus-config to fix fight between helm and terraform ([#99](https://github.com/chanzuckerberg/argo-helm-charts/issues/99)) ([3254ffb](https://github.com/chanzuckerberg/argo-helm-charts/commit/3254ffbffb071b8f7f3b135af548b9faa5e056c0))

## [1.10.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.10.0...stack-v1.10.1) (2024-08-30)


### Bug Fixes

* update argus-config version in the stack chart ([#95](https://github.com/chanzuckerberg/argo-helm-charts/issues/95)) ([d4db7e5](https://github.com/chanzuckerberg/argo-helm-charts/commit/d4db7e51822d86d1d51f5964f07a6e247c2a8aeb))

## [1.10.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.9.4...stack-v1.10.0) (2024-08-30)


### Features

* create cluster secret references ([#92](https://github.com/chanzuckerberg/argo-helm-charts/issues/92)) ([205e427](https://github.com/chanzuckerberg/argo-helm-charts/commit/205e427911d35d6288b97d11abb1095f1dc04ce0))

## [1.9.4](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.9.3...stack-v1.9.4) (2024-08-27)


### Bug Fixes

* service URL needs to be in the long form ([#90](https://github.com/chanzuckerberg/argo-helm-charts/issues/90)) ([a6f022f](https://github.com/chanzuckerberg/argo-helm-charts/commit/a6f022f885593bef26b3e2d74173b6bf97614026))

## [1.9.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.9.2...stack-v1.9.3) (2024-08-27)


### Bug Fixes

* wrong domain name in the annotations for ingress ([#88](https://github.com/chanzuckerberg/argo-helm-charts/issues/88)) ([6112960](https://github.com/chanzuckerberg/argo-helm-charts/commit/61129600c119776476bee038ab4c1d41aae365eb))

## [1.9.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.9.1...stack-v1.9.2) (2024-08-27)


### Bug Fixes

* use a cluster-wide domain name for auth subdomain ([#86](https://github.com/chanzuckerberg/argo-helm-charts/issues/86)) ([4b5b704](https://github.com/chanzuckerberg/argo-helm-charts/commit/4b5b704060700585262b6bfd02d5826c7ab2ab40))

## [1.9.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.9.0...stack-v1.9.1) (2024-08-27)


### Bug Fixes

* image, authn headers, name ([#84](https://github.com/chanzuckerberg/argo-helm-charts/issues/84)) ([57eca81](https://github.com/chanzuckerberg/argo-helm-charts/commit/57eca812a1d378e1970a2ee1a1616efa72d6e19f))

## [1.9.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.8.0...stack-v1.9.0) (2024-08-27)


### Features

* add oidc proxy deployment to stack helm chart ([#82](https://github.com/chanzuckerberg/argo-helm-charts/issues/82)) ([73ef475](https://github.com/chanzuckerberg/argo-helm-charts/commit/73ef4753b2325837a6d30747c065ce765b76ac76))

## [1.8.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.7.0...stack-v1.8.0) (2024-08-20)


### Features

* bump version of argus-config ([#81](https://github.com/chanzuckerberg/argo-helm-charts/issues/81)) ([05b025f](https://github.com/chanzuckerberg/argo-helm-charts/commit/05b025f94cc0bddf50321cf0c348476261960cd4))

## [1.7.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.6.1...stack-v1.7.0) (2024-08-14)


### Features

* add support for probes that exec a command ([#76](https://github.com/chanzuckerberg/argo-helm-charts/issues/76)) ([9ac7d63](https://github.com/chanzuckerberg/argo-helm-charts/commit/9ac7d636b609089ae7fac8a82522103e6d9dcf49))

## [1.6.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.6.0...stack-v1.6.1) (2024-08-02)


### Bug Fixes

* release patch ([#71](https://github.com/chanzuckerberg/argo-helm-charts/issues/71)) ([fe7cc32](https://github.com/chanzuckerberg/argo-helm-charts/commit/fe7cc321d37a354d49377328d1f93fff94381222))

## [1.6.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.5.0...stack-v1.6.0) (2024-08-02)


### Features

* (CCIE-3082) add unit testing to GHA ([#64](https://github.com/chanzuckerberg/argo-helm-charts/issues/64)) ([8d332f7](https://github.com/chanzuckerberg/argo-helm-charts/commit/8d332f7e5eeadb9316d1e5842a99525baa9ee0b5))
* add pvc creation support ([#67](https://github.com/chanzuckerberg/argo-helm-charts/issues/67)) ([2269fbd](https://github.com/chanzuckerberg/argo-helm-charts/commit/2269fbd76ffc71d254effa0435ab83865a1f8f7f))

## [1.5.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.8...stack-v1.5.0) (2024-08-01)


### Features

* add support for tcp probes ([#66](https://github.com/chanzuckerberg/argo-helm-charts/issues/66)) ([7bda0ed](https://github.com/chanzuckerberg/argo-helm-charts/commit/7bda0ed0e1cdcc92f94e9d33441693529287183b))

## [1.4.8](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.7...stack-v1.4.8) (2024-07-19)


### Bug Fixes

* can't nest package dir ([f176358](https://github.com/chanzuckerberg/argo-helm-charts/commit/f1763584ef1ebcebf11ee020284b36fa3ae3d04e))

## [1.4.7](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.6...stack-v1.4.7) (2024-07-19)


### Misc

* fix publish script ([0446bd9](https://github.com/chanzuckerberg/argo-helm-charts/commit/0446bd9e9a2deb3a993f9c7d17b045eaffc55ebd))

## [1.4.6](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.5...stack-v1.4.6) (2024-07-19)


### Misc

* update publish locations ([21b0a37](https://github.com/chanzuckerberg/argo-helm-charts/commit/21b0a37ecacdf11ac193a17605322f513e94aee5))

## [1.4.5](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.4...stack-v1.4.5) (2024-07-19)


### Bug Fixes

* don't gitignore packaged helm chart ([71df9a1](https://github.com/chanzuckerberg/argo-helm-charts/commit/71df9a14c0de563edf8651caa511746819e21ad5))

## [1.4.4](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.3...stack-v1.4.4) (2024-07-19)


### Misc

* specify chart ([#57](https://github.com/chanzuckerberg/argo-helm-charts/issues/57)) ([69ad843](https://github.com/chanzuckerberg/argo-helm-charts/commit/69ad8432c70aa09aad3793547a475136742605d0))

## [1.4.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.2...stack-v1.4.3) (2024-07-19)


### Misc

* try without chart lock ([8083b0d](https://github.com/chanzuckerberg/argo-helm-charts/commit/8083b0d4bc0252b866b65e9083e1bfef22a04fa6))

## [1.4.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.1...stack-v1.4.2) (2024-07-19)


### Misc

* update publisher ([3e6b601](https://github.com/chanzuckerberg/argo-helm-charts/commit/3e6b6019b3b3c08fd8c8404997f9020b127e13b3))

## [1.4.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.4.0...stack-v1.4.1) (2024-07-19)


### Misc

* fix release - add helm dependency update ([#52](https://github.com/chanzuckerberg/argo-helm-charts/issues/52)) ([734b7a8](https://github.com/chanzuckerberg/argo-helm-charts/commit/734b7a80e096eb061f175b6cebefb706cdf03641))
* include chart lock ([#54](https://github.com/chanzuckerberg/argo-helm-charts/issues/54)) ([6229a66](https://github.com/chanzuckerberg/argo-helm-charts/commit/6229a669675d2508d954cfb0638d99a9f09db149))

## [1.4.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.3.0...stack-v1.4.0) (2024-07-19)


### Features

* make stack chart use argus-config as a subchart ([#50](https://github.com/chanzuckerberg/argo-helm-charts/issues/50)) ([67ee7df](https://github.com/chanzuckerberg/argo-helm-charts/commit/67ee7df9e1881416c3861721ba00b793366ffd03))

## [1.3.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.2.0...stack-v1.3.0) (2024-06-27)


### Features

* add the global settings as default values to helm chart ([#41](https://github.com/chanzuckerberg/argo-helm-charts/issues/41)) ([6569b39](https://github.com/chanzuckerberg/argo-helm-charts/commit/6569b394b738e5f595e8e94a5f2cbf6a3780f42f))

## [1.2.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.1.4...stack-v1.2.0) (2024-06-27)


### Features

* allow specifying additional ingress rules ([#33](https://github.com/chanzuckerberg/argo-helm-charts/issues/33)) ([763a23b](https://github.com/chanzuckerberg/argo-helm-charts/commit/763a23b7316a11701a3d9285504d4e491a0d98af))

## [1.1.4](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.1.3...stack-v1.1.4) (2024-06-26)


### Bug Fixes

* wrong github repo ([20ea587](https://github.com/chanzuckerberg/argo-helm-charts/commit/20ea5878894df69c914bc9434bbd69df343713aa))

## [1.1.3](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.1.2...stack-v1.1.3) (2024-06-26)


### Bug Fixes

* artifacts URL ([d26c5ea](https://github.com/chanzuckerberg/argo-helm-charts/commit/d26c5ead159196757726f550868bd02781f83dfe))

## [1.1.2](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.1.1...stack-v1.1.2) (2024-06-26)


### Bug Fixes

* forgot about the package dir env var ([525779a](https://github.com/chanzuckerberg/argo-helm-charts/commit/525779a8ece9131be75002f4b7cf7767f89e9ec8))

## [1.1.1](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.1.0...stack-v1.1.1) (2024-06-26)


### Bug Fixes

* wrong artificat URL ([7c4b721](https://github.com/chanzuckerberg/argo-helm-charts/commit/7c4b721121285a030a2f891027634c38a1b595b7))

## [1.1.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/stack-v1.0.0...stack-v1.1.0) (2024-06-26)


### Features

* bump version ([#34](https://github.com/chanzuckerberg/argo-helm-charts/issues/34)) ([cc0aaa9](https://github.com/chanzuckerberg/argo-helm-charts/commit/cc0aaa9405533d6c4ef08dad2abd1490232e68f4))

## 1.0.0 (2024-06-26)


### Features

* Ability to provide environment-level and stack-level settings to all containers ([92d2106](https://github.com/chanzuckerberg/argo-helm-charts/commit/92d21066cbabb2bb1df76dda29cdd1e7d722c752))
* add support for deploymentStage, progressDeadlineSeconds, and hierarchical env vars ([#29](https://github.com/chanzuckerberg/argo-helm-charts/issues/29)) ([4c262b4](https://github.com/chanzuckerberg/argo-helm-charts/commit/4c262b451333a2271ef8610f4ea5fd889d2848f2))
* Add support for init containers ([abbd4d9](https://github.com/chanzuckerberg/argo-helm-charts/commit/abbd4d9c7a28671c210d62536438a792c0d8a647))
* Add the ability to override args and command ([24bae87](https://github.com/chanzuckerberg/argo-helm-charts/commit/24bae876f680193ed686cb9bf4aea4a190877e2f))
* allow non-sensitive env vars to be specified via Helm ([#20](https://github.com/chanzuckerberg/argo-helm-charts/issues/20)) ([151503c](https://github.com/chanzuckerberg/argo-helm-charts/commit/151503ce994cb3ae8b7b75dee3d9234396d94e18))
* allow specifying arbitrary envFrom in values.yaml ([#23](https://github.com/chanzuckerberg/argo-helm-charts/issues/23)) ([0598c79](https://github.com/chanzuckerberg/argo-helm-charts/commit/0598c792d8b064aade87b1dc688026bbcc432d88))
* allow specifying init container tag in Stack helm chart ([#25](https://github.com/chanzuckerberg/argo-helm-charts/issues/25)) ([265194e](https://github.com/chanzuckerberg/argo-helm-charts/commit/265194e0a04b3593a41593fbb2bc84163ee8cdf3))
* create context ConfigMap in Stack helm chart ([#26](https://github.com/chanzuckerberg/argo-helm-charts/issues/26)) ([53f66ed](https://github.com/chanzuckerberg/argo-helm-charts/commit/53f66ed8a52d50b52a4fe2e349132d3fcdc34937))
* Default setting for nodeSelector (kubernetes.io/arch: arm64) ([d875f8e](https://github.com/chanzuckerberg/argo-helm-charts/commit/d875f8e5fbffeff0fb0c2b5a1626c56b998c38ce))
* DNS Policy support ([1507df8](https://github.com/chanzuckerberg/argo-helm-charts/commit/1507df8b4606ead12b38c4f93b654d39e96c1dae))
* Environment and stack level context configmap references ([4ffeb2b](https://github.com/chanzuckerberg/argo-helm-charts/commit/4ffeb2b3d9397f3bb5eb4e50393205c3597314c6))
* Parametrize all health probes ([c25e509](https://github.com/chanzuckerberg/argo-helm-charts/commit/c25e5097034385ab8402f12d5222db56de536a49))
* RestartPolicy support ([840e4ad](https://github.com/chanzuckerberg/argo-helm-charts/commit/840e4ad6347af9c6fd5105fa446a613a4bb2e842))
* Reuse configuration block ([ef0365f](https://github.com/chanzuckerberg/argo-helm-charts/commit/ef0365f611eaff8f51395dd34fa52512074a7c9b))
* Stack helm chart ([c98dfb5](https://github.com/chanzuckerberg/argo-helm-charts/commit/c98dfb5b6c9c943710f0f9641e97392a9643f562))
* Stack helm chart: Add support for pod disruption budgets ([71e033b](https://github.com/chanzuckerberg/argo-helm-charts/commit/71e033b3482c7ccf0d519b81b476d0d0e2d38ef2))
* Stack helm chart: Node affinity/pod antiaffinity support ([1e47ec3](https://github.com/chanzuckerberg/argo-helm-charts/commit/1e47ec315c67cd3121528b4424c571e51cccefe3))
* support cronjob specification through values.yaml ([#24](https://github.com/chanzuckerberg/argo-helm-charts/issues/24)) ([b2db7e7](https://github.com/chanzuckerberg/argo-helm-charts/commit/b2db7e74a5f955e00941320dd5e33263c3479e2b))
* Support multiple containers per pod (sidecars) ([ec56f49](https://github.com/chanzuckerberg/argo-helm-charts/commit/ec56f49f68fd260cba1f390e3c53e4a556b3d26d))
* Update helm chart to include ExternalSecret CRDs for env-level and stack level ([#19](https://github.com/chanzuckerberg/argo-helm-charts/issues/19)) ([6a6ad81](https://github.com/chanzuckerberg/argo-helm-charts/commit/6a6ad813610c835973a8fac82fc2786651c15908))


### Bug Fixes

* Fix environment indentation for main container ([6717dae](https://github.com/chanzuckerberg/argo-helm-charts/commit/6717dae96fd39cc51c6b3b18c6b03d716e486c6a))
* Fix startup probe ([797eeeb](https://github.com/chanzuckerberg/argo-helm-charts/commit/797eeebf96a4156bac61868125bef2ebfae02845))
* Give context settings higher priority over user managed configuration settings ([f3dda74](https://github.com/chanzuckerberg/argo-helm-charts/commit/f3dda7493f349135af28285ba1746892adf154e7))
* make nonsensitive env var injection work ([#22](https://github.com/chanzuckerberg/argo-helm-charts/issues/22)) ([9ffd57b](https://github.com/chanzuckerberg/argo-helm-charts/commit/9ffd57b5105d5aa3fc8750c8a5100eb31c0dd948))
* Normalized the resource limit (memory) ([4baf35e](https://github.com/chanzuckerberg/argo-helm-charts/commit/4baf35e283e5f9cf1a121973f0e915f1bc2cc306))
* prevent creating secret if name is empty ([#21](https://github.com/chanzuckerberg/argo-helm-charts/issues/21)) ([197edd7](https://github.com/chanzuckerberg/argo-helm-charts/commit/197edd7f0ef4d8c451ae422b22f0ed369300e244))
* Quoted default resource values ([b3c89c8](https://github.com/chanzuckerberg/argo-helm-charts/commit/b3c89c8499004303c1241eb799634523ed284596))
* Remove pod Anti-affinity ([71128de](https://github.com/chanzuckerberg/argo-helm-charts/commit/71128de607c312a55f566845290d23e1d4037266))
* Remove stack NOTES.txt ([5e0fb26](https://github.com/chanzuckerberg/argo-helm-charts/commit/5e0fb2699137ee951ecb4ac3285a01387b3d8f9d))
* use correct stack short name ([#28](https://github.com/chanzuckerberg/argo-helm-charts/issues/28)) ([a7dd83d](https://github.com/chanzuckerberg/argo-helm-charts/commit/a7dd83da18788da5320ad531af1126b4562c40ad))


### Misc

* add stack to ingress host ([#27](https://github.com/chanzuckerberg/argo-helm-charts/issues/27)) ([36f3e51](https://github.com/chanzuckerberg/argo-helm-charts/commit/36f3e51423260a4f7b2d3115911ac7b1afbee749))
