# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/bborbe/k8s to v1.17.3, github.com/bborbe/validation to v1.5.16, github.com/onsi/ginkgo/v2 to v2.36.0

## v1.8.53

- chore: update github.com/bborbe/errors to v1.7.3, github.com/bborbe/k8s to v1.17.2, github.com/bborbe/validation to v1.5.14, github.com/onsi/gomega to v1.45.0

## v1.8.52

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/k8s to v1.17.1, github.com/bborbe/validation to v1.5.13, github.com/onsi/ginkgo/v2 to v2.35.0, k8s.io/apimachinery to v0.39.0-alpha.0, k8s.io/client-go to v0.39.0-alpha.0

## v1.8.51

- chore: update github.com/bborbe/k8s to v1.17.0, github.com/bborbe/validation to v1.5.12

## v1.8.50

- chore: update github.com/bborbe/errors to v1.7.1, github.com/bborbe/k8s to v1.16.2, github.com/bborbe/validation to v1.5.11

## v1.8.49

- chore: remove orphaned section comments left in `.trivyignore` by the stale-ignore sweep

## v1.8.48

- chore: remove 20 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)
- chore: install Trivy from a pinned release tarball in CI so the job no longer depends on the retired apt-key helper

## v1.8.47

- chore: update Go to 1.27.4 and github.com/bborbe/k8s to v1.14.33

## v1.8.46

- chore: update github.com/bborbe/k8s to v1.14.32, github.com/bborbe/validation to v1.5.9, github.com/onsi/ginkgo/v2 to v2.34.0, k8s.io/apimachinery to v0.38.0-beta.0, k8s.io/client-go to v0.38.0-beta.0

## v1.8.45

- chore: restate the do-not-merge contract in the gate workflow

## v1.8.44

- chore: update github.com/bborbe/errors to v1.6.6, github.com/bborbe/k8s to v1.14.31, github.com/bborbe/validation to v1.5.8

## v1.8.43

- chore: update go module dependencies

## v1.8.42

- chore: update github.com/bborbe/k8s to v1.14.29

## v1.8.41

- chore: update github.com/bborbe/k8s to v1.14.28

## v1.8.40

- chore: update go module dependencies

## v1.8.39

- chore: update github.com/bborbe/k8s to v1.14.27

## v1.8.38

- chore: update github.com/bborbe/k8s to v1.14.26

## v1.8.37

- chore: update github.com/bborbe/k8s to v1.14.25

## v1.8.36

- chore: update k8s.io/apimachinery to v0.38.0-alpha.3, k8s.io/client-go to v0.38.0-alpha.3

## v1.8.35

- chore: update github.com/bborbe/errors to v1.6.5, github.com/bborbe/k8s to v1.14.24, github.com/bborbe/validation to v1.5.6, sigs.k8s.io/structured-merge-diff/v7 to v7.0.1

## v1.8.34

- chore: update go module dependencies

## v1.8.33

- chore: update Go to 1.27.3 and github.com/bborbe/k8s to v1.14.23, github.com/bborbe/validation to v1.5.5

## v1.8.32

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.3, github.com/bborbe/k8s to v1.14.22, github.com/bborbe/validation to v1.5.4, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, k8s.io/apimachinery to v0.38.0-alpha.2, k8s.io/client-go to v0.38.0-alpha.2

## v1.8.31

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v1.8.30

- chore: update Go to 1.27.1

## v1.8.29

- chore: update github.com/bborbe/k8s to v1.14.17, github.com/onsi/gomega to v1.43.0

## v1.8.28

- chore: update github.com/bborbe/errors to v1.6.0, k8s.io/apimachinery to v0.37.0, k8s.io/client-go to v0.37.0

## v1.8.27

- chore: update github.com/bborbe/errors to v1.5.21, github.com/bborbe/k8s to v1.14.16, github.com/bborbe/validation to v1.4.23

## v1.8.26

- chore: update github.com/bborbe/k8s to v1.14.14
## v1.8.25

- chore: update github.com/bborbe/k8s to v1.14.12

## v1.8.24

- chore: update github.com/bborbe/validation to v1.4.22

## v1.8.23

- chore: update Go to 1.27.0 and update dependencies
- chore: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0 for Go 1.27 toolchain compatibility
- chore: Run gofmt last in format target so golines wrapping is normalized before the gofmt lint check

## v1.8.22

- chore: update dependencies

## v1.8.21

- chore: update Go to 1.26.6 and update dependencies (GO-2026-5026, GO-2026-5972, GO-2026-6090, GO-2026-6218, CVE-2026-56864, CVE-2026-56865)

## v1.8.20

- docs: add a License section to the README

