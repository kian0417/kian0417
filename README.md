I contribute bug fixes, regression tests, and security reports to open-source projects, mostly in PHP, JavaScript, and Python.

### Security advisories

<table>
  <thead>
    <tr>
      <th align="left" width="22%">Project</th>
      <th align="left" width="720">Security advisory</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/honojs/hono">Hono</a></strong><br>Moderate</td>
      <td>Requests could bypass middleware under a mounted route.<br><a href="https://github.com/advisories/GHSA-4m76-xfj5-7975">CVE-2026-126357</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/fastify/fastify">Fastify</a></strong><br>Low</td>
      <td>Header casing could bypass <code>propertyNames</code> checks.<br><a href="https://github.com/advisories/GHSA-389g-gv7q-r4x8">CVE-2026-107832</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/YesWiki/yeswiki">YesWiki</a></strong><br>High</td>
      <td>Anonymous visitors could read restricted Bazar entries.<br><a href="https://github.com/YesWiki/yeswiki/security/advisories/GHSA-v7x8-272j-56p6">GHSA-v7x8-272j-56p6</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/YesWiki/yeswiki">YesWiki</a></strong><br>Moderate</td>
      <td>Reflected XSS in the Bazar entry view.<br><a href="https://github.com/YesWiki/yeswiki/security/advisories/GHSA-cm94-jvq7-gx6x">GHSA-cm94-jvq7-gx6x</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/mqttjs/MQTT.js">MQTT.js</a></strong><br>High</td>
      <td>Invalid Server Keep Alive data could crash the MQTT 5 client.<br><a href="https://github.com/mqttjs/MQTT.js/security/advisories/GHSA-8x5f-r7g6-h43w">GHSA-8x5f-r7g6-h43w</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/tastyigniter/TastyIgniter">Tasty<wbr>Igniter</a></strong><br>High</td>
      <td>Static page editors could run PHP on the server.<br><a href="https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-ph2r-c39q-gpc6">GHSA-ph2r-c39q-gpc6</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/apostrophecms/apostrophe">sanitize-html</a></strong><br>Moderate</td>
      <td>Iframe and script URLs could bypass host restrictions.<br><a href="https://github.com/apostrophecms/apostrophe/security/advisories/GHSA-2pw5-vc84-pwrf">GHSA-2pw5-vc84-pwrf</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/Kludex/starlette">Starlette</a></strong><br>High</td>
      <td>Decoding multipart form fields could block the event loop.<br><a href="https://github.com/Kludex/starlette/security/advisories/GHSA-g2cf-gvmv-xqv6">CVE-2026-155725</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/freescout-help-desk/freescout">FreeScout</a></strong><br>Moderate</td>
      <td>Incoming email could inject HTML attributes into links.<br><a href="https://github.com/freescout-help-desk/freescout/security/advisories/GHSA-q4m2-5wx9-mjw3">GHSA-q4m2-5wx9-mjw3</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/phpseclib/phpseclib">phpseclib</a></strong><br>Moderate</td>
      <td>Certificate validation could refetch an issuer URL without limit.<br><a href="https://github.com/phpseclib/phpseclib/security/advisories/GHSA-jqgg-pv58-7mjm">GHSA-jqgg-pv58-7mjm</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/electerm/electerm">electerm</a></strong><br>High</td>
      <td>Crafted remote file names could run commands on Windows.<br><a href="https://github.com/electerm/electerm/security/advisories/GHSA-pxv8-x75f-rf9r">GHSA-pxv8-x75f-rf9r</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/thephpleague/commonmark">league/commonmark</a></strong><br>Moderate</td>
      <td>Small Markdown documents could exhaust PHP’s memory limit.<br><a href="https://github.com/thephpleague/commonmark/security/advisories/GHSA-3jp3-hwvj-8g9p">GHSA-3jp3-hwvj-8g9p</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/langroid/langroid">langroid</a></strong><br>High</td>
      <td>Model-written pandas expressions could write files and run code.<br><a href="https://github.com/langroid/langroid/security/advisories/GHSA-r38g-q48g-gcwr">GHSA-r38g-q48g-gcwr</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/jhuckaby/Cronicle">Cronicle</a></strong><br>High</td>
      <td>Stored XSS on the job details page through table filters.<br><a href="https://github.com/jhuckaby/Cronicle/security/advisories/GHSA-f4m8-9w4j-343p">GHSA-f4m8-9w4j-343p</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/ellite/Wallos">Wallos</a></strong><br>Moderate</td>
      <td>A stolen session could change the email and take over the account.<br><a href="https://github.com/ellite/Wallos/security/advisories/GHSA-8c82-96r6-c3p4">GHSA-8c82-96r6-c3p4</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/langroid/langroid">langroid</a></strong><br>High</td>
      <td>The first fix for unsafe pandas expressions could be bypassed.<br><a href="https://github.com/langroid/langroid/security/advisories/GHSA-8rx2-q5mm-83f6">GHSA-8rx2-q5mm-83f6</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/ronf/asyncssh">AsyncSSH</a></strong><br>High</td>
      <td>Long symlink paths could escape an SFTP chroot or download directory.<br><a href="https://github.com/ronf/asyncssh/security/advisories/GHSA-4h7v-887r-q36m">GHSA-4h7v-887r-q36m</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/MagicMirrorOrg/MagicMirror">MagicMirror</a></strong><br>Moderate</td>
      <td>Path variants could bypass the block on raw config files.<br><a href="https://github.com/MagicMirrorOrg/MagicMirror/security/advisories/GHSA-xf87-5rh3-8wj9">GHSA-xf87-5rh3-8wj9</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/sdkman/sdkman-cli">SDKMAN!</a></strong><br>High</td>
      <td>Untrusted projects could run code through <code>.sdkmanrc</code> versions (one of six reporters).<br><a href="https://github.com/sdkman/sdkman-cli/security/advisories/GHSA-q78g-4225-w34f">GHSA-q78g-4225-w34f</a></td>
    </tr>
  </tbody>
