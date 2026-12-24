# Changelog

## v0.1.4

- Removed `settings.mcpServers.status.notChecked` ("Not checked yet"). Orca now protects MCP server status text, so it ignored this translation and the directory listed the pack with a note for the author. Orca already showed its own text there, so nothing visible changes.
- Added all 196 new eligible source keys from Orca 1.4.321 and main af773fb (119 also needed for 1.4.321): sidebar sections, the settings file, phone removal, live agent status hooks, chat drafts, pane moves, Copilot CLI cached usage, Azure DevOps Server and the Threads view.
- Added 18 Arabic plural variants across 3 new message families (587 families in total).
- Updated 29 existing strings whose English source changed, including the move from "devices" to "phones" in mobile pairing.
- Removed four more strings that Orca's newest main (7c9d670) protects: the permission prompt shown when a paired server messages your bots (`components.native-chat.pairedServerAsk.once`, `.alwaysAllow`, `.deny` and `bots.needs.pairedAskThisServer`). Orca's strict loader rejects a pack that overrides protected copy, so keeping them would stop the whole pack loading in the next Orca release. Orca 1.4.321 shows its own English text for these four strings.
- Added 70 more eligible source keys from Orca main 7c9d670 and updated 4 strings whose English source changed there.
- Brand and product names now follow Orca's own convention, checked against all of Orca's built-in languages and its never-translate list: Google (6 strings), Android, Mac, Unicode, Hermes, Hermes Agent, Goose, Freebuff, Claude Agent Teams and Google Agent Platform are written as in English, and the sample name Jordan Lee stays in Latin script. Search keywords keep their Arabic forms because Orca always matches the English keyword as well.
- The language list shows English and Türkçe by their own names, like every other language in the list.
- Abbreviations PR, MR and CLI are written in Latin script in 274 strings, as in all ten of Orca's built-in languages and its locale guides. The full terms pull request and merge request stay translated.
- Terms follow Orca's locale glossaries and the pack's existing vocabulary. Product names, commands, environment variables and labels from other products' interfaces stay as written.
- 28,901 non-empty catalogue entries, with 100% eligible key presence against Orca main 7c9d670 (26,369/26,369) and 26,240/26,244 against Orca 1.4.321. Zero protected strings, checked with Orca's own protected-copy rules. Orca's strict parser and authoring check pass against 1.4.321, af773fb, 7a9f87d and 7c9d670.
- No manifest, access or minimum version changes.
- حذف خمسة نصوص أصبح Orca يحميها، وإضافة 266 مفتاحاً جديداً و18 صيغة جمع، وتحديث 33 نصاً تغيّر مصدرها. كتابة أسماء المنتجات والعلامات التجارية كما يكتبها Orca، وعرض اللغات بأسمائها الأصلية، وكتابة الاختصارات PR وMR وCLI بالحروف اللاتينية كما في لغات Orca المدمجة. مجموع المدخلات 28,901 وتغطية المفاتيح المتاحة 100% في أحدث فرع تطوير.

## v0.1.3

- Added all 437 missing eligible desktop source keys from the audited main snapshot (358 also needed for Orca 1.4.316).
- Added 96 Arabic plural variants across 24 new message families; reviewed 19 changed source strings.
- 28,628 non-empty catalogue entries; 100% eligible key presence against Orca 1.4.316 (26,129/26,129) and main snapshot 60a88cfe (26,200/26,200).
- Zero protected string overrides; strict source validation and Linux x64 CLI validation passed. No architecture-specific code or additional access.
- Desktop targets: macOS, Windows and Linux (x64 and ARM64); native GUI/RTL acceptance on every architecture remains unverified.
- إضافة 437 مفتاحاً و96 صيغة جمع، وتحديث 19 نصاً؛ مجموع المدخلات 28,628 وتغطية المفاتيح المتاحة 100% في المصدرين المفحوصين. لم تُعتمد جميع الواجهات بصرياً.

### Repository documentation | توثيق المستودع

- Documented verified catalogue counts, supported desktop platforms and architectures.
- Expanded the community to welcome useful plugin proposals, contributor recognition, and bilingual feedback.
- Added publisher contact and clarified independence from Orca.
- No change to the published v0.1.2 tag, catalogue, or manifest.

## v0.1.2

- DXBMARK navy and orange marketplace cover with real Arabic interface captures.
- Three privacy-cropped gallery images and preserved original launch artwork and AR icon.
- Bilingual English and Arabic documentation, installation and third-party notices.
- No changes to the Arabic catalogue or access permissions.
- Audit of tagged catalogue: 28,095 non-empty entries, including 25,855 source keys and 2,240 extra Arabic plural forms for 560 families. English baseline: 28,756 keys, 2,898 protected, 25,858 eligible; 99.99% rounded key coverage (three omitted because subsequently protected). This is not a word count or full UI certification.
- تدقيق الحزمة: 28,095 مدخلاً، منها 25,855 مفتاحاً مطابقاً للمصدر و2,240 صيغة جمع إضافية. التغطية المرجعية للمفاتيح المتاحة 99.99% بالتقريب، وليست نسبة اعتماد بصري.

## v0.1.1

- Bilingual marketplace artwork and AR icon with UAE flag.
- Three additional host-protected strings excluded.

## v0.1.0

- Initial community Arabic language pack.
