# Changelog

## [0.6.0](https://github.com/chanzuckerberg/argo-helm-charts/compare/envoy-gateway-resources-v0.5.0...envoy-gateway-resources-v0.6.0) (2026-12-21)


### Features

* Add envoy-gateway-resources Helm chart ([#388](https://github.com/chanzuckerberg/argo-helm-charts/issues/388)) ([de3dcba](https://github.com/chanzuckerberg/argo-helm-charts/commit/de3dcba4990f6750b434809865c965d1a9b174e4))
* add gated ClientTrafficPolicy for proxy protocol to envoy-gateway-resources ([#476](https://github.com/chanzuckerberg/argo-helm-charts/issues/476)) ([8db543a](https://github.com/chanzuckerberg/argo-helm-charts/commit/8db543af9b902eed49cb28ad0ec8db69a9b7f019))
* Add MaxMind GeoIP blocking and gateway auto-enable logic ([#417](https://github.com/chanzuckerberg/argo-helm-charts/issues/417)) ([f34e01e](https://github.com/chanzuckerberg/argo-helm-charts/commit/f34e01ef7c42e272589ca39eaf47ba038fb0d604))
* Add service account support for Envoy Gateway proxy ([#423](https://github.com/chanzuckerberg/argo-helm-charts/issues/423)) ([460fff5](https://github.com/chanzuckerberg/argo-helm-charts/commit/460fff569e8c1ca95bc1db232ed072cf7c74ad38))
* Envoy proxy resource requests/limits + HPA (min 3, max 20) ([#493](https://github.com/chanzuckerberg/argo-helm-charts/issues/493)) ([0b3a9fd](https://github.com/chanzuckerberg/argo-helm-charts/commit/0b3a9fd1ee07d1ff5a3d6cbf955b02e67f269bcb))
* **envoy-gateway-resources:** gateway-level HSTS to cover OIDC redirects ([#558](https://github.com/chanzuckerberg/argo-helm-charts/issues/558)) ([8ece337](https://github.com/chanzuckerberg/argo-helm-charts/commit/8ece3373f07f2189e9470993286ba85d160c1c42))
* **envoy-gateway-resources:** let a cluster add dns01 zones to the gateway issuer ([#635](https://github.com/chanzuckerberg/argo-helm-charts/issues/635)) ([8292557](https://github.com/chanzuckerberg/argo-helm-charts/commit/8292557e0445a6ff818cac6ad99dfa39fc685f0d))
* **envoy-gateway-resources:** require a non-empty baseDomain and move the gateway cert to ECDSA P-384 ([#611](https://github.com/chanzuckerberg/argo-helm-charts/issues/611)) ([23fb721](https://github.com/chanzuckerberg/argo-helm-charts/commit/23fb72105ca12ea8f06f16fcd38372d785af5cd6))
* first-class gateway values for nginx-annotation parity ([#490](https://github.com/chanzuckerberg/argo-helm-charts/issues/490)) ([673c648](https://github.com/chanzuckerberg/argo-helm-charts/commit/673c6482a0c47fea22e71ffd0f147c7f04cd2160))
* geo-block the HTTPS :443 listener (envoy-gateway-resources) ([#491](https://github.com/chanzuckerberg/argo-helm-charts/issues/491)) ([68f2603](https://github.com/chanzuckerberg/argo-helm-charts/commit/68f2603b6a93f1732073f91f8ff502695b6529c0))
* opt-in 2xx access-log filter (envoy-gateway-resources) ([#495](https://github.com/chanzuckerberg/argo-helm-charts/issues/495)) ([4380247](https://github.com/chanzuckerberg/argo-helm-charts/commit/43802475a04ea275abfbf942db3bf145dd919057))
* prometheus scrape annotations on envoy proxy pods (CCIE-6640) ([#482](https://github.com/chanzuckerberg/argo-helm-charts/issues/482)) ([abde897](https://github.com/chanzuckerberg/argo-helm-charts/commit/abde89790895646fcf91f4e61cae8359957bd16e))
* prometheus scrape annotations on the envoy proxy Service — prod alloy discovers via Service, not pods (CCIE-6640) ([#486](https://github.com/chanzuckerberg/argo-helm-charts/issues/486)) ([e2ecc81](https://github.com/chanzuckerberg/argo-helm-charts/commit/e2ecc81bd57b6b035714199eae17d26ff3d23751))
* rotationPolicy Always on the envoy gateway Certificate — unwedges adopted Secrets with mismatched keys ([#487](https://github.com/chanzuckerberg/argo-helm-charts/issues/487)) ([ccc5cec](https://github.com/chanzuckerberg/argo-helm-charts/commit/ccc5cec35f982e52de4463611aca6ff4981a3788))
* Self-serve vanity-domain TLS via Gateway API ListenerSet (CCIE-6643) ([#488](https://github.com/chanzuckerberg/argo-helm-charts/issues/488)) ([3e6257c](https://github.com/chanzuckerberg/argo-helm-charts/commit/3e6257c8aa9b3cfc6a2bcbbbc213597c39ea30c4))
* Switch Envoy to ClusterIP (to drop Classic Load Balancer) ([#462](https://github.com/chanzuckerberg/argo-helm-charts/issues/462)) ([46b089a](https://github.com/chanzuckerberg/argo-helm-charts/commit/46b089aa45d89e5c35df3ce0f08bafcae1ea2c08))


### Bug Fixes

* derive envoy-gateway-resources domains from baseDomain alone ([#479](https://github.com/chanzuckerberg/argo-helm-charts/issues/479)) ([2c3743d](https://github.com/chanzuckerberg/argo-helm-charts/commit/2c3743d7d073469a6fe3de0021720d4814bdc9e9))
* **envoy-gateway:** preserve escaped URL slashes ([#619](https://github.com/chanzuckerberg/argo-helm-charts/issues/619)) ([2daf4e2](https://github.com/chanzuckerberg/argo-helm-charts/commit/2daf4e25a8a82ac702fe501aee94f3f7a0d3ff00))
* point external-dns at the envoy NLB for HTTPRoute hostnames ([#480](https://github.com/chanzuckerberg/argo-helm-charts/issues/480)) ([2a0b2c6](https://github.com/chanzuckerberg/argo-helm-charts/commit/2a0b2c6843d4dc054d09764daaa3b25bb9121912))
* release please version release broken ([#443](https://github.com/chanzuckerberg/argo-helm-charts/issues/443)) ([1ae5eb1](https://github.com/chanzuckerberg/argo-helm-charts/commit/1ae5eb12be74719b571b443f0bff2c97ad3a58df))
* Remove cert-manager annotation from Gateway to prevent certificate conflict ([#422](https://github.com/chanzuckerberg/argo-helm-charts/issues/422)) ([31e71cf](https://github.com/chanzuckerberg/argo-helm-charts/commit/31e71cf658cbf920f87643917dabede59ad9bf3c))
* set route53 solver region on the letsencrypt-prod-eg ClusterIssuer ([#478](https://github.com/chanzuckerberg/argo-helm-charts/issues/478)) ([6ef79bb](https://github.com/chanzuckerberg/argo-helm-charts/commit/6ef79bb8ca17aa7abc7fee696a6758ca8454bc6a))


### Misc

* Add comprehensive test suite for GeoIP blocking feature ([#419](https://github.com/chanzuckerberg/argo-helm-charts/issues/419)) ([a4737a5](https://github.com/chanzuckerberg/argo-helm-charts/commit/a4737a51ac8a1272676552c6178c46421745a6d9))
