<p align="center">
  <img src="assets/banner.jpg" alt="Marin_ [ Software Developer ]" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Ju4nMarin">
    <img src="https://readme-typing-svg.demolab.com?font=VT323&size=26&duration=2800&pause=900&color=3B82F6&center=true&vCenter=true&width=640&lines=%3E+Software+Developer+%40+AIATIC;%3E+Web+%C2%B7+Mobile+%C2%B7+Desktop;%3E+Angular+%C2%B7+Django+%C2%B7+Flutter+%C2%B7+C%2B%2B;%3E+Building+health+tech+from+Colombia" alt="Software Developer at AIATIC">
  </a>
</p>

## `> whoami`

```console
marin@dev:~$ whoami
Juan Guillermo Marín Córdoba · Software Developer at AIATIC · Colombia

marin@dev:~$ cat focus.txt
Health tech platforms: web portals, mobile apps and the APIs behind them.
Frontend first (Angular, Django templates, Flutter), comfortable across the stack.
Clean commits, tests in CI and documentation that the next engineer can use.
```

## `> ls ~/work`

### Whatoko Health · AIATIC

Health platform for chronic disease self-care and population monitoring: patients measure at home with wearables and medical devices, and health providers (IPS) follow them from a web portal. Built on HL7 FHIR, multi-tenant, with OAuth and 2FA.

| Module | Stack | What I did |
|---|---|---|
| Web portal | Django 5 · JavaScript · Behave · Selenium | 820+ commits. Provider portal (IPS): population dashboard, patient roster, clinical record, HL7 FHIR RDA viewer with filters and CSV export, anonymizer, ETL mapping, roles and users, help center and tours, dark mode. Session renewal, Behave E2E suite and SonarQube in CI |
| Kusi, patient app | Flutter · BLoC · Health Connect · HealthKit · BLE | 630+ commits. Device pairing over Bluetooth LE, health app sync (Health Connect, HealthKit, Garmin), activity and monitoring screens, glucose and blood pressure readings, Appium tests, CI/CD to Play Console and App Store |
| Mobile app, providers | Flutter · Firebase · Dio | 420+ commits. Login with 2FA, dashboards, profile and settings, guided tour, help and support, theming, Crashlytics, Remote Config and push notifications |
| Backend | Django REST · Kong · Kubernetes | Two-factor authentication (TOTP, backup codes) with OAuth, account error codes, Swagger docs redesign and E2E seed data |

### Atlas · real-time geolocation kit

Reusable, domain-agnostic live tracking: Django + PostGIS + TimescaleDB for ingestion, a MapLibre GL web widget and a Flutter SDK for background location. I work on the web map widget (live layer with interpolation, per-tenant configuration, reconnecting live channel).

### BAT AI · AI-assisted campaign production

Platform where brand teams produce advertising campaigns: they upload the key visual (PDF and Photoshop files), define the sizes, texts and images, and the platform generates every format of the campaign with AI enhancement. Creators, operators and reviewers work on the same campaign with their own permissions, and the result is downloaded as a ZIP.

| Part | Stack |
|---|---|
| Frontend | Angular 22 · standalone components · nginx · Docker |
| Backend | Node.js · Express · Prisma · MongoDB · AWS Lambda and Step Functions |

What I did on the frontend (230+ commits, from August 2025):

- Campaign creation flow: state management, size selection, chunked upload of PDF and PSD files with loading states, background slider and preview, image crop tool.
- Coordinate grid for placing texts and images on each format: overlay on the key visual, live coordinates with click lock, anchors and corner snapping, horizontal alignment modes, 4-decimal precision and an Apply button that fills the position and layout fields.
- Asset review workflow: Asset Review Workspace, reviewer role managed from the team page, comments limited to reviewers, unread message badge, error list and enlarged view with the PDF.
- Edit dimensions: change summary before saving that detects every edited field (text, description, reflection, shadow, brightness), AI Enhancement section with its own switch, frame deletion with a danger state.
- Campaign cards with each user's role and a role filter, group download in several formats with confirmation, tap preview with a magnifier on touch screens.
- Responsive layout for desktop, tablet and phone, accessibility fixes, a session that survives the browser recreating the tab and a production build with a silent console.
- Code quality: SonarQube fixes, dependency and security updates.
- Frontend QA and security audit in two reports. The first is a technical baseline: dependency audit, test suites, linters, Angular and Node support matrix, Docker and nginx build, bundle size. The second is an in-depth security review of permissions, session changes, the campaign workspace and the upload flow, with eight findings, a remediation plan and an acceptance matrix per finding.

## `> ls ~/projects`

