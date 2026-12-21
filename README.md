![Orca in Arabic · DXBMARK](assets/cover.jpg)

[العربية](README.ar.md) · [Orca Marketplace](https://orca.dev/plugins/dxbmark/orca-arabic-uae) · [DXBMARK](https://dxbmark.com)

# Arabic for Orca (العربية)

A community-maintained Arabic language pack by **DXBMARK LLC**, for Arabic-speaking developers worldwide. Work with Orca's interface in Modern Standard Arabic, with the United Arab Emirates as the localisation reference.

| | |
|---|---|
| Language in Orca | العربية / Arabic |
| Locale | `ar` (catalogue: `ar-AE.json`) |
| Version | v0.1.2 |
| Minimum Orca version | 1.4.313 |
| Access | Content only, no executable code |
| Licence | MIT |

## What's included

- Arabic interface strings for the supported Orca translation catalogue, including AI agents, bots, workspace settings, Git, SSH, chat and orchestration.
- Developer-focused terminology, with GitHub pull requests distinguished from GitLab merge requests.
- Arabic plural forms for 560 message families, with technical identifiers and placeholders preserved.
- No executable code, network requests, telemetry or additional permissions.

The translation is aligned with the Orca 1.4.313 English catalogue. Orca-protected strings, including three newly protected entries excluded in v0.1.1, remain under the host application's control. Orca also controls layout and bidirectional rendering. Full desktop RTL visual acceptance and complete coverage of newer releases have not been independently established.

## Verified catalogue coverage

| Metric | v0.1.2, Orca 1.4.313 baseline |
|---|---:|
| English source string keys | 28,756 |
| Host-protected keys at baseline | 2,898 |
| Eligible source keys at baseline | 25,858 |
| Matching source keys supplied | 25,855 |
| Eligible key coverage (rounded) | 99.99% |
| Additional Arabic plural forms (560 families × 4) | 2,240 |
| Total non-empty pack entries | 28,095 |

These are JSON string paths, not word counts or a guarantee of every visible screen. Three baseline-eligible keys were deliberately excluded in v0.1.1 because newer Orca rules protect them. Technical names and identifiers can remain in English. Orca's integer coverage display may round down to 99%. A comparison with the upstream main snapshot on 21 December 2026 (commit `60a88cfe`) found 29,111 English desktop keys; 25,763 of 26,200 eligible keys match (98.33%) using that snapshot's protection rules. This is a development snapshot comparison, not a new release or full UI test.

[English source baseline](https://github.com/stablyai/orca/blob/v1.4.313/src/renderer/src/i18n/locales/en.json) · [Orca listing policy](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-listing-policy.md)

## Platform compatibility

| Platform | Status |
|---|---|
| macOS (Apple Silicon / Intel) | Desktop pack supported; Arabic screens demonstrated on macOS with Orca 1.4.316. Both architectures not individually tested. |
| Windows (x64 / ARM64) | Shared desktop catalogue; expected compatible, GUI acceptance not verified. |
| Linux (x64 / ARM64) | Shared desktop catalogue; expected compatible, GUI acceptance not verified. |
| iOS / Android | Not supported by this desktop pack. Native mobile has a separate bundled language catalogue. |
| Web / remote server | No separate web or server localisation claimed. Remote workspaces do not install a mobile pack. |

[Orca platform downloads](https://orca.dev/download) · [Mobile companion](https://orca.dev/docs/mobile)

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
