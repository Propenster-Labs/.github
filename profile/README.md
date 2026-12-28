# Propenster Labs

**Agentic AI and high-performance open-source infrastructure for pathogen genomic surveillance.**

[Website](https://propenster.me/) · [SPMS Workbench](https://spms.propenster.me/) · [Swine Flu Atlas](https://flu.propenster.me/) · [PRRSV Atlas](https://prrsv-atlas.propenster.me/) · [PRRSV Metadata Curator](https://prrsv-metadata-curator.propenster.me/) · [Hugging Face](https://huggingface.co/propenster) · [LinkedIn](https://www.linkedin.com/company/propenster-labs/)

Propenster Labs builds Model Context Protocol (MCP) servers, phylogenetic classification pipelines, and interactive surveillance platforms over public NCBI GenBank viral sequence corpora — turning 24+ years of PRRSV and Swine Influenza A Virus (swIAV) sequence data into auditable, natural-language intelligence.

---

## Live Surveillance Platforms

| Platform | Focus | Stack | Links |
|---|---|---|---|
| **SPMS — Swine Pathogen MCP Server** | Conversational MCP workbench over 89,813 PRRSV-1/2 & swIAV HA/NA records with 95% Wilson CIs, MAFFT, FastTree/IQ-TREE 2, Nextclade & octoFLU | Rust · DuckDB · MCP · SvelteKit · Gemini / Ollama | [Live App](https://spms.propenster.me/) · [Repo](https://github.com/propenster-labs/swine-pathogen-mcp-server) · [Zenodo](https://doi.org/10.5281/zenodo.25438356) |
| **Swine Flu Atlas** | Interactive U.S. Swine Influenza A (H1/H3 HA) phylogeny viewer with 5 live colorings & Gemini AI surveillance assistant | Next.js · Nextstrain Augur · octoFLU · Cloudflare R2 | [Live App](https://flu.propenster.me/) · [Repo](https://github.com/propenster-labs/swine-flu-atlas) |
| **PRRSV Atlas** | U.S. PRRSV-2 ORF5 geographic & lineage atlas (2000–present) across 16,500+ GenBank sequences with Nextclade & PRRS-Loom dual typing | Next.js · Nextclade · PRRS-Loom · DuckDB · Google Maps | [Live App](https://prrsv-atlas.propenster.me/) · [Repo](https://github.com/propenster-labs/prrsv-atlas) |
| **PRRSV Metadata Curator** | Public metadata completeness audit across 16,723 U.S. PRRSV-2 ORF5 records (76 study clusters) with ready-to-fill `gb-admin` TSV update templates | Next.js · DuckDB · NCBI Entrez · Cloudflare | [Live App](https://prrsv-metadata-curator.propenster.me/) · [Repo](https://github.com/propenster-labs/prrsv-metadata-curator) |

---

### SPMS — Swine Pathogen MCP Server
[![SPMS Workbench](../assets/spms-workbench.png)](https://spms.propenster.me/)

### Swine Flu Atlas
[![Swine Flu Atlas](../assets/swine-flu-atlas.png)](https://flu.propenster.me/)

### PRRSV Atlas
[![PRRSV Atlas](../assets/prrsv-atlas.png)](https://prrsv-atlas.propenster.me/)

### PRRSV Metadata Curator
[![PRRSV Metadata Curator](../assets/prrsv-metadata-curator.png)](https://prrsv-metadata-curator.propenster.me/)

---

## Open-Weight Domain Models

- **[`codet5p-220m-bio`](https://huggingface.co/propenster/codet5p-220m-bio)** — CodeT5+ 220M continued-pretrained on 600M tokens of biology/bioinformatics code (held-out loss `0.662 → 0.501`) and fine-tuned on 530K domain code-task pairs.
- **[`excel-slm-0.5b`](https://huggingface.co/propenster/excel-slm-0.5b)** — LoRA fine-tune of Qwen2.5-Coder-0.5B with an execution-based evaluation harness, tripling exact formula match accuracy across 481 unseen spreadsheets (`46.6%` vs. `15.2%` baseline).

---

## Companion Bioinformatics Tools

- **[PRRSifier](https://github.com/propenster/prrsifier)** — Fast Rust CLI for PRRSV-1/2 ORF5 lineage classification with two-tier novelty detection and exact patristic distances ([Zenodo DOI](https://doi.org/10.5281/zenodo.24798864)).
- **[Cladescope](https://github.com/propenster/Cladescope)** — Cross-platform C++/Qt GPU-accelerated desktop viewer for large phylogenetic trees ([Zenodo DOI](https://doi.org/10.5281/zenodo.24764999)).
- **[RECoVA](https://github.com/propenster/RECoVA)** — Rust workflow joining viral recombination detection (3Seq, GENECONV, RDP) with IQ-TREE 2 phylogenetics.

---

## Contact

- **Web:** [propenster.me](https://propenster.me/)
- **Email:** [faith@propenster.me](mailto:faith@propenster.me)
- **LinkedIn:** [Propenster Labs](https://www.linkedin.com/company/propenster-labs/)