## v1.8.19

- chore: Update Go to 1.26.5 and update dependencies

## v1.8.18

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v1.8.17

- Bump github.com/bborbe/errors to v1.5.16
- Bump github.com/bborbe/k8s to v1.14.5
- Bump github.com/bborbe/validation to v1.4.16
- Bump sigs.k8s.io/structured-merge-diff/v6 to v6.4.2
- Bump go toolchain to 1.26.5 and other indirect deps

## v1.8.16

- Bump github.com/bborbe/k8s to v1.14.4
- Bump github.com/bborbe/collection, math, parse, run, time deps
- Bump github.com/getsentry/sentry-go to v0.46.2
- Bump k8s.io/apiextensions-apiserver to v0.36.2

## v1.8.15

- Bump bborbe/errors to v1.5.15
- Bump bborbe/validation to v1.4.15
- Bump ginkgo/gomega test dependencies
- Bump k8s.io/apimachinery and k8s.io/client-go to v0.36.2
- Bump golang.org/x transitive dependencies

## v1.8.14

- bump k8s.io/apimachinery + k8s.io/client-go to v0.36.1
- bump golang.org/x/net v0.55.0, x/sys v0.45.0 (security fixes)
- bump bborbe/k8s v1.14.3, bborbe/time v1.27.0
- upgrade go directive to 1.26.4
- inline errcheck+gosec into golangci-lint; drop standalone runners

## v1.8.13

- bump go 1.26.2 → 1.26.3
- bump bborbe/errors v1.5.11 → v1.5.13
- bump bborbe/validation v1.4.12 → v1.4.13
- bump structured-merge-diff v6.3.2 → v6.4.0

## v1.8.12

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 489 to 77 lines.

## v1.8.11

- bump Go toolchain to 1.26.2
- update counterfeiter to v6.12.2
- ignore new vuln scanner findings (bbolt, bleve, aws-sdk-go-v2)
- improve vulncheck with JSON filtering and allowlist

## v1.8.10

- bump golangci-lint to v2.11.4
- bump osv-scanner to v2.3.5
- bump go-modtool to v0.7.1
- add opencontainers/runtime-spec replace directive
- update indirect deps

## v1.8.9

- downgrade fxamacker/cbor/v2 v2.9.1 → v2.9.0
- downgrade go.yaml.in/yaml/v2 v2.4.4 → v2.4.3
- downgrade k8s.io/klog/v2 v2.140.0 → v2.130.1
- downgrade k8s.io/kube-openapi and k8s.io/utils to earlier versions

## v1.8.8

- Enabled parallel golangci-lint runners

## v1.8.7

- chore: enable golangci-lint in check target and fix all lint violations (depguard, prealloc, revive, staticcheck)
- chore: update .golangci.yml to standard project config with nestif, errname, unparam, bodyclose, forcetypeassert, asasalint, prealloc linters

## v1.8.6

- standardize Makefile: multiline trivy format

## v1.8.5

- chore: verify project health — all tests pass, linting clean, precommit succeeds

## v1.8.3

- Update Go to 1.26.0

## v1.8.2

- Update Go from 1.25.5 to 1.25.7
- Update bborbe dependencies (errors, k8s, validation)
- Update Kubernetes client libraries to v0.33.7
- Update testing frameworks (ginkgo v2.28.1, gomega v1.39.1)
- Update various indirect dependencies

## v1.8.1

- update go to 1.25.5 and dependencies
- add go-modtool to tools.go
- cleanup go.mod exclude blocks

## v1.8.0

- update go and deps

## v1.7.0

- Add GitHub workflows for CI, Claude Code, and Claude Code review
- Add golangci-lint configuration
- Update Makefile with new targets (lint, gosec, trivy, osv-scanner)
- Update Go version from 1.24.1 to 1.25.2
- Add new security scanning and linting tools
- Code formatting improvements

## v1.6.0

- remove vendor
- go mod update

## v1.5.2

- add namespace to Alert.Identifier

## v1.5.1

- fix Alert.Identifier
- add test for Alert

## v1.5.0

- add AlertEventHandler
- add ResourceEventHandler

## v1.4.1

- enable applyconfig

## v1.4.0

- use new k8s code generator

## v1.3.4

- go mod update
 
## v1.3.3

- update to k8s v0.31.0
- go mod update

## v1.3.2

- use interface instead clientset struct

## v1.3.1

- refactor create clientset

## v1.3.0

- add clientset creator
- add alerts contains

## v1.2.0

- add AlertDeployer
- go mod update

## v1.1.0

- add sort
- go mod update

## v1.0.1

- downgrade k8s to v0.28.6

## v1.0.0

- Initial Version
