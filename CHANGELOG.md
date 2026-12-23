# Changelog

## v0.1.4

- Removed `settings.mcpServers.status.notChecked` ("Not checked yet"). Orca now protects MCP server status text, so it ignored this translation and the directory listed the pack with a note for the author. Orca already showed its own text there, so nothing visible changes.
- 28,627 non-empty catalogue entries. Zero protected strings against Orca main 1235a6c, checked with Orca's own protected-copy rules.
- No other catalogue, manifest or access changes.
- حذف نص حالة خادم MCP «لم يتم التحقق بعد» لأن Orca أصبح يحميه ويعرض نصه الخاص مكانه. لا تغيير ظاهر في الواجهة.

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