</table>

I’m one of several reporters on the Hono, Fastify, MQTT.js, sanitize-html, and Starlette advisories. For MQTT.js, I reported the truncated property. Others had already reported the duplicate.

### Merged security fixes

<table>
  <thead>
    <tr>
      <th align="left" width="22%">Project</th>
      <th align="left" width="720">Fix</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/fastadminnet/fastadmin">FastAdmin</a></strong><br><a href="https://github.com/fastadminnet/fastadmin/pull/91">#91</a></td>
      <td>Restricted imports to records within the administrator’s scope.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/fastadminnet/fastadmin">FastAdmin</a></strong><br><a href="https://github.com/fastadminnet/fastadmin/pull/88">#88</a></td>
      <td>Regenerated the session ID on administrator login.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/fastadminnet/fastadmin">FastAdmin</a></strong><br><a href="https://github.com/fastadminnet/fastadmin/pull/87">#87</a></td>
      <td>Prevented delegated administrators from changing the target record during an update.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/fastadminnet/fastadmin">FastAdmin</a></strong><br><a href="https://github.com/fastadminnet/fastadmin/pull/86">#86</a></td>
      <td>Escaped attachment fields to fix stored XSS<br>(CVE-2024-7453, reported by another researcher).</td>
    </tr>
  </tbody>
</table>

### Merged bug fixes

<table>
  <thead>
    <tr>
      <th align="left" width="22%">Project</th>
      <th align="left" width="720">Fix</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/CarbonPHP/carbon">Carbon</a></strong><br><a href="https://github.com/CarbonPHP/carbon/pull/180">#180</a></td>
      <td>Preserved the final date when deserializing an immutable period.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/django-import-export/django-import-export">django-import-export</a></strong><br><a href="https://github.com/django-import-export/django-import-export/pull/2238">#2238</a></td>
      <td>Treated <code>0</code> as a valid value when importing many-to-many relationships.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/symfony/symfony">Symfony</a></strong><br><a href="https://github.com/symfony/symfony/pull/70282">#70282</a></td>
      <td>Made the Messenger Redis transport claim abandoned messages that were stuck behind messages still being handled.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/symfony/symfony">Symfony</a></strong><br><a href="https://github.com/symfony/symfony/pull/69368">#69368</a></td>
      <td>Backported an ObjectMapper fix to 7.4 for self-references that map to a different class.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/PHPOffice/PhpSpreadsheet">Php<wbr>Spreadsheet</a></strong><br><a href="https://github.com/PHPOffice/PhpSpreadsheet/pull/5172">#5172</a></td>
      <td>Fixed <code>TYPE()</code> so it recognizes strings like <code>#hello</code> as text.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/thephpleague/csv">league/csv</a></strong><br><a href="https://github.com/thephpleague/csv/pull/633">#633</a></td>
      <td>Applied custom headers when reading the first, last, or nth record with type inference.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/Laravel-Backpack/CRUD">Backpack CRUD</a></strong><br><a href="https://github.com/Laravel-Backpack/CRUD/pull/6108">#6108</a></td>
      <td>Restored the page heading above list widgets.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/EasyCorp/EasyAdminBundle">EasyAdmin<wbr>Bundle</a></strong><br><a href="https://github.com/EasyCorp/EasyAdminBundle/pull/7972">#7972</a></td>
      <td>Moved file icon styles into the stylesheet to support strict CSP rules.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/orchidsoftware/platform">Orchid</a></strong><br><a href="https://github.com/orchidsoftware/platform/pull/3276">#3276</a></td>
      <td>Restored the original route action even when implicit binding throws an exception.</td>
    </tr>
  </tbody>
</table>

### Code reviews

While [reviewing Symfony’s Mime fix in #69301](https://github.com/symfony/symfony/pull/69301#pullrequestreview-6312406553), I found that the patch dropped backslashes from display names such as `ACME\Sales`. The author [applied my suggestion and added regression tests](https://github.com/symfony/symfony/pull/69301#issuecomment-7650610267).

### Other reports

- [Browsershot](https://github.com/spatie/browsershot) accepted URLs that Chrome on Windows treated as local drive paths. The maintainer fixed this in [#997](https://github.com/spatie/browsershot/pull/997) and credited the report in the [5.5.3 release notes](https://github.com/spatie/browsershot/releases/tag/5.5.3).
- On my Windows laptop, Skydive failed to connect on the RTX 3070 with two different drivers. Setting its app ID to use integrated AMD graphics restored the connection. I shared the [test results](https://github.com/openai/codex/issues/69354#issuecomment-7866311007) in [openai/codex](https://github.com/openai/codex).
