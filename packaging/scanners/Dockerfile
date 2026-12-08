# Scanner images for `make scan` (scripts/scan.sh), pinned by tag (for readers and Dependabot) and
# multi-platform digest (what runs). Not built: scripts/scan.sh reads each image from its FROM line
# (by stage name) and runs it with its own hardening: non-root, no capabilities, read-only root
# filesystem, repository mounted read-only. Dependabot (docker ecosystem) keeps them current.
# To be replaced by burrow itself once released (scanners as presets).
FROM docker.io/trufflesecurity/trufflehog:3.100.1@sha256:9c7a8325d43a4af2960d3f21d61a08981d8a1bf0542e007efa2e47097e386452 AS trufflehog
FROM docker.io/semgrep/semgrep:1.187.0@sha256:0c8dfa7aa1ca8c50233ec9110e8cd88d139dedd603d56507493f74c6f4b3e062 AS semgrep
FROM docker.io/aquasec/trivy:0.77.0@sha256:6c905f47039ccead7e05e9c452b9a880e02d5a410d7eb6b70fa71fd9f7f54a36 AS trivy
USER 65532:65532
