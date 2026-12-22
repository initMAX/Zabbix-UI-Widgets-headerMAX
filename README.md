<div align="center">

<h1>headerMAX</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>A styled text &amp; HTML panel for Zabbix dashboards.</strong><br>
Turn a wall of widgets into a clear control room - section headers, status notes and linked buttons, with full control over font, colour and alignment.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 2.9.11">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/free.svg" alt="FREE AGPLv3">
<img src="./.readme/badge/pro.svg" alt="PRO commercial">
<img src="./.readme/badge/gpg.svg" alt="GPG signed">
</p>

<p>
<a href="#-what-you-can-build"><strong>Features</strong></a> &nbsp;·&nbsp;
<a href="#-examples"><strong>Examples</strong></a> &nbsp;·&nbsp;
<a href="#-install"><strong>Install</strong></a> &nbsp;·&nbsp;
<a href="#-free-vs-pro"><strong>FREE vs PRO</strong></a> &nbsp;·&nbsp;
<a href="https://portal.initmax.com"><strong>Portal</strong></a> &nbsp;·&nbsp;
<a href="https://www.initmax.com/wiki/headermax/"><strong>Docs</strong></a>
</p>

<br>

<img src="./.readme/screen/01-overview.png" width="880" alt="headerMAX panels on a Zabbix dashboard">

</div>

---

## Why headerMAX

A Zabbix dashboard is a grid of widgets with no narrative. **headerMAX** gives it both structure and voice: drop a readable, styled headline, an on-call note, a status banner or a linked button exactly where it belongs - and it renders **live**, on the dashboard, instantly.

## What you can build

<table>
<tr>
<td width="50%" valign="top">

**Section headers**
Group widgets under bold, coloured titles so operators read the board at a glance.

</td>
<td width="50%" valign="top">

**Notes &amp; runbooks**
Pin on-call instructions or context right where the data is.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Linked buttons**
Jump to a runbook, ticket or another dashboard in one click.

</td>
<td width="50%" valign="top">

**Status banners**
Colour-coded state at the top of the board - green / amber / red.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**One-click Examples**
Ready-made presets - KPI tiles, single stat, gauge bar, throughput.

</td>
<td width="50%" valign="top">

**Live data in text** &nbsp;<sub>PRO</sub>
Inline Zabbix expression macros - `{?last(/Host/system.cpu.load)}` - rendered live.

</td>
</tr>
</table>

## Examples

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/02-kpi.png" alt="KPI header"><br><small><b>KPI header</b> - bold metrics as a banner</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/03-stat.png" alt="Stat callout"><br><small><b>Stat callout</b> - one number, big and clear</small></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/04-gauge.png" alt="Gauge label"><br><small><b>Gauge label</b> - context above a gauge</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/05-throughput.png" alt="Throughput"><br><small><b>Throughput</b> - inbound / outbound at a glance</small></td>
</tr>
</table>

## Configuration

Everything lives in one familiar widget form - pick **text or HTML** and choose font, size, colours and alignment. Nothing is hidden in FREE: every PRO-only control - the one-click Example presets, the **Generate with AI** button and each PRO field - stays visible inline, greyed out with a padlock whose tooltip explains it and links to the upgrade.

<div align="center">
<img src="./.readme/screen/06-settings.png" width="440" alt="headerMAX configuration panel">
</div>

## Generate the panel with AI (PRO)

Under the Content box there is a **Generate with AI** row. Describe what the panel should show - "CPU utilisation of Zabbix server as a gauge" - and the answer streams into a preview with a live rendering of the panel underneath it. Nothing touches the Content field until you press **Use this content**; **Regenerate** asks what should be different and hands the answer back to the model as the starting point.

You can attach a **layout image** - pick a file, paste a screenshot, or drop one on the panel - and the model follows its arrangement and colours. The numbers still come from your own Zabbix data: every live value is an expression macro, never something read off the picture.

<div align="center">
<img src="./.readme/screen/07-ai-generate.png" width="620" alt="Generating a panel with AI - instruction, preview and the rendered result">
</div>

The provider (OpenAI, Anthropic, Gemini or any OpenAI-compatible endpoint), its model, tuning, an optional MCP server and a connection test live in **Administration → AI General → headerMAX** - the same shared section the other initMAX AI products use. FREE sees that page too, padlocked: it says what PRO configures there rather than answering the menu row with an error.

Changing the model keeps the saved API key. While editing, switching between providers and back restores each provider's entered key without copying it to another provider. Settings are saved only when you press **Update**; switching to another hosted provider requires its own key. The page displays the installed FREE or PRO edition above the settings.

<div align="center">
<img src="./.readme/screen/08-ai-settings.png" width="620" alt="Administration - AI General - headerMAX">
</div>

## Install

Both **FREE** and **PRO** ship as **GPG-signed `deb` / `rpm` packages** for native installations and **RSA-signed Alpine `apk` packages** for Docker frontends, from the initMAX repository. Use `apt` / `dnf` / `zypper` for native installation and updates. Same flow for both editions; PRO just adds your personal repo token.

Running the Zabbix frontend in Docker? The **Docker** tab of the Portal installer prepares the Dockerfile block and build command for your edition. Alpine APK is the recommended method; DEB/RPM are also available for matching base images, or use a manual ZIP installation in a persistent volume. For package updates, rebuild your frontend image and recreate the container.

### Easiest way - the guided installer on the Portal

Open the product page, pick your **OS** and **edition**, and copy the ready-made command. FREE is fully public (no login); PRO fills in your token once you sign in. There's a feedback box right there too.

