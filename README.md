I contribute bug fixes, regression tests, and security reports to open-source projects, mostly in PHP, JavaScript, and Python.

### Security advisories

| Project | Issue | Severity | Advisory |
| --- | --- | --- | --- |
| [Hono](https://github.com/honojs/hono) | Requests could bypass middleware under a mounted route | Moderate | [CVE-2026-126357](https://github.com/advisories/GHSA-4m76-xfj5-7975) |
| [Fastify](https://github.com/fastify/fastify) | Case-sensitive `propertyNames` checks could miss disallowed headers | Low | [CVE-2026-107832](https://github.com/advisories/GHSA-389g-gv7q-r4x8) |
| [YesWiki](https://github.com/YesWiki/yeswiki) | Anonymous visitors could read restricted Bazar entries | High | [GHSA-v7x8-272j-56p6](https://github.com/YesWiki/yeswiki/security/advisories/GHSA-v7x8-272j-56p6) |
| [YesWiki](https://github.com/YesWiki/yeswiki) | Reflected XSS in the Bazar entry view | Moderate | [GHSA-cm94-jvq7-gx6x](https://github.com/YesWiki/yeswiki/security/advisories/GHSA-cm94-jvq7-gx6x) |
| [MQTT.js](https://github.com/mqttjs/MQTT.js) | A duplicate or truncated Server Keep Alive property could crash the MQTT 5 client | High | [GHSA-8x5f-r7g6-h43w](https://github.com/mqttjs/MQTT.js/security/advisories/GHSA-8x5f-r7g6-h43w) |
| [TastyIgniter](https://github.com/tastyigniter/TastyIgniter) | Static page editors could run PHP on the server | High | [GHSA-ph2r-c39q-gpc6](https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-ph2r-c39q-gpc6) |
| [sanitize-html](https://github.com/apostrophecms/apostrophe) | URL parsing differences let iframe and script sources bypass host restrictions | Moderate | [GHSA-2pw5-vc84-pwrf](https://github.com/apostrophecms/apostrophe/security/advisories/GHSA-2pw5-vc84-pwrf) |
| [Starlette](https://github.com/Kludex/starlette) | Decoding multipart form fields could block the event loop | High | [CVE-2026-155725](https://github.com/Kludex/starlette/security/advisories/GHSA-g2cf-gvmv-xqv6) |
| [FreeScout](https://github.com/freescout-help-desk/freescout) | Incoming email could inject HTML attributes into links in the conversation view | Moderate | [GHSA-q4m2-5wx9-mjw3](https://github.com/freescout-help-desk/freescout/security/advisories/GHSA-q4m2-5wx9-mjw3) |

I’m one of several reporters on the Hono, Fastify, MQTT.js, sanitize-html, and Starlette advisories. For MQTT.js, I reported the truncated property. Others had already reported the duplicate.

### Merged security fixes

| Project | Fix | Pull request |
| --- | --- | --- |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Restricted imports to records within the administrator’s scope | [#91](https://github.com/fastadminnet/fastadmin/pull/91) |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Regenerated the session ID on administrator login | [#88](https://github.com/fastadminnet/fastadmin/pull/88) |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Prevented delegated administrators from changing the target record during an update | [#87](https://github.com/fastadminnet/fastadmin/pull/87) |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Escaped attachment fields to fix stored XSS (CVE-2024-7453, reported by another researcher) | [#86](https://github.com/fastadminnet/fastadmin/pull/86) |

### Merged bug fixes

| Project | Fix | Pull request |
| --- | --- | --- |
| [Carbon](https://github.com/CarbonPHP/carbon) | Preserved the final date when deserializing a `CarbonPeriodImmutable` | [#180](https://github.com/CarbonPHP/carbon/pull/180) |
| [django-import-export](https://github.com/django-import-export/django-import-export) | Treated `0` as a valid value when importing many-to-many relationships | [#2238](https://github.com/django-import-export/django-import-export/pull/2238) |
| [Symfony](https://github.com/symfony/symfony) | Backported an ObjectMapper fix to 7.4 for self-references that map to a different class | [#69368](https://github.com/symfony/symfony/pull/69368) |
| [PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet) | Fixed `TYPE()` so it recognizes strings like `#hello` as text | [#5172](https://github.com/PHPOffice/PhpSpreadsheet/pull/5172) |
| [league/csv](https://github.com/thephpleague/csv) | Applied custom headers when reading the first, last, or nth record with type inference | [#633](https://github.com/thephpleague/csv/pull/633) |
| [Backpack CRUD](https://github.com/Laravel-Backpack/CRUD) | Restored the page heading above list widgets | [#6108](https://github.com/Laravel-Backpack/CRUD/pull/6108) |
| [EasyAdminBundle](https://github.com/EasyCorp/EasyAdminBundle) | Moved file icon styles into the stylesheet to support strict CSP rules | [#7972](https://github.com/EasyCorp/EasyAdminBundle/pull/7972) |
| [Orchid](https://github.com/orchidsoftware/platform) | Restored the original route action even when implicit binding throws an exception | [#3276](https://github.com/orchidsoftware/platform/pull/3276) |

### Code reviews

While [reviewing Symfony’s Mime fix in #69301](https://github.com/symfony/symfony/pull/69301#pullrequestreview-6312406553), I found that the patch dropped backslashes from display names such as `ACME\Sales`. The author [applied my suggestion and added regression tests](https://github.com/symfony/symfony/pull/69301#issuecomment-7650610267).

### Other reports

- [Browsershot](https://github.com/spatie/browsershot) accepted URLs that Chrome on Windows treated as local drive paths. The maintainer fixed this in [#997](https://github.com/spatie/browsershot/pull/997) and credited the report in the [5.5.3 release notes](https://github.com/spatie/browsershot/releases/tag/5.5.3).
- On my Windows laptop, Skydive failed on the RTX 3070 with two different drivers. Setting its app ID to use integrated AMD graphics restored the connection. A [community guide](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/blob/140bc17cb42770011c0013d38e8660e962dc48a6/README.md#L241-L249) cites the [results](https://github.com/openai/codex/issues/69354#issuecomment-7866311007) I posted in [openai/codex](https://github.com/openai/codex).
