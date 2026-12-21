Open-source contributions made from this account. Every line links to the public record.

### Security advisories, credited as reporter

| Project | Issue | Severity | Advisory |
| --- | --- | --- | --- |
| [Hono](https://github.com/honojs/hono) | `mount()` could forward a path that bypasses middleware scoped inside the mount prefix | Moderate, CVE-2026-126357 | [GHSA-4m76-xfj5-7975](https://github.com/advisories/GHSA-4m76-xfj5-7975) |
| [fastify](https://github.com/fastify/fastify) | Header validation bypass through case-sensitive `propertyNames` | Low, CVE-2026-107832 | [GHSA-389g-gv7q-r4x8](https://github.com/advisories/GHSA-389g-gv7q-r4x8) |
| [YesWiki](https://github.com/YesWiki/yeswiki) | The Bazar `voir_fiche` view showed read-restricted entries to anonymous users | High, CVSS 7.5 | [GHSA-v7x8-272j-56p6](https://github.com/YesWiki/yeswiki/security/advisories/GHSA-v7x8-272j-56p6) |
| [YesWiki](https://github.com/YesWiki/yeswiki) | Reflected XSS in the same view through the `id_fiche` parameter | Moderate, CVSS 6.1 | [GHSA-cm94-jvq7-gx6x](https://github.com/YesWiki/yeswiki/security/advisories/GHSA-cm94-jvq7-gx6x) |
| [MQTT.js](https://github.com/mqttjs/MQTT.js) | An MQTT 5 CONNACK with a repeated or cut-short Server Keep Alive threw out of the packet handler and ended the Node.js process | High, CVSS 8.7 (v4) | [GHSA-8x5f-r7g6-h43w](https://github.com/mqttjs/MQTT.js/security/advisories/GHSA-8x5f-r7g6-h43w) |
| [TastyIgniter](https://github.com/tastyigniter/TastyIgniter) | Static page content was compiled as a Blade template when its cleaned HTML was empty, so staff allowed only to manage static pages could run PHP on the server | High, CVSS 7.2 | [GHSA-ph2r-c39q-gpc6](https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-ph2r-c39q-gpc6) |
| [sanitize-html](https://github.com/apostrophecms/apostrophe) | A backslash in a protocol-relative `src` such as `//evil.example\@www.youtube.com/embed/x` passed the iframe and script host allow-lists, although browsers resolve it to `evil.example`. Credited with two other reporters | Moderate, CVSS 4.7 | [GHSA-2pw5-vc84-pwrf](https://github.com/apostrophecms/apostrophe/security/advisories/GHSA-2pw5-vc84-pwrf) |
| [Starlette](https://github.com/Kludex/starlette) | The multipart form parser decoded fields with a codec named by the client in the request's `charset` parameter, so `charset=punycode` let one request block the event loop for seconds to minutes. Credited with six other reporters | High, CVSS 7.5, CVE-2026-155725 | [GHSA-g2cf-gvmv-xqv6](https://github.com/Kludex/starlette/security/advisories/GHSA-g2cf-gvmv-xqv6) |
| [FreeScout](https://github.com/freescout-help-desk/freescout) | An incoming e-mail could inject arbitrary attributes into a link in the conversation view, because the step that adds `target="_blank"` also rewrote an `href=` written inside the link's `title` | Moderate, CVSS 6.1 | [GHSA-q4m2-5wx9-mjw3](https://github.com/freescout-help-desk/freescout/security/advisories/GHSA-q4m2-5wx9-mjw3) |

The Hono, fastify and MQTT.js advisories credit several reporters. On the MQTT.js one, others reported the repeated property first; the report from this account added the cut-short variant.

### Other reports

- [spatie/browsershot](https://github.com/spatie/browsershot): URLs with a single-letter scheme such as `c://` were accepted, and Chrome on Windows treats those as a drive letter. The maintainer fixed it in [#997](https://github.com/spatie/browsershot/pull/997) and credited the report in the [5.5.3 release notes](https://github.com/spatie/browsershot/releases/tag/5.5.3).
- [openai/codex](https://github.com/openai/codex) — On a Windows laptop, Skydive failed to connect using the RTX 3070. Selecting the integrated AMD GPU for Skydive’s app ID restored the connection in [tests with two NVIDIA driver versions](https://github.com/openai/codex/issues/69354#issuecomment-7866311007). A [community guide](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/blob/140bc17cb42770011c0013d38e8660e962dc48a6/README.md#L241-L249) cites these results alongside tests on Intel graphics and thanks both contributors.

### Merged security fixes

| Project | Fix | Pull request |
| --- | --- | --- |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Apply the data-limit scope to backend import, as edit and delete already do, so records outside an administrator's scope cannot be overwritten | [#91](https://github.com/fastadminnet/fastadmin/pull/91) |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Regenerate the session ID after administrator authentication | [#88](https://github.com/fastadminnet/fastadmin/pull/88) |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Stop delegated administrators from changing which record an update writes to by sending primary-key fields | [#87](https://github.com/fastadminnet/fastadmin/pull/87) |
| [FastAdmin](https://github.com/fastadminnet/fastadmin) | Escape attachment fields where they are rendered, to stop the stored XSS tracked as CVE-2024-7453 (that CVE was reported by someone else) | [#86](https://github.com/fastadminnet/fastadmin/pull/86) |

### Merged bug fixes

| Project | Fix | Pull request |
| --- | --- | --- |
| [Carbon](https://github.com/CarbonPHP/carbon) | Unserializing a `CarbonPeriodImmutable` no longer loses its options, which dropped the last date of a period with an end date | [#180](https://github.com/CarbonPHP/carbon/pull/180) |
| [django-import-export](https://github.com/django-import-export/django-import-export) | `ManyToManyWidget` no longer treats a numeric `0` in an import cell as empty, which cleared the relation; it is now looked up like any other value | [#2238](https://github.com/django-import-export/django-import-export/pull/2238) |
| [Symfony](https://github.com/symfony/symfony) | ObjectMapper: a source object that references itself no longer gets the target being built when that property maps to another class, which threw a `TypeError` (the 8.1 check, backported to 7.4) | [#69368](https://github.com/symfony/symfony/pull/69368) |
| [PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet) | `TYPE()` no longer reports text that starts with `#` but is not an error value as an error | [#5172](https://github.com/PHPOffice/PhpSpreadsheet/pull/5172) |
| [league/csv](https://github.com/thephpleague/csv) | Apply the header to the record read by the inferred positional methods | [#633](https://github.com/thephpleague/csv/pull/633) |
| [Backpack CRUD](https://github.com/Laravel-Backpack/CRUD) | List widgets no longer appear before the page heading | [#6108](https://github.com/Laravel-Backpack/CRUD/pull/6108) |
| [EasyAdminBundle](https://github.com/EasyCorp/EasyAdminBundle) | Fix CSP styling for file type icons | [#7972](https://github.com/EasyCorp/EasyAdminBundle/pull/7972) |
| [Orchid](https://github.com/orchidsoftware/platform) | Restore the route action after screen implicit binding | [#3276](https://github.com/orchidsoftware/platform/pull/3276) |

### Reviews

- [symfony/symfony #69301](https://github.com/symfony/symfony/pull/69301#pullrequestreview-6312406553): tested a Mime bug fix locally and reported one behavior change, with a suggested correction.

### Notes

- For scale, downloads in the 30 days to 2026-12-11: hono 501 million and fastify 104 million on npm; PhpSpreadsheet 20 million and league/csv 13 million on Packagist.
- Last updated 2026-12-21.