<div align="center">
<a href="https://portal.initmax.com/catalog/zabbix-headermax#how-to-install"><img src="./.readme/screen/portal-installer.png" width="100%" alt="Guided installer on the initMAX Portal - click to open"></a>
</div>

<p align="center"><a href="https://portal.initmax.com/catalog/zabbix-headermax#how-to-install"><strong>→ Open the installer on the Portal</strong></a></p>

Prefer a plain archive? Every release also ships as a **ZIP** - FREE [straight from the repo](https://repo.initmax.com/zabbix/free/zip/headermax/), PRO with your repo token - handy for offline or manual installs.

Then enable it in **Administration → General → Modules**. Done.

## FREE vs PRO

| Feature                                                  |  FREE  |  PRO   |
| -------------------------------------------------------- | :----: | :----: |
| Localised into all 27 Zabbix display languages           |   ✅   |   ✅   |
| High availability ready                                  |   ✅   |   ✅   |
| Multi-line styled text                                   |   ✅   |   ✅   |
| 14 font families (incl. bundled Rubik), size &amp; colour    |   ✅   |   ✅   |
| Bold / italic / underline                                |   ✅   |   ✅   |
| Background colour                                        |   ✅   |   ✅   |
| Horizontal alignment                                     |   ✅   |   ✅   |
| Upgrade-safe field schema (Zabbix 6.x → 7.x)             |   ✅   |   ✅   |
| One-click Examples (KPI · stat · gauge · throughput)     |   ❌   |   ✅   |
| **Generate the panel content with AI** (OpenAI · Anthropic · Gemini · custom endpoint) |   ❌   |   ✅   |
| **Streamed answer with accept / discard** - the Content field is never overwritten unasked |   ❌   |   ✅   |
| **Administration → AI General → headerMAX** (provider, model, tuning, connection test) |   ❌   |   ✅   |
| **HTML content in the panel**                            |   ❌   |   ✅   |
| **Live Zabbix expression macros** `{?last(/Host/key)}`   |   ❌   |   ✅   |
| **Vertical alignment**                                   |   ❌   |   ✅   |
| **Padding control**                                      |   ❌   |   ✅   |
| **Transparent / borderless panel**                       |   ❌   |   ✅   |
| Licence                                                  | AGPLv3 | [Commercial](./LICENSE-PRO.md) |

## Supported AI models

<!-- AI-MODELS:START - generated by check-ai-backends.py, do not edit -->

Choose a provider in the product settings, then one of the models below. _Custom_ accepts any OpenAI-compatible endpoint (you supply the model name)._

- **OpenAI**: GPT-6.3 Astra, GPT-6.3 Astra-healthcare, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.2 Astra-healthcare, GPT-6.2 Sol-healthcare, GPT-6.1 Sol, GPT-6.1 Terra, GPT-6.1 Sol-healthcare, GPT-6.1 Terra-healthcare, GPT-6 Astra, GPT-6 Luna, GPT-6 Sol, GPT-6 Astra-healthcare, GPT-6 Luna-healthcare, GPT-5.6 Luna, GPT-5.6 Sol, GPT-5.6 Terra, GPT-5.5, GPT-5.5 Pro, GPT-5.4, GPT-5.4 Mini, GPT-5.4 Nano, GPT-5.4 Pro
- **Gemini**: Gemini Flash (latest), Gemini Pro (latest), Gemini Flash Lite (latest), Gemini 4 Argon, Gemini 4 Carbon, Gemini 4 Hydrogen, Gemini 4 Neon, Gemini 4 Helium, Gemini 3.8 Flash, Gemini 3.7 Flash, Gemini 3.6 Flash, Gemini 3.5 Flash, Gemini 3.5 Flash Lite, Gemini 3.1 Flash Lite, Gemini 3 Flash, Gemini 2.5 Pro, Gemini Nano Banana 2.1, Gemini Decision 1, Gemini Nano Banana 3, Gemini Decision 2, Gemini Helium
- **Claude (Anthropic)**: Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.2, Claude Fable 5.1, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.8, Claude Sonnet 4.6, Claude Haiku 4.5
- **Custom**: any OpenAI-compatible endpoint
<!-- AI-MODELS:END -->

## Requirements

|              |                                                              |
| ------------ | ------------------------------------------------------------ |
| **Zabbix**   | 6.0 · 6.2 · 6.4 · 7.0 · 7.2 · 7.4 · 8.0 - one package covers all |
| **PHP**      | 7.4 or newer                                                 |
| **OS**       | Debian/Ubuntu · RHEL/Rocky/Alma/Oracle/Amazon · SUSE; Alpine APK for Docker frontends |
| **Editions** | FREE (public repo) · PRO (token-gated repo)                  |
| **Languages** | All 27 Zabbix display languages - the widget follows each user's own language setting |
| **High availability** | Ready. No server-side component and no local state; install it on every frontend node of an HA cluster and any node can serve it |

## Support &amp; links

- **[Documentation / Wiki](https://www.initmax.com/wiki/headermax/)**
- **[Product page](https://www.initmax.com/product/headermax/)**
- **[Portal](https://portal.initmax.com)** - downloads, tokens, support tickets
- **Source code (FREE, AGPLv3)** - included in every package and published as a [source archive](https://repo.initmax.com/zabbix/free/zip/headermax/) on repo.initmax.com
- **[support@initmax.com](mailto:support@initmax.com)**

---

<div align="center">
<sub>FREE: <a href="https://www.gnu.org/licenses/agpl-3.0.html">AGPLv3</a> &nbsp;·&nbsp; PRO: <a href="./LICENSE-PRO.md">commercial</a> &nbsp;·&nbsp; © 2021-2026 initMAX s.r.o.</sub>
</div>
