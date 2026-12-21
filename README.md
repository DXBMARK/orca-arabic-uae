# Arabic (العربية) for Orca
**Developed and maintained as an independent community localization project by DXBMARK.**

**اللغة العربية لجميع الناطقين بها، من تطوير DXBMARK.**

Professional Modern Standard Arabic for Arabic-speaking developers worldwide, with the UAE (ar-AE) as the linguistic reference. The registered locale is generic Arabic (ar), so the language selector displays العربية / Arabic. The catalog filename is ar-AE.json. Regional formatting is controlled by Orca's effective locale.

Version **0.1.1** targets the Orca v1.4.313 English catalogue. The original catalogue covers Orca v1.4.313; three strings subsequently protected by Orca have been omitted from this release. The Arabic catalogue includes six plural forms for 560 families. Technical identifiers retain their original spelling. Orca controls protected copy and the desktop layout. Arabic locale direction is verified in the bundled i18next engine. Full desktop RTL visual acceptance is unverified. GitHub pull requests use طلب سحب and GitLab merge requests use طلب دمج.

No executable code, network calls, permissions, telemetry or runtime capabilities.

## Development installation
Install the unpacked plugin folder in a running Orca desktop, then choose Settings > Appearance > Language > العربية. [Install from the Orca community marketplace](https://orca.dev/plugins/DXBMARK/orca-arabic-uae).

## Attribution and licence
- Localization: DXBMARK. Marketplace publisher is derived from the repository owner at publication. Local installations use the local publisher identifier.
- Original Orca source: Lovecast Inc., MIT, https://github.com/stablyai/orca. Its copyright notice is retained in LICENSE.
- Translation generation assisted by Helsinki-NLP/opus-mt-tc-big-en-ar and ai-path's CTranslate2 conversion (CC BY 4.0): https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-ar and https://huggingface.co/ai-path/opus-mt-tc-big-en-ar-ct2. Translation candidates edited and compiled separately. No model weights distributed.

![Orca in Arabic by DXBMARK](assets/cover.jpg)

## v0.1.1
- New bilingual cover and AR icon with the UAE flag.
- Excluded three additional strings protected by the current Orca policy.
