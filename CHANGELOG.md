# Change Log

## 0.5.32 (2027-01-02)

### Other changes

#### Commits since v0.5.31

- chore(deps): update dependency @balena/lint to v11.2.8 (#313)

## 0.5.31 (2027-01-01)

### Other changes

#### Commits since v0.5.30

- chore(deps): update dependency knope-dev/knope to v0.24.1 (#310)
- chore(deps): update dependency balena-sdk to v23.4.2 (#312)
- chore(deps): update npm (non-major) (#311)
- chore(deps): update dependency @balena/lint to v11.2.5 (#309)
- chore(deps): lock file maintenance (#307)

## 0.5.30 (2026-12-25)

### Other changes

#### Commits since v0.5.29

- chore(deps): update dependency balena-sdk to v23.4.1 (#305)
- chore(ci): update softprops/action-gh-release action to v3.1.1 (#304)

## 0.5.29 (2026-12-24)

### Other changes

#### Commits since v0.5.28

- chore(deps): update dependency rimraf to v6.1.6 (#303)
- chore(ci): update balena-io/deploy-to-balena-action action to v2.3.6 (#300)
- chore(ci): update trufflesecurity/trufflehog action to v3.101.0 (#301)

## 0.5.28 (2026-12-20)

### Other changes

#### Commits since v0.5.27

- chore(deps): update busybox-aarch64 apk package to v1.38.0-r13 (#299)
- chore(deps): update busybox-armv7 apk package to v1.38.0-r13 (#298)
- chore(ci): update softprops/action-gh-release action to v3.1.0 (#297)
- chore(deps): update dependency @balena/lint to v11.2.4 (#296)
- chore(deps): update dependency @balena/lint to v11.2.3 (#294)

## 0.5.27 (2026-12-18)

### Other changes

#### Commits since v0.5.26

- fix(docker): give busybox a floor per arch (#293)
- chore(deps): update dependency @balena/lint to v11.1.8 (#292)
- chore(ci): update balena-io/deploy-to-balena-action action to v2.3.5 (#290)
- chore(ci): update trufflesecurity/trufflehog action to v3.100.2 (#291)
- chore(deps): update dependency @balena/lint to v11.1.7 (#288)
- chore(deps): update alpine docker tag to v3.25.1 (#286)
- chore(deps): update dependency rimraf to v6.1.5 (#287)
- chore(deps): update dependency curl to v8.24.0-r0 (#285)
- chore(deps): update dependency @balena/lint to v11.1.6 (#283)
- chore(ci): update github/codeql-action action to v4.39.7 (#282)

## 0.5.26 (2026-12-14)

### Other changes

#### Commits since v0.5.25

- chore(deps): lock file maintenance (#281)
- chore(deps): update dependency balena-sdk to v23.4.0 (#280)
- chore(deps): update dependency @types/node to v26.6.12 (#279)
- chore(ci): update softprops/action-gh-release action to v3.0.6 (#277)

## 0.5.25 (2026-12-13)

### Fixes

- Fix the block build: Alpine 3.25 replaced nodejs 26.13.1-r1 with 26.15.0-r1, so the old pin no longer installed ([#272](https://github.com/schubydoo/autohupr/pull/272))
- v0.5.24 was not published to balenaHub or GHCR, because its image build failed. This release contains all of the changes in v0.5.24 ([#276](https://github.com/schubydoo/autohupr/pull/276))

### Other changes

#### Commits since v0.5.24

- chore(deps): update dependency busybox to v1.38.0-r9 (#275)
- fix(docker): pin nodejs and npm to the major and install curl and c-ares as a floor (#274)

## 0.5.24 (2026-12-09)

### Other changes

#### Commits since v0.5.23

- chore(ci): update github/codeql-action action to v4.39.6 (#271)
- chore(deps): update dependency @balena/lint to v11.1.5 (#269)

## 0.5.23 (2026-12-07)

### Other changes

#### Commits since v0.5.22

- chore(deps): lock file maintenance (#268)
- chore(deps): update alpine to v3.25.0 with nodejs 26 and npm 12 (#267)
- chore(deps): update dependency balena-sdk to v23.3.2 (#265)

## 0.5.22 (2026-12-02)

### Security

- Fix security issues: upgrade busybox, busybox-binsh and ssl_client to 1.37.0-r32 for CVE-2026-140044, and record the unreachable minimatch escape() bug (CVE-2026-140006) in osv-scanner.toml ([#263](https://github.com/schubydoo/autohupr/pull/263))

### Other changes

#### Commits since v0.5.21

- chore(ci): update actions/setup-node action to v7.2.0 (#262)
- chore(deps): update alpine packages to v3.5.10-r0 (#260)

## 0.5.21 (2026-12-01)

### Other changes

#### Commits since v0.5.20

- chore(deps): update dependency @balena/lint to v11.1.4 (#259)
- chore(deps): update dependency @balena/lint to v11.1.3 (#258)
- chore(deps): update alpine packages to v3.5.9-r2 (#257)
- chore(deps): update dependency @balena/lint to v11.1.2 (#256)
- chore(deps): lock file maintenance (#255)
- chore(deps): lock file maintenance (#254)
- chore(ci): update softprops/action-gh-release action to v3.0.5 (#252)
- chore(deps): lock file maintenance (#253)
- chore(deps): update dependency balena-sdk to v23.2.32 (#251)
- chore(deps): update dependency balena-sdk to v23.2.31 (#250)
- chore(deps): update dependency @types/node to v26.6.11 (#248)

## 0.5.20 (2026-11-28)

### Other changes

#### Commits since v0.5.19

- chore(deps): update dependency @types/node to v26.6.10 (#247)
- chore(deps): update dependency balena-sdk to v23.2.30 (#238)
- chore(deps): update dependency @types/node to v26.6.9 (#245)

## 0.5.19 (2026-11-25)

### Other changes

#### Commits since v0.5.18

- ci(release): cut releases from a knope release PR (#243)
- chore(ci): update github-actions (#242)
- chore(ci): update github-actions (#240)
- chore(deps): update dependency @balena/lint to v11.1.1 (#241)
- chore(deps): lock file maintenance (#239)
- chore(deps): update dependency balena-sdk to v23.2.25 (#237)
- chore(ci): update github/codeql-action action to v4.39.4 (#236)
- chore(ci): update trufflesecurity/trufflehog action to v3.100.0 (#235)
- chore(deps): update alpine packages to v3.5.9-r1 (#233)
- chore(ci): update ossf/scorecard-action action to v2.6.0 (#234)
- chore(deps): lock file maintenance (#232)
- chore(deps): update dependency balena-sdk to v23.2.24 (#231)
- chore(deps): update dependency balena-sdk to v23.2.21 (#230)
- chore(ci): update trufflesecurity/trufflehog action to v3.99.9 (#229)
- chore(security): ignore the unreachable minimatch bug in lint tooling (#228)

## 0.5.18 (2026-11-12)

* chore(release): sync the version files to v0.5.17 (#227)
* chore(release): publish the zlib 1.4-r0 fix (#226)
* chore(deps): update dependency nodejs to v24.22.3-r0 (#225)
* chore(deps): lock file maintenance (#224)
* chore(deps): update dependency balena-sdk to v23.2.20 (#223)
* chore(deps): update alpine:3.24.4 docker digest to f59abe6 (#222)
* chore(deps): update dependency balena-sdk to v23.2.18 (#220)
* chore(deps): update npm (non-major) (#221)
* docs(docker): describe the -rN pins and install operators as they are (#219)
* chore(deps): update dependency zlib to v1.4-r0 (#218)
* chore(deps): update dependency @balena/lint to v11.0.1 (#216)
* chore(deps): update alpine docker tag to v3.24.4 (#215)
* chore(ci): update github-actions (#217)
* chore(ci): update github-actions (#214)
* chore(ci): update github/codeql-action action to v4.39.2 (#213)
* chore(ci): update trufflesecurity/trufflehog action to v3.99.8 (#212)
* chore(deps): lock file maintenance (#211)
* chore(deps): update dependency @types/node to v26.6.6 (#210)
* chore(deps): update dependency @balena/lint to v11 (#209)
* chore(deps): update dependency nodejs to v24.22.1-r1 (#208)
* chore(deps): update dependency @balena/lint to v9.4.15 (#206)
* chore(deps): update node.js to v26 (#205)
* chore(deps): update dependency @balena/lint to v9.4.12 (#204)

## 0.5.16 (2026-10-09)

* fix(docker): pin zlib and install the base-image library pins as a floor (#184)
* build(deps): Bump handlebars from 4.7.9 to 4.7.10 (#183)
* chore(ci): update github-actions (#182)
* chore(ci): update trufflesecurity/trufflehog action to v3.99.1 (#181)
* chore(ci): update actions/setup-node action to v7.1.0 (#180)
* chore(ci): update actions/upload-artifact action to v7.0.2 (#179)
* chore(ci): update trufflesecurity/trufflehog action to v3.99.0 (#178)
* chore(ci): update trufflesecurity/trufflehog action to v3.98.1 (#177)
* chore(ci): update trufflesecurity/trufflehog action to v3.98.0 (#176)
* chore(deps): lock file maintenance (#175)
* chore(deps): update dependency @types/node to v24.19.1 (#173)
* chore(deps): lock file maintenance (#174)
* chore(ci): update anchore/sbom-action action to v0.24.3 (#172)
* chore(deps): update alpine packages to v3.5.9-r0 (#171)
* chore(deps): update dependency @types/node to v24.19.0 (#170)
* chore(deps): lock file maintenance (#169)
* chore(deps): lock file maintenance (#168)
* chore(deps): update dependency ubuntu to v26 (#167)
* chore(ci): update github/codeql-action action to v4.38.2 (#166)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.9 (#165)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.8 (#164)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.6 (#163)
* chore(deps): update dependency @types/node to v24.13.6 (#162)
* chore(deps): lock file maintenance (#161)
* chore(deps): lock file maintenance (#160)
* chore(deps): update dependency @balena/lint to v9.4.10 (#159)
* chore(deps): update dependency @types/node to v24.13.5 (#158)
* chore(ci): update github/codeql-action action to v4.38.1 (#157)
* chore(deps): update alpine:3.24.2 docker digest to 294b683 (#156)
* chore(deps): update alpine docker tag to v3.24.2 (#155)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.5 (#154)
* chore(ci): update docker/setup-buildx-action action to v4.4.1 (#153)
* chore(ci): update github-actions to v4.4.0 (#152)
* chore(ci): update docker/build-push-action action to v7.4.0 (#151)
* chore(deps): lock file maintenance (#150)
* chore(deps): update dependency @types/node to v24.13.4 (#149)
* chore(deps): update dependency @balena/lint to v9.4.9 (#148)
* chore(deps): lock file maintenance (#147)

## 0.5.15 (2026-09-11)

* fix(docker): float the curl apk pin so a -rN rebuild installs (#146)
* chore(ci): update github/codeql-action action to v4.38.0 (#145)
* chore(deps): lock file maintenance (#144)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.4 (#143)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.2 (#142)
* chore(deps): update dependency curl to v8.22.0-r0 (#141)
* chore(ci): update docker/setup-qemu-action action to v4.3.0 (#140)
* ci(trivy): allow the published-image scan to be triggered manually (#139)

## 0.5.14 (2026-08-31)

* chore(release): cut a patch release to ship the libssl3 fix (#138)
* chore(deps): lock file maintenance (#137)
* chore(deps): lock file maintenance (#136)
* chore(ci): update softprops/action-gh-release action to v3.0.3 (#135)
* chore(ci): update anchore/sbom-action action to v0.24.2 (#133)
* chore(deps): update dependency @balena/lint to v9.4.8 (#134)
* docs: add AGENTS.md agent guide (#132)
* chore: normalize gitignore (#131)
* chore(ci): update anchore/sbom-action action to v0.24.1 (#130)
* chore(ci): update github/codeql-action action to v4.37.9 (#129)
* chore(deps): update alpine packages to v3.5.8-r0 (#128)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.1 (#127)
* chore(deps): lock file maintenance (#126)
* chore(deps): lock file maintenance (#125)
* chore(ci): update github/codeql-action action to v4.37.8 (#124)
* chore(ci): update docker/setup-buildx-action action to v4.3.0 (#123)
* chore(ci): update balena-io/upload-balena-release-asset action to v0.2.0 (#122)
* chore(deps): lock file maintenance (#121)

## 0.5.13 (2026-08-16)

* build(docker): float the Alpine apk revision with a fuzzy version pin (#120)
* chore(deps): update dependency balena-sdk to v23.2.15 (#119)
* chore(ci): update trufflesecurity/trufflehog action to v3.97.0 (#118)
* chore(ci): update github/codeql-action action to v4.37.7 (#117)

## 0.5.12 (2026-08-10)

* chore(release): cut a patch release to refresh the published image (#116)
* chore(deps): lock file maintenance (#115)
* chore(ci): update github/codeql-action action to v4.37.6 (#114)
* chore(ci): update github/codeql-action action to v4.37.5 (#113)
* chore(deps): lock file maintenance (#112)
* chore(deps): lock file maintenance (#111)
* chore(deps): bump brace-expansion off CVE-2026-14257 (#110)
* chore(deps): update dependency balena-sdk to v23.2.14 (#109)
* chore(deps): update dependency nodejs to v24.18.1-r0 (#108)
* chore(ci): update docker/login-action action to v4.6.0 (#107)
* chore(ci): update docker/login-action action to v4.5.2 (#106)
* chore(deps): lock file maintenance (#105)
* chore(deps): lock file maintenance (#104)
* chore(ci): update github-actions (#103)
* chore(ci): update github-actions (#102)
* chore(deps): lock file maintenance (#101)
* chore(ci): update github/codeql-action action to v4.37.3 (#100)
* chore(deps): pin dependencies (#98)
* chore(ci): update github-actions (#99)
* chore(deps): lock file maintenance (#96)
* chore: centralize Renovate config via shared preset (#97)
* chore(deps): lock file maintenance (#95)
* chore(deps): update github/codeql-action digest to 7188fc3 (#94)

## 0.5.11 (2026-07-16)

* fix(deps): pin the image explicitly and ship pending runtime security patches (#93)
* ci(trivy): scan the built image, not just the filesystem (#92)
* chore(renovate): gate alpine minors, automerge apk pins (#91)
* chore(renovate): restrict typescript to v6 (#90)
* chore(deps): lock file maintenance (#89)
* chore(deps): update trufflesecurity/trufflehog action to v3.95.9 (#86)
* chore(deps): update actions/setup-node action to v7 (#87)
* chore(deps): update dependency @types/node to v24.13.3 (#85)
* chore(deps): update actions/setup-node digest to 2499707 (#82)
* chore(deps): update security actions (#83)
* chore(deps): update dependency @balena/lint to v9.4.6 (#84)
* Update packageNameTemplate for Alpine version (#81)
* style: reformat OsDecision union for prettier 3.9
* chore(deps): lock file maintenance
* chore(deps): update dependency balena-sdk to v23.2.12
* chore(deps): update docker actions
* chore(deps): update github/codeql-action digest to 54f647b
* chore(deps): update trufflesecurity/trufflehog action to v3.95.8
* Update Node.js and cURL versions in Dockerfile.template
* chore(deps): lock file maintenance
* chore(deps): update github actions
* chore(deps): update balena packages
* chore(deps): update trufflesecurity/trufflehog action to v3.95.6
* chore(deps): update security actions
* chore(deps): update dependency @balena/lint to v9.4.5

## 0.5.10 (2026-06-14)

* fix: make balena-sdk work under --jitless via node-fetch preload
* perf: cut steady-state RSS ~20% with jitless + V8 size flags
* ci: add manual experimental GHCR publish workflow
* chore: stop Renovate PRs auto-requesting code-owner review
* chore: allowlist install scripts ahead of npm v12 (allowScripts)

## 0.5.9 (2026-06-11)

* fix: store balena session token in memory, drop /tmp/work tmpfs
* chore(deps): lock file maintenance
* chore(deps): update dependency @types/node to v24.13.2
* chore(deps): update trufflesecurity/trufflehog action to v3.95.5
* chore(deps): update github actions to v6.0.3
* chore(deps): update balena packages
* Bump Alpine, Node, npm, curl versions
* chore(deps): update security actions to 8aad20d
* chore(deps): lock file maintenance
* chore(deps): update balena-io/deploy-to-balena-action action to v2.2.10
* chore(deps): update docker/setup-qemu-action digest to 0611638

## 0.5.8 (2026-05-29)

* fix: skip unsatisfiable supervisor downgrades
* chore(deps): lock file maintenance
* chore(deps): update docker actions
* chore(deps): update github/codeql-action digest to 7211b7c
* Consolidate balena deploy matrix into one job (#46)
* Tie URLs to commits (#45)
* Use official upload-balena-release-asset; slim note script
* Clarify supervisor latest/recommended is newest-available, not balena-recommended
* Automate balenaHub release notes; tidy changelog; add TruffleHog
* Add isolated write-note / write-asset spike modes
* Add throwaway release-notes spike (workflow_dispatch)

## 0.5.7 (2026-05-17)

* Compare supervisor versions v-prefix/variant-insensitively

## 0.5.6 (2026-05-17)

* Document supervisor-convergence latency; tighten HUP version gate
* chore(deps): lock file maintenance

## 0.5.5 (2026-05-17)

* Add container HEALTHCHECK
* Clarify park behaviour in README and start.sh
* Add SECURITY.md
* Restrict workflow GITHUB_TOKEN to least privilege

## 0.5.4 (2026-05-17)

* Drop editorializing line from the Acknowledgements section
* Make update loops resilient to transient API errors
* Drop logo and inline code from the balenaHub landing

## 0.5.3 (2026-05-17)

* Fix OS up-to-date detection and slow supervisor gate
* Add a post-provisioning landing page for the balenaHub block

## 0.5.2 (2026-05-15)

* Mention the supervisor in the project description
* chore(deps): lock file maintenance
* chore(deps): update security actions
* chore(deps): update actions/upload-artifact action to v7

## 0.5.1 (2026-05-15)

* Replace ENABLED_SERVICES with a DISABLED_SERVICES kill-switch
* Set OCI description annotation on the image index
* Fix cosign verify regexp in README

## 0.5.0 (2026-05-15)

* Fix shellcheck findings in release.yml
* Add CodeQL, Scorecard, Trivy, image signing and SBOM

## 0.4.0 (2026-05-15)

* Add version-family targeting, park behavior, multi-stage build

## 0.3.0 (2026-05-15)

* Sync version files to v0.2.0
* Align PR template with current CONTRIBUTING.md
* Read Node version from package.json engines in CI workflows
* Suppress alpine date-snapshot tag noise in Renovate logs
* chore: record intentional divergence from upstream
* Remove stale tooling and update contribution guidelines
* Pin Alpine packages to full apk version strings for Renovate
* Declare node types explicitly for TypeScript v6
* Add explicit rootDir for TypeScript v6 compatibility
* chore(deps): update dependency typescript to v6
* chore(deps): update github actions to v6
* fix(deps): update dependency ms to v3.0.0-canary.202508261828
* chore(deps): update docker actions
* chore(deps): lock file maintenance
* Group Renovate Action updates to reduce PR noise
* Add DCO sign-off to Renovate commits
* chore(config): migrate config renovate.json (#6)
* Rename release secret from FLOWZONE_TOKEN to RELEASE_TOKEN
* Remove SECURITY.md and drop personal copyright from NOTICE
* Replace Flowzone with explicit, focused workflows
* Refresh README with new image paths and attribution
* Add NOTICE, CONTRIBUTING, SECURITY, CODEOWNERS, PR template
* Add Renovate config
* Add multi-arch GHCR publish workflow
* Pin Flowzone to a commit SHA and restrict custom actions
* Expand supported device types for amd64/aarch64/armv7hf
* Switch container base to alpine with apk-installed Node 24
* Rename fork to autohupr and reset version to 0.0.0
* Update to Node 24, modernize deps, add supervisor updates
* Merge pull request #11 from balena-io-experimental/use_detached_hup
* Use HUP detached mode for improved resilience with an unreliable network
* Update configuration and dependencies; implement lint fixes
* Merge pull request #8 from balena-labs-projects/jaomaloy/set-target-version
* Allow user to set target version
* Merge pull request #7 from balena-labs-projects/move-to-labs-projects
* moving from balenablocks to balena-labs-projects
* Merge pull request #6 from balenablocks/flowzone
* Switch from balenaCI to flowzone
* Merge pull request #3 from balenablocks/kyle/update-readme
* Fix typo in readme
* Merge pull request #2 from balenablocks/kyle/publish-to-balenahub
* Update balena-sdk to v15.59.2
* Merge pull request #1 from balenablocks/kyle/publish-to-balenahub
* Set balenaCI repo type to generic
* Update packages
* Update readme and docker-compose examples
* Add balena.yml with block description and assets
* Add deploy-to-balena github action
* Catch errors when upgrade status cannot be retrieved
* Remove fail/retry loop and wait until next interval
* Initial commit

## 0.2.0 (2026-05-15)

* Pin Alpine packages to full apk version strings for Renovate
* Declare node types explicitly for TypeScript v6
* Add explicit rootDir for TypeScript v6 compatibility
* chore(deps): update dependency typescript to v6
* chore(deps): update github actions to v6
* fix(deps): update dependency ms to v3.0.0-canary.202508261828
* chore(deps): update docker actions
* chore(deps): lock file maintenance
* Group Renovate Action updates to reduce PR noise
* Add DCO sign-off to Renovate commits
* chore(config): migrate config renovate.json (#6)
* Rename release secret from FLOWZONE_TOKEN to RELEASE_TOKEN
* Remove SECURITY.md and drop personal copyright from NOTICE
* Replace Flowzone with explicit, focused workflows
* Refresh README with new image paths and attribution
* Add NOTICE, CONTRIBUTING, SECURITY, CODEOWNERS, PR template
* Add Renovate config
* Add multi-arch GHCR publish workflow
* Pin Flowzone to a commit SHA and restrict custom actions
* Expand supported device types for amd64/aarch64/armv7hf
* Switch container base to alpine with apk-installed Node 24
* Rename fork to autohupr and reset version to 0.0.0
* Update to Node 24, modernize deps, add supervisor updates

## 0.1.2 (2026-05-14)

* Rename release secret from FLOWZONE_TOKEN to RELEASE_TOKEN

## 0.1.1 (2026-05-14)

* Remove SECURITY.md and drop personal copyright from NOTICE

## 0.1.0 (2026-05-14)

* Replace Flowzone with explicit, focused workflows
* Refresh README with new image paths and attribution
* Add NOTICE, CONTRIBUTING, SECURITY, CODEOWNERS, PR template
* Add Renovate config
* Add multi-arch GHCR publish workflow
* Pin Flowzone to a commit SHA and restrict custom actions
* Expand supported device types for amd64/aarch64/armv7hf
* Switch container base to alpine with apk-installed Node 24
* Rename fork to autohupr and reset version to 0.0.0
* Update to Node 24, modernize deps, add supervisor updates
* Merge pull request #11 from balena-io-experimental/use_detached_hup
* Use HUP detached mode for improved resilience with an unreliable network
* Update configuration and dependencies; implement lint fixes
* Merge pull request #8 from balena-labs-projects/jaomaloy/set-target-version
* Allow user to set target version
* Merge pull request #7 from balena-labs-projects/move-to-labs-projects
* moving from balenablocks to balena-labs-projects
* Merge pull request #6 from balenablocks/flowzone
* Switch from balenaCI to flowzone
* Merge pull request #3 from balenablocks/kyle/update-readme
* Fix typo in readme
* Merge pull request #2 from balenablocks/kyle/publish-to-balenahub
* Update balena-sdk to v15.59.2
* Merge pull request #1 from balenablocks/kyle/publish-to-balenahub
* Set balenaCI repo type to generic
* Update packages
* Update readme and docker-compose examples
* Add balena.yml with block description and assets
* Add deploy-to-balena github action
* Catch errors when upgrade status cannot be retrieved
* Remove fail/retry loop and wait until next interval
* Initial commit
