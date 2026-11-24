<p align="center"><img src="https://raw.githubusercontent.com/lanka-data-layer/.github/main/brand/logo-512.png?v=2" width="120" alt="Lanka Data Layer"></p>

<h3 align="center">Lanka Data Layer · open data for Sri Lanka</h3>

<p align="center">The data behind <a href="https://github.com/prabhavalabs/lanka-data-layer">Lanka Data Layer</a>: archives of official documents, scheduled captures of public sources, and every data release, kept in the open with their provenance.</p>

---

**What lives here**

| Repository | Holds |
|---|---|
| [`archive-gazettes`](https://github.com/lanka-data-layer/archive-gazettes) | Every extraordinary gazette of the Department of Government Printing since 2010, in Sinhala, Tamil and English. Metadata and its full history are in git, and the PDFs are monthly release downloads. |
| `capture-*` | Scheduled captures of fast-changing public sources (river levels, disaster bulletins, weather), checked against a schema on every run *(coming)* |
| `releases` | Each data release of the platform (CSV, Parquet, GeoJSON, PMTiles) with its catalogue *(coming)* |

**How it is kept**

- **Provenance.** Every file records where it came from, when it was fetched and its SHA-256. The platform ingests captures at a pinned commit, so anyone can check out exactly what was used.
- **Fails loudly.** A capture that no longer matches its schema fails its run instead of writing empty data, and stale captures are flagged.
- **Small repositories.** History stays in git, and large files go in release assets.
- **Clear licences.** Code is Apache-2.0 and our metadata is CC BY 4.0. Official texts are not under copyright (Intellectual Property Act No. 36 of 2003, s. 8). Other data keeps its source's terms, which are stated in each repository.
- **No personal data** without a redaction policy.

**Design:** [ADR 0027](https://github.com/prabhavalabs/lanka-data-layer/blob/main/docs/architecture-v2/adr/0027-data-organisation-on-github.md) · [The civic record](https://github.com/prabhavalabs/lanka-data-layer/blob/main/docs/architecture-v2/13-civic-record.md)

<sub>A <a href="https://github.com/prabhavalabs">Prabhava Labs</a> project: open-source tools, built in public. 🇱🇰</sub>
