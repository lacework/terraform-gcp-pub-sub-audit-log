# v0.7.0

## Features
* feat(CAD-2753): add an input for the Pub/Sub subscription's expiration TTL (#37) (Pengyuan Zhao)([87ef903](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/87ef903e8fd6228e77ee5df31aba2af6f4639bf6))
## Other Changes
* ci: version bump to v0.6.3-dev (Lacework)([de80eed](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/de80eed4bc522810380743fbf46c2b007ec2ef52))
---
# v0.6.2

## Bug Fixes
* fix(CAD-2263): name the integration after the feature, not the transport (#35) (Pengyuan Zhao)([df256d0](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/df256d0b57af405ec22cd6b36b74c7695d2b8590))
## Other Changes
* ci: version bump to v0.6.2-dev (Lacework)([984b2c3](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/984b2c3aa8a870b2a40248e5b03ee63c04884487))
---
# v0.6.1

## Other Changes
* chore(GROW-2952): update codeowners (#32) (Matt Cadorette)([d5157c1](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/d5157c1da00525877cdc3ebc2fc2bd9dfc2855b1))
* ci: version bump to v0.6.1-dev (Lacework)([5358744](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/5358744084d9091557d2968793bfb5535648056b))
---
# v0.6.0

## Features
* feat(GROW-2928): Add an output to capture Lacework integration GUID (#30) (Lei Jin)([8288a09](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/8288a09bb5c04c7bc3b3201004242118637db159))
## Other Changes
* ci: migrate from codefresh to github actions (#29) (Timothy MacDonald)([9447a4b](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/9447a4b7a141f3e1fe745c1135efc7f36fe0feb3))
* ci: version bump to v0.5.3-dev (Lacework)([a5ea3de](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/a5ea3deb8ef3233d2730619a2f085ebb9b9f3b69))
---
# v0.5.2

## Other Changes
* ci: temporarily disable github workflow triggers and restore codefresh (#27) (Timothy MacDonald)([50a6750](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/50a675043515f36b2b235339f9ab3c0a1c68adca))
* ci: version bump to v0.5.2-dev (Lacework)([78515be](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/78515be0d148c018db0de2754b6b4e3853ff0e9b))
---
# v0.5.1


---
# v0.5.0

## Features
* feat(GROW-2540): support integration folder customization for inclusion/exclusion (#22) (Matt Cadorette)([a39a097](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/a39a097bee10a64ff620093277c051b376b8ab1d))
## Other Changes
* ci: version bump to v0.4.3-dev (Lacework)([933ce4c](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/933ce4c4dab10e356851d5acb828124cbac89e84))
---
# v0.4.2

## Other Changes
* chore: set local var module name (#20) (Darren)([889a711](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/889a7116a41ce1be088dc76036f8e8c262431a32))
* ci: version bump to v0.4.2-dev (Lacework)([b817c74](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/b817c740a23c6f9ab0300a6cee50fe5223ca05e1))
---
# v0.4.1

## Documentation Updates
* docs(readme): add terraform docs automation (#17) (Timothy MacDonald)([55a41ad](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/55a41ad43c1fbe14fe471ec00a52b409a9a906c5))
## Other Changes
* chore: add lacework_metric_module datasource (#18) (Darren)([cbaf443](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/cbaf443f3161f4757a36940a1ee5ffffc53b0ac4))
* ci: version bump to v0.4.1-dev (Lacework)([64f1987](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/64f19874ceec5c678b184d7941f606ac4f7be31c))
---
# v0.4.0

## Features
* feat(RAIN-68431): add support to skip lacework integration creation (#15) (Manan Bhatia)([79d7b1a](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/79d7b1afd057c2edd7d91adf3545afdef8bcd00f))
## Other Changes
* ci: version bump to v0.3.1-dev (Lacework)([fc80d31](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/fc80d31c7cad75971cbb2a6844bbf2734a23533f))
---
# v0.3.0

## Features
* feat(RAIN-66845): add existing topic and sub logic to gcp pub/sub terraform module (#12) (Manan Bhatia)([d38dffc](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/d38dffc4bc525c4405d89764ee499149f830e78e))
## Bug Fixes
* fix: use browser role for service account in org level integration (#10) (freeman-lw)([9c9879b](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/9c9879b6d63bc5b7f4768f3c5a70bf5997a8aea4))
## Other Changes
* ci: version bump to v0.2.3-dev (Lacework)([148c713](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/148c7139e03a9beb1efcb2dabbf6bdef8a648c0a))
---
# v0.2.2

## Bug Fixes
* fix: enable use of existing sink name (#6) (djmctavish)([f8850d8](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/f8850d835f2de25dee3a3b0024c6161f5634c63d))
## Other Changes
* chore: add IAM role for organization viewer (#8) (freeman-lw)([fb90e37](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/fb90e37db1b0b49b0ae7aadeeed09e59243be089))
* ci: version bump to v0.2.2-dev (Lacework)([4e564f6](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/4e564f64cb2e82915da9d0e2ffab452e0bdc93ab))
---
# v0.2.1

## Bug Fixes
* fix: pin Lacework provider version to ~> 1.5 (#4) (Salim Afiune)([7177884](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/7177884d1b4456192d705f7c00c3c1048c5a5b15))
## Other Changes
* ci: version bump to v0.2.1-dev (Lacework)([ec85fec](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/ec85fece9c4be84ec24ce4c879c4716cacbdf345))
---
# v0.2.0

## Features
* feat(GcpAlPubSub): Initial Add of GcpAlPubSub Terraform module (#2) (djmctavish)([144d88c](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/144d88c8ff700107780bb8dc9dfcc729325d5f94))
## Other Changes
* chore: apply Terraform Module scaffolding (#1) (djmctavish)([d6e77e0](https://github.com/lacework/terraform-gcp-pub-sub-audit-log/commit/d6e77e0135b328b0868f3b690bf26169d30b661e))
---
