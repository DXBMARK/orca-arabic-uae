![Orca in Arabic · DXBMARK](assets/cover.jpg)

[العربية](README.ar.md) · [Orca Marketplace](https://orca.dev/plugins/dxbmark/orca-arabic-uae) · [DXBMARK](https://dxbmark.com)

# Arabic for Orca (العربية)

A community-maintained Arabic language pack by **DXBMARK**, for Arabic-speaking developers worldwide. Work with Orca's interface in Modern Standard Arabic, with the United Arab Emirates as the localisation reference.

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

## Feedback and maintenance

Report translation issues via [GitHub Issues](https://github.com/DXBMARK/orca-arabic-uae/issues). Include the Orca version, affected screen, source text and suggested Arabic wording. Do not include credentials or private project information.

Maintained by [DXBMARK](https://dxbmark.com). This is an independent community translation, not an official Orca release unless Orca grants that status.

See [CHANGELOG.md](CHANGELOG.md) and [LICENSE](LICENSE).

## Third-party

- Original Orca source: Lovecast Inc., MIT, [stablyai/orca](https://github.com/stablyai/orca). Its copyright notice is retained in LICENSE.
- Translation generation assisted by [Helsinki-NLP/opus-mt-tc-big-en-ar](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-ar) and [ai-path's CTranslate2 conversion](https://huggingface.co/ai-path/opus-mt-tc-big-en-ar-ct2) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Translation candidates were edited and compiled separately. No model weights are distributed.
