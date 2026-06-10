# AGENTS.md

## Cursor Cloud specific instructions

This repository is **Adobe AEM WCM Core Components** — a Maven multi-module component library (Java/OSGi bundles + FileVault content packages + npm clientlibs). It is **not** a standalone web application; there is no embedded AEM runtime or `docker-compose` setup.

### Toolchain

| Tool | Version | Notes |
|------|---------|-------|
| JDK | 11, 17, or 21 | CI tests Java 11/17/21; JDK 21 works locally |
| Maven | ≥ 3.3.9 | Installed via `apt` if missing (`sudo apt-get install -y maven`) |
| Node.js | 14+ (16 via Maven frontend plugin) | Used for JS lint/tests in `content/` |

### Primary development commands

**Full build + unit tests (matches CI):**
```bash
mvn -B -U clean install -Pcloud,adobe-public -s ./.github/workflows/settings.xml
```

**JS lint and unit tests (run from `content/`):**
```bash
cd content && npm ci
npm run eslint          # JS lint (warnings only, no errors)
npm run stylelint       # CSS/LESS lint
npm test -- --no-watch --no-progress --browsers=ChromeHeadlessCI --singleRun=true
```

**Deploy to a running AEM instance** (requires AEM Author on `localhost:4502`):
```bash
mvn clean install -PautoInstallSinglePackage,cloud
```

### Services

| Service | Required for | Default |
|---------|--------------|---------|
| AEM Author | Deploy, HTTP IT, Selenium E2E | `localhost:4502` (admin/admin) |
| AEM Publish | Full HTTP integration tests | `localhost:4503` |
| Chrome / Selenoid | Selenium E2E only | Docker Chrome by default |

AEM must be started separately using the [AEM as a Cloud Service SDK quickstart](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/implementing/developing/aem-as-a-cloud-service-sdk.html) (requires Adobe Software Distribution access). CI does **not** start AEM; it only runs Maven unit tests.

### Gotchas

- The `cloud` profile is required for Cloud Service SDK deployments (artifacts go under `/libs` instead of `/apps`).
- For Cloud Service SDK, prefer `autoInstallPackage` over `autoInstallSinglePackage` due to [FELIX-6365](https://issues.apache.org/jira/browse/FELIX-6365).
- Integration tests in `testing/it/http` and `testing/it/e2e-selenium` require a running AEM instance with IT packages deployed; they are skipped during a normal `mvn clean install`.
- The Maven build downloads Node v16.13.1 via `frontend-maven-plugin` for clientlib generation; a separate `npm ci` in `content/` is needed only for standalone JS lint/test runs outside Maven.
- First Maven build takes several minutes while Adobe and Maven Central dependencies are downloaded.
