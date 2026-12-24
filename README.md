![Orca in Arabic · DXBMARK](assets/cover.jpg)

[العربية](README.ar.md) · [Orca Marketplace](https://orca.dev/plugins/dxbmark/orca-arabic-uae) · [DXBMARK](https://dxbmark.com)

# Arabic for Orca (العربية)

A community-maintained Arabic language pack by **DXBMARK LLC**, for Arabic-speaking developers worldwide. Work with Orca's interface in Modern Standard Arabic, with the United Arab Emirates as the localisation reference.

| | |
|---|---|
| Language in Orca | العربية / Arabic |
| Locale | `ar` (catalogue: `ar-AE.json`) |
| Version | v0.1.4 |
| Minimum Orca version | 1.4.313 |
| Access | Content only, no executable code |
| Licence | MIT |

## What's included

- Arabic interface strings for the supported Orca translation catalogue, including AI agents, bots, workspace settings, Git, SSH, chat and orchestration.
- Developer-focused terminology, with GitHub pull requests distinguished from GitLab merge requests. Abbreviations such as PR, MR and CLI stay in Latin script, as in all of Orca's built-in languages.
- Arabic plural forms for 587 message families, with technical identifiers and placeholders preserved.
- No executable code, network requests, telemetry or additional permissions.

The catalogue targets Orca 1.4.321 and the upstream main snapshot dated 24 December 2026. The minimum version remains 1.4.313. Orca-protected strings remain controlled by the host. Orca also controls layout, font selection and bidirectional rendering.

## Verified catalogue coverage

| Metric | Orca 1.4.321 stable | Upstream main (7c9d670) |
|---|---:|---:|
| English source keys | 29,163 | 29,305 |
| Protected keys | 2,919 | 2,936 |
| Eligible keys | 26,244 | 26,369 |
| Eligible keys present | 26,240 | 26,369 |
| Eligible key coverage | 99.98% | 100% |
| Protected keys included | 0 | 0 |

The v0.1.4 pack contains **28,901 non-empty entries**. v0.1.4 removes five strings that Orca now protects (one MCP status string and four permission prompt strings for messages from paired servers), so Orca 1.4.321 shows its own English text for those four strings. It adds 70 more source keys from the newest upstream main, writes product and brand names exactly as Orca does in every language, and shows each language in the language list by its own name. It also adds 196 new source keys and 18 Arabic plural variants (3 new families, 587 in total), and updates 33 strings whose English source changed. v0.1.3 added 437 source keys and 96 additional Arabic plural variants (24 new families), and we updated 19 existing strings for source changes. Previously included legacy keys remain for backwards compatibility. These counts measure key presence, not word count, linguistic perfection or every visible surface. Commands, product names and identifiers can remain unchanged. Full RTL visual acceptance remains an upstream layout and device-level test responsibility.

[Stable English catalogue](https://github.com/stablyai/orca/blob/v1.4.321/src/renderer/src/i18n/locales/en.json) · [Development snapshot](https://github.com/stablyai/orca/tree/7c9d67006ddecba5f9ceb6f6061254a891a3d287) · [Orca policy](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-listing-policy.md)

## Supported desktop platforms

| Platform | Architectures |
|---|---|
| macOS | x64 (Intel), ARM64 (Apple Silicon) |
| Windows | x64, ARM64 |
| Linux | x64, ARM64 |

Orca 1.4.313 or later. The same data-only catalogue targets all six desktop architectures. Source validation passed; the official CLI validator passed on Linux x64. Native GUI and full RTL acceptance on all targets have not been verified.

[Orca downloads](https://orca.dev/download)

## Install

1. Open [the community listing](https://orca.dev/plugins/dxbmark/orca-arabic-uae).
2. Select **Open in Orca**, then install and enable the language pack.
3. Go to **Settings → Appearance → Language** and select **العربية**.

For development, install the unpacked plugin folder in Orca. A local folder is identified as `local`, not as the DXBMARK marketplace publisher. To revert, select English or System in the language selector.

## Gallery

Actual Orca 1.4.316 captures, cropped to focus on the relevant interface and omit personal workspace information.

![Arabic agent settings](assets/screenshots/agents.jpg)

![Arabic orchestration settings](assets/screenshots/orchestration.jpg)

![Arabic appearance and language selector](assets/screenshots/appearance.jpg)

[Original emerald launch artwork](assets/launch-cover.jpg)

## DXBMARK developer community

Help shape useful, free developer tools for Orca. We welcome translation reports, accessibility feedback, and proposals for new plugins that solve real development problems. DXBMARK LLC evaluates feasibility, usefulness and Orca policy compliance before deciding whether to develop and publish an idea. Contributors to accepted, shipped ideas will be credited with their consent in the relevant plugin documentation or release notes.

- [Report a translation issue or propose a plugin](https://github.com/DXBMARK/orca-arabic-uae/issues/new/choose)
- [Join discussions](https://github.com/DXBMARK/orca-arabic-uae/discussions)
- [Contribution guide](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md)
- [DXBMARK LLC](https://dxbmark.com) · [info@dxbmark.com](mailto:info@dxbmark.com)

## Feedback and maintenance

Report translation issues via [GitHub Issues](https://github.com/DXBMARK/orca-arabic-uae/issues). Include the Orca version, affected screen, source text and suggested Arabic wording. Do not include credentials or private project information.

Developed and maintained by [DXBMARK LLC](https://dxbmark.com), a UAE technology and software company. General enquiries: [info@dxbmark.com](mailto:info@dxbmark.com). This is an independent community translation, not an official Orca release unless Orca grants that status.

See [CHANGELOG.md](CHANGELOG.md) and [LICENSE](LICENSE).

## Third-party

- Original Orca source: Lovecast Inc., MIT, [stablyai/orca](https://github.com/stablyai/orca). Its copyright notice is retained in LICENSE.
- Translation generation assisted by [Helsinki-NLP/opus-mt-tc-big-en-ar](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-ar) and [ai-path's CTranslate2 conversion](https://huggingface.co/ai-path/opus-mt-tc-big-en-ar-ct2) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Translation candidates were edited and compiled separately. No model weights are distributed.
