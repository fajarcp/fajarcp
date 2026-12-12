<h1 align="center">Hi, I'm Fajar C P 👋</h1>

<p align="center">
  <a href="https://github.com/fajarcp">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3500&pause=800&color=A78BFA&center=true&vCenter=true&width=640&lines=.NET+Software+Engineer;C%23+%C2%B7+ASP.NET+Web+API+%C2%B7+SQL+Server;ERP%2C+POS+%26+Retail+Systems;Flutter+apps+on+.NET+backends" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/fajarcp"><img src="https://img.shields.io/badge/LinkedIn-fajarcp-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:fajarfaju82@gmail.com"><img src="https://img.shields.io/badge/Email-fajarfaju82%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://fajarcp.fcpdeveloperstudio.workers.dev"><img src="https://img.shields.io/badge/Portfolio-fajarcp-A78BFA?style=for-the-badge&logo=cloudflare&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Status-Open_to_.NET_roles-2EA043?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=fajarcp&label=Profile%20Views&color=A78BFA&style=flat" />
</p>

---

## 🧠 About Me

I'm a **.NET software engineer with ~5 years of experience** building business software that runs real stores, warehouses and sales teams.

- ⚙️ **2.5 years at Al Hadaba International (UAE)**: shipped 10+ ERP, POS and retail solutions for pharmacy, café and fashion businesses
- 🔌 Built **ASP.NET Web APIs & WCF services** with 20+ integrations, and tuned **SQL Server** for high-volume billing and inventory
- 🖨️ Integrated real hardware: weighing scales, receipt/label printers, barcode scanners, biometric attendance devices
- 📱 Shipped **12 Flutter apps** to the App Store and Google Play, most running on .NET backends I built
- 📦 Published **18 open-source packages** on NuGet, npm, PyPI, pub.dev and Docker Hub
- 🏗️ Going deep on **modern .NET**: microservices, messaging, caching and CI/CD
- 🔐 **CEH certified**: I care about security from the first line
- 📍 Kerala, India · open to India, UAE and remote · **immediate joiner**

---

## 📦 Open Source

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📄 Fajfield Reports</h3>
      <p><b>RDLC-style PDF reports, without Windows.</b> Render invoices, statements and multi-page reports from <code>.fjt</code> templates to real-text PDF: tables continue across pages, with groups, subtotals and page x of y. Use it from .NET, Node, Python or Dart through a self-hosted report server.</p>

```bash
dotnet add package Fajfield.Reports
```

<a href="https://www.nuget.org/packages/Fajfield.Reports"><img src="https://img.shields.io/nuget/v/Fajfield.Reports?label=NuGet&logo=nuget&style=flat-square" /></a>
<a href="https://www.npmjs.com/package/@fajfield/reports"><img src="https://img.shields.io/npm/v/@fajfield/reports?label=npm&logo=npm&style=flat-square" /></a>
<a href="https://pypi.org/project/fajfield-reports/"><img src="https://img.shields.io/pypi/v/fajfield-reports?label=PyPI&logo=pypi&logoColor=white&style=flat-square" /></a>
<a href="https://pub.dev/packages/fajfield_reports"><img src="https://img.shields.io/pub/v/fajfield_reports?label=pub.dev&logo=dart&style=flat-square" /></a>
<a href="https://hub.docker.com/r/fajfield/reports-server"><img src="https://img.shields.io/badge/Docker-reports--server-2496ED?logo=docker&logoColor=white&style=flat-square" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 Fajfield E-Invoice</h3>
      <p><b>UAE e-invoicing SDK.</b> Build, validate and read UAE e-invoices (Peppol PINT AE, UBL 2.1) with plain-language errors, VAT calculation and zero dependencies.</p>

```bash
dotnet add package Fajfield.EInvoice
```

