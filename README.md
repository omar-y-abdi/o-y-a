# Omar Yusuf

**Teknik med hjärna. Med nocco i systemet.**

Personlig portfolio med projekt, fyra lekstationer, SKIFT och en visuell redigeringsstudio. Publika sidan använder statisk HTML och små native ES-moduler. Cloudflare Worker publicerar CMS-innehåll från D1; GrapesJS laddas endast i den autentiserade studion. Bilder och typsnitt lagras i R2. [SKIFT](docs/SKIFT.md) har egen sida på `/play/skift/` och en vanlig menylänk efter ”Lek en stund”.

## Kom igång

Node.js 24 eller senare, npm och låsta beroenden behövs. `.node-version` väljer Node 24 lokalt och i CI. Installera låsta beroenden med `npm ci`.

```sh
npm ci
npm run dev
```

Publik förhandsvisning och CMS: `http://127.0.0.1:8790/`. Annan port: `PORT=8791 npm run dev`. `PORT=0 npm run dev` väljer en ledig port och skriver adressen i terminalen. Använd HTTP, inte direkt öppnade HTML-filer.

```sh
npm run build && npm run preview
```

`dev` bygger först; `preview` använder befintligt bygge. Båda kör en riktig lokal Worker i workerd med D1, R2, produktionens assets-konfiguration och en första publicering från byggets CMS-original. Testidentiteten `owner@example.test` signeras med en temporär RSA-nyckel; ingen inloggningsgenväg finns i produktionskoden. Kommandot skriver privat Playwright-lagring till `output/cms-local/browser-auth.json`. Lokal data är tillfällig och identiteten ger ingen åtkomst till Cloudflare.

## Redigera webbplatsen

På en konfigurerad installation: öppna `/login/`, verifiera ägarens e-post med Cloudflare Access och öppna studion. Dashboardkontots GitHub-adress behöver inte vara samma som den tillåtna CMS-adressen.

Välj sida till vänster. Klicka eller dubbelklicka på innehållet i arbetsytan. Justera text, typsnitt, layout, färger, avstånd och storlekar till höger. **Shift+Enter behåller radbrytningar**, även efter Save och omladdning. Mobil har en egen brytpunkt; Jämför visar båda storlekarna. Resurser innehåller bilder, uppladdade WOFF2-typsnitt och vinstkort.

**Save publicerar direkt i aktuell miljö.** Revert hämtar senast sparat innehåll. History visar tidigare versioner; Restore läser in vald version som utkast. Save krävs sedan för att publicera återställningen. Originalversionen finns som version 0. Historik och publicerade filer raderas inte av dessa åtgärder.

Läs [användarguiden](docs/CMS-GUIDE.md), [CMS-designen](docs/CMS-DESIGN.md), [arkitekturen](docs/ARCHITECTURE.md), [säkerhetsgränserna](docs/CMS-SECURITY.md) och [driftsättningen](docs/DEPLOYMENT.md).

## Kodens delar

| Plats | Ansvar |
| --- | --- |
| `src/content/`, `src/templates/`, `src/styles/` | Ursprungligt innehåll, HTML och formspråk |
| `src/client/` | Navigation, lekar, vinstdesign/export, kontakt och integritetsval |
| `src/cms/client/` | Visuell editor, bibliotek, utkast och konfliktlösning |
| `src/cms/auth.mjs`, `validation.mjs`, `project.mjs` | Ägarkontroll och serverns innehållsgräns |
| `src/cms/api.mjs`, `admin-site.mjs`, `admin-media.mjs` | Skyddad adminrouting och domänåtgärder |
| `src/cms/store.mjs`, `render.mjs` | D1-versioner och publicering |
| `src/cms/assets.mjs`, `media-files.mjs`, `asset-lifecycle.mjs`, `managed-svg.mjs` | Bibliotek, R2-filer och resurslivscykler |
| `src/server/` | Befintlig kontaktserver och mejlmallar |
| `src/worker.mjs` | Routing och säkerhetshuvuden |
| `scripts/build*.mjs` | Publikt bygge, separat editorbundle och CMS-original |
| `migrations/` | CMS-databasens schema |
| `tests/` | Node-, Worker-, lagrings- och browserkontroller |

`dist/` och `.generated/` är ignorerade byggresultat som återskapas med `npm run build`. En ny klon innehåller inget bygge. Redigera källfiler och bygg om. Hemligheter, testidentiteter och arbetsloggar ignoreras av Git.

## Verifiering