| Project | What it is | Stack |
|---|---|---|
| [WRAM](https://github.com/Ju4nMarin/WRAM) | System monitor for the Windows taskbar: CPU, RAM, GPU, temperatures and network next to the tray, in a 430 KB executable. Self-updating, six languages, CodeQL and AddressSanitizer in CI. Install with Scoop | C++17 · Win32 · Direct2D · WebView2 |
| [BiblioFlow](https://github.com/Ju4nMarin/biblioflow) | Library management system with Clean Architecture and microservices | TypeScript |
| BloomFarm | Garden and flower tycoon, a casual idle game | Godot 4 · GDScript |
| EasyCorpse · EasyWands · EasyDungeons | Minecraft server plugins: lootable player corpses, RPG wands with levels and skills, dungeons | Java · Paper |
| [TimeCommand](https://github.com/Ju4nMarin/TimeCommand-Plugin) | Minecraft plugin that runs commands over a period of time | Java |
| [TraduceMAX](https://github.com/Ju4nMarin/Web-Translator) | Web translator with history and favorites | JavaScript |
| [Chatbot](https://github.com/Ju4nMarin/Chatbot-Angular-Firebase) | Chatbot with Angular and Firebase | TypeScript · Firebase |

## `> cat stack.txt`

**Frontend**

![Angular](https://img.shields.io/badge/Angular-0B1530?style=for-the-badge&logo=angular&logoColor=DD0031) ![TypeScript](https://img.shields.io/badge/TypeScript-0B1530?style=for-the-badge&logo=typescript&logoColor=3178C6) ![JavaScript](https://img.shields.io/badge/JavaScript-0B1530?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![HTML5](https://img.shields.io/badge/HTML5-0B1530?style=for-the-badge&logo=html5&logoColor=E34F26) ![CSS3](https://img.shields.io/badge/CSS3-0B1530?style=for-the-badge&logo=css&logoColor=1572B6) ![MapLibre](https://img.shields.io/badge/MapLibre-0B1530?style=for-the-badge&logo=maplibre&logoColor=60A5FA)

**Mobile and desktop**

![Flutter](https://img.shields.io/badge/Flutter-0B1530?style=for-the-badge&logo=flutter&logoColor=02569B) ![Dart](https://img.shields.io/badge/Dart-0B1530?style=for-the-badge&logo=dart&logoColor=0175C2) ![Android](https://img.shields.io/badge/Android-0B1530?style=for-the-badge&logo=android&logoColor=3DDC84) ![iOS](https://img.shields.io/badge/iOS-0B1530?style=for-the-badge&logo=apple&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-0B1530?style=for-the-badge&logo=cplusplus&logoColor=00599C)

**Backend and data**

![Python](https://img.shields.io/badge/Python-0B1530?style=for-the-badge&logo=python&logoColor=3776AB) ![Django](https://img.shields.io/badge/Django-0B1530?style=for-the-badge&logo=django&logoColor=44B78B) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0B1530?style=for-the-badge&logo=postgresql&logoColor=4169E1) ![MySQL](https://img.shields.io/badge/MySQL-0B1530?style=for-the-badge&logo=mysql&logoColor=4479A1) ![Firebase](https://img.shields.io/badge/Firebase-0B1530?style=for-the-badge&logo=firebase&logoColor=FFCA28) ![Java](https://img.shields.io/badge/Java-0B1530?style=for-the-badge&logo=openjdk&logoColor=white)

**DevOps and quality**

![Docker](https://img.shields.io/badge/Docker-0B1530?style=for-the-badge&logo=docker&logoColor=2496ED) ![Kubernetes](https://img.shields.io/badge/Kubernetes-0B1530?style=for-the-badge&logo=kubernetes&logoColor=326CE5) ![GitLab CI](https://img.shields.io/badge/GitLab_CI-0B1530?style=for-the-badge&logo=gitlab&logoColor=FC6D26) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0B1530?style=for-the-badge&logo=githubactions&logoColor=2088FF) ![SonarQube](https://img.shields.io/badge/SonarQube-0B1530?style=for-the-badge&logo=sonarqubeserver&logoColor=4E9BCD) ![Selenium](https://img.shields.io/badge/Selenium-0B1530?style=for-the-badge&logo=selenium&logoColor=43B02A) ![Appium](https://img.shields.io/badge/Appium-0B1530?style=for-the-badge&logo=appium&logoColor=EE376D) ![Figma](https://img.shields.io/badge/Figma-0B1530?style=for-the-badge&logo=figma&logoColor=F24E1E)

## `> cat education.txt`

```console
Systems Engineering · Universidad Cooperativa de Colombia
Courses:   Essential Angular, Advanced Python, Master Python (LinkedIn)
           Design Thinking (Instituto Europeo de Posgrado)
Languages: Spanish (native) · English (intermediate)
```

## `> contact`

<p>
  <a href="mailto:juanguillermomarinco@gmail.com"><img src="https://img.shields.io/badge/Email-0B1530?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email"></a>
  <a href="https://www.linkedin.com/in/juanmarinco"><img src="https://img.shields.io/badge/in_LinkedIn-0B1530?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://discord.com/users/evo_oh"><img src="https://img.shields.io/badge/Discord-0B1530?style=for-the-badge&logo=discord&logoColor=5865F2" alt="Discord"></a>
  <a href="https://www.paypal.com/paypalme/evopl"><img src="https://img.shields.io/badge/Support_my_work-0B1530?style=for-the-badge&logo=paypal&logoColor=00457C" alt="PayPal"></a>
</p>

<p align="center"><sub><code>marin@dev:~$ _</code></sub></p>
