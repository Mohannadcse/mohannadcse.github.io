---
layout: post
date: 2026-12-04
inline: true
related_posts: false
---

🔍 Our article [*How the SBOM Decides What VEX Can Fix*]({{ '/blog/2026/sbom-decides-what-vex-can-fix/' | relative_url }}) is now cited as evidence in two upstream issues: [anchore/syft#4895](https://github.com/anchore/syft/issues/4895#issuecomment-7404895139) and [seebom-labs/BOMHort#639](https://github.com/seebom-labs/BOMHort/issues/639). The BOMHort bug makes the scanner miss every vulnerability in Debian and Alpine packages and raise false alarms on Red Hat packages; the report, filed in late November, cites our article, which had already raised the same issue for Ubuntu packages (PyYAML under Grype and Trivy) weeks earlier.