<a href="https://www.nuget.org/packages/Fajfield.EInvoice"><img src="https://img.shields.io/nuget/v/Fajfield.EInvoice?label=NuGet&logo=nuget&style=flat-square" /></a>
<a href="https://www.npmjs.com/package/@fajfield/einvoice"><img src="https://img.shields.io/npm/v/@fajfield/einvoice?label=npm&logo=npm&style=flat-square" /></a>
<a href="https://pypi.org/project/fajfield-einvoice/"><img src="https://img.shields.io/pypi/v/fajfield-einvoice?label=PyPI&logo=pypi&logoColor=white&style=flat-square" /></a>
<a href="https://pub.dev/packages/fajfield_einvoice"><img src="https://img.shields.io/pub/v/fajfield_einvoice?label=pub.dev&logo=dart&style=flat-square" /></a>
    </td>
  </tr>
</table>

**Flutter packages:** [`offline_retry_interceptor`](https://pub.dev/packages/offline_retry_interceptor) (queues failed Dio requests in SQLite and retries when back online) · [`aero_mvvm`](https://pub.dev/packages/aero_mvvm) (zero-dependency MVVM) · [`fajfield_print`](https://pub.dev/packages/fajfield_print) · [`fajfield_print_flutter`](https://pub.dev/packages/fajfield_print_flutter) · [`fajfield_reports_flutter`](https://pub.dev/packages/fajfield_reports_flutter)

**AI commerce:** [`openhaat`](https://www.npmjs.com/package/openhaat) · [`@openhaat/core`](https://www.npmjs.com/package/@openhaat/core) · [`@openhaat/mcp`](https://www.npmjs.com/package/@openhaat/mcp)

---

## 🏗️ Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛒 NexCommerce</h3>
      <p>Event-driven e-commerce backend in <b>.NET 8</b>: 7 Docker services behind a <b>YARP</b> API gateway, <b>RabbitMQ + MassTransit</b> messaging, <b>Redis</b> caching, <b>CQRS</b> with EF Core (writes) and Dapper (reads), and GitHub Actions CI.</p>
      <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
      <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
      <br/><a href="https://github.com/fajarcp/NextCommerce"><b>→ View repo</b></a>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 RetailX ERP &amp; POS</h3>
      <p>Commercial POS and ERP desktop suite in <b>C# WinForms + SQL Server</b> used by retail, pharmacy, café and fashion businesses in the UAE: billing, inventory, reporting, licensing, plus hardware integration.</p>
      <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" />
      <img src="https://img.shields.io/badge/WinForms-5C2D91?style=flat-square&logo=dotnet&logoColor=white" />
      <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
      <img src="https://img.shields.io/badge/DevExpress-FF7200?style=flat-square" />
      <br/><sub>Built at Al Hadaba International · closed source</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 OpenHaat</h3>
      <p>Open-source toolkit that makes Indian merchants readable by AI shopping agents. It audits storefronts and converts Excel/CSV catalogs into UCP, ACP, schema.org and llms.txt, and ships as an <b>npx CLI</b> and an <b>MCP server</b>.</p>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
      <img src="https://img.shields.io/badge/MCP-Server-000000?style=flat-square" />
      <img src="https://img.shields.io/badge/npm-@openhaat%2Fmcp-CB3837?style=flat-square&logo=npm&logoColor=white" />
      <br/><a href="https://openhaat.dev"><b>→ openhaat.dev</b></a>
    </td>
    <td width="50%" valign="top">
      <h3>🏷️ Fajfield &amp; 💼 vazhi.online</h3>
      <p><b>Fajfield</b>: browser-first retail utilities (barcode/product label PDFs, receipt printing, JSON template engine), works offline.<br/>
      <b>vazhi.online</b>: India &amp; GCC job board on Cloudflare Workers/D1 with JobPosting SEO schema.</p>
      <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
      <img src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white" />
      <br/><a href="https://fajfield.com"><b>→ fajfield.com</b></a> · <a href="https://vazhi.online"><b>→ vazhi.online</b></a>
    </td>
  </tr>
</table>

---

## 📱 Live Apps (12 on the stores)

**Built at Al Hadaba International** (Flutter + ASP.NET Web API)

| App | What it does | Store |
|---|---|---|
| **RetailX Report** | Live sales KPIs and business reports for owners, from RetailX ERP | [![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/sa/app/retailx-report/id6504008914) [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.alhadabagroup.retailx_reports) |
| **RetailX VanSale** | Van sales: invoicing, orders, collections, offline sync | [![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/sa/app/retailx-vansale/id6504086576) |
| **Nujoom Marjan** | Loyalty app: points balance and rewards | [![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/sa/app/nujoom-marjan/id6755328454) [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.alhadabagroup.marjan) |
| **Malmart Noqat** | Loyalty app: earn and track reward points | [![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/sa/app/malmart-noqat/id6791969172) [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.alhadabagroup.malmart) |
| **Al Sadad Family** | Loyalty app for supermarket members | [![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/sa/app/al-sadad-family/id6756993384) [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.alhadabagroup.sadad) |
| **Food Zone Supermarket** | Loyalty app with OTP login and rewards | [![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/sa/app/food-zone-supermarket/id6742651918) [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.alhadabagroup.foodzone) |

<sub>Also built: price-checker kiosk apps and PDT (handheld scanner) apps, delivered to clients as APKs.</sub>

**My own apps** (FCP Developer Studio)

| App | What it does | Store |
|---|---|---|
| **Naadix** | Live FM/AM radio streaming, rated 5.0 | [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.fcpdeveloperstudio.naadix) |
| **PennyMatters** | Offline-first expense tracker with biometric lock | [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.fcpdeveloperstudio.pennymatters) |
| **AnonyMyst VPN** | Free VPN with 100+ servers | [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.fcpdeveloperstudio.vpnapp) |
| **MegaMall 3D** | Tycoon game: build and run a 6-floor mall | [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.fcpdeveloperstudio.megamall3d) |
| **Plywood Empire** | Idle tycoon: forest-to-factory plywood business | [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.fcpdeveloperstudio.plywoodempire) |
| **Toll Tycoon 3D** | Idle game: run a busy toll plaza | [![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.fcpdeveloperstudio.tolltycoon) |

**On the web:** [CoolTwin](https://qatar-proptech.vercel.app/) (3D digital-twin dashboard, pitch prototype) · [FajarViewer](https://fajarviewer.vercel.app/) (Windows media viewer with offline AI tools) · [Terrace Shootout](https://terrace-shootout.vercel.app/) (browser football game)

---

## ⚡ Tech Stack

**Backend & Architecture**<br/>
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET](https://img.shields.io/badge/ASP.NET_Web_API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![WCF](https://img.shields.io/badge/WCF-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-CQRS_%7C_EDA-6E40C9?style=for-the-badge)

**Data & Messaging**<br/>
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

**DevOps & Tools**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![IIS](https://img.shields.io/badge/IIS-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)

**Desktop & Mobile**<br/>
![WinForms](https://img.shields.io/badge/WinForms-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white)
![DevExpress](https://img.shields.io/badge/DevExpress-FF7200?style=for-the-badge)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

**Also**<br/>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![CEH](https://img.shields.io/badge/CEH-Certified-B71C1C?style=for-the-badge&logo=eccouncil&logoColor=white)

---

## 🔭 Currently Working On

- 🏗️ **.NET microservices & system design**: event-driven architecture, messaging, caching
- 🧪 **MockNode**: backend-as-a-service *(WIP)*
- 🤖 **AI Resume Engine**: AI integration on ASP.NET *(WIP)*
- 📱 Clean architecture for Flutter apps on .NET backends

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=fajarcp&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img height="165" src="https://streak-stats.demolab.com?user=fajarcp&theme=tokyonight&hide_border=true" />
</p>

---

<p align="center">
  <b>Looking for a .NET engineer who ships?</b><br/>
  <a href="https://fajarcp.fcpdeveloperstudio.workers.dev">See my portfolio</a> · <a href="https://www.linkedin.com/in/fajarcp">Let's talk on LinkedIn</a> · <a href="mailto:fajarfaju82@gmail.com">fajarfaju82@gmail.com</a>
</p>