Normal verifiering kräver Node.js 24, `npm ci` och Playwright-browsers. Python behövs inte för den. Se avsnittet om manuella Python-verktyg nedan.

```sh
npx playwright install chromium firefox webkit
npm run check:fast &&
npx playwright test tests/cms-modules.spec.mjs --project=chromium --no-deps --workers=1 --grep @modules-smoke
```

Den lokala standardloopen bygger, lintar, kör parallella `node:test`-tester och kritiska GrapesJS-smokes. Följande är en bred lokal kontrollkedja. Den fullständiga PR-matrisen, inklusive funktionella browserportar och fristående SKIFT-release, definieras i [CI-workflowen](.github/workflows/ci.yml) och [QA-guiden](docs/QA.md). Kör tunga tester i GitHub när lokal belastning ska undvikas:

```sh
npm run quality &&
npm run test:cms &&
node scripts/test-cms-compat.mjs &&
npx playwright test tests/cms-editor.spec.mjs tests/cms-email.spec.mjs --project=chromium --no-deps --output=output/playwright/artifacts/editor &&
npx playwright test --project=firefox --no-deps --output=output/playwright/artifacts/firefox &&
npx playwright test --project=webkit --no-deps --output=output/playwright/artifacts/webkit &&
npx wrangler deploy --dry-run --outdir artifacts/worker-build
```

Riktade publika kontroller efter bygge: `node --test tests/http-checks.test.mjs`, `npm run test:public-pages` och `npm run test:skift`. Specs använder egna Worker-fixturer på port 0. `PLAYWRIGHT_PORT=8791 npm run test:public-pages` låter Playwright starta en lokal Worker via `webServer` på angiven port. Firefox och WebKit: `npx playwright test --project=firefox --no-deps`, sedan samma kommando med `--project=webkit`.

Det lägger till publik HTTP/browser-E2E, hela matrisen med 240 kortexporter i en worker, autentiserad CMS-browser-E2E, sidfotsregressionen, Firefox/WebKit och Wrangler dry-run. `test:cms` startar isolerade Workers på lediga portar och kör autentiserad browser-E2E med riktig D1/R2. Linux kan behöva `npx playwright install --with-deps chromium`. [QA-guiden](docs/QA.md) beskriver testgränser, riktade kommandon och artefakter. GitHub Actions kör kontroller på PR; workflowen publicerar inte.

`npm test` bygger först via `pretest`. `npm run check` lintar och anropar sedan `npm test`, så bygget körs en gång. `check:fast` har kvar sitt eget bygge. Direkta testkommandon, `test:slow`, `test:cms` och manuella verktyg bygger inte automatiskt: kör `npm run build` först enligt [QA-guiden](docs/QA.md#build-prerequisites).

### Python för manuella verktyg

Python används bara av de manuella verktygen `scripts/capture-cms.py`, `scripts/artwork.py`, `scripts/mail-art.py` och `tests/machine_depth.py`. Hjälparna `tests/cms-browser.py`, `tests/render_support.py` och `tests/contrast.py` används av dem. Installera dem i en egen miljö:

```sh
python3 -m venv .test-venv
. .test-venv/bin/activate
pip install -r requirements-test.txt
python -m playwright install chromium
```

Det fristående paketet `games/skift` använder systemets `python3` för sin lokala server, ljudskript och release. Det ingår inte i kommandona ovan. Detaljer finns i [QA-guiden](docs/QA.md#python-and-manual-tools).

## Miljöer och kontakt

Produktion är den enda Worker-konfigurationen: `wrangler.jsonc` och Worker `omar-portfolio`. Workers Builds deployar den med `npm run deploy:cloudflare` efter push till `main`, enligt kontots effektiva bygginställningar. Driftrutinerna finns i [driftguiden](docs/DEPLOYMENT.md).

Kontaktformuläret behåller Cloudflare Turnstile, serverbaserad Resend-integration och befintligt missbruksskydd. Se [CONTACT-SETUP.md](docs/CONTACT-SETUP.md). Lokala tester använder uttryckliga testsvar och skickar inga riktiga mejl. Frivillig statistik förblir avstängd med `ANALYTICS_ENABLED: "false"`.

## Ursprung och licenser

[Underlag och proveniens](docs/SOURCES.md) skiljer historiska innehållskällor från verifierad kod. [Fullständiga tredjepartslicenser](THIRD-PARTY-LICENSES.txt) finns i Git och följer med webbbygget. [Licensinventeringen](licenses/README.md) beskriver inbäddade bibliotek och byggkontroller; spelet har dessutom [egna notices och credits](games/skift/CREDITS.md).
