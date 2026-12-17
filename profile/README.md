# FitLife Digital 🏋️

**Tværfagligt eksamensprojekt, 4. semester – PBA i IT-arkitektur, Erhvervsakademi Aarhus (2026)**
Udarbejdet af gruppe **HISE**: Hannah, Isra, Selale og Emilie.

FitLife Fitness er en fitnesskæde med seks centre i Østjylland. Kæden er kendt for sin personlige service, men medlemstallet står stille, og den har ikke fulgt med digitalt. Holdtilmelding foregår på papirlister ved holdsalen, og trænerne registrerer træningsdata manuelt i Excel.

**FitLife Digital** er vores Proof of Concept på en hybrid platform. Den digitaliserer **holdbooking** og **personlig træning**, uden at den personlige kontakt mellem medlem og træner forsvinder.

> *Hvordan kan FitLife gennem digitalisering af centrale forretningsprocesser understøtte en transformation mod en hybrid forretningsmodel, der forbedrer medlemsoplevelsen, effektiviserer medarbejdernes arbejdsgange og samtidig sikrer en fleksibel, vedligeholdelsesvenlig og skalerbar arkitektur?*
---

## 📦 Repositories
| Repository | Indhold |
|---|---|
| [**AuthService**](https://github.com/FitLife-Digital-HISE/AuthService) | Login, password-tjek og JWT-udstedelse |
| [**UserService**](https://github.com/FitLife-Digital-HISE/UserService) | CRUD på brugere og publicering af `user/delete`-events (udviklet med TDD) |
| [**ClassService**](https://github.com/FitLife-Digital-HISE/ClassService) | Oprettelse af hold, booking og deltagerlister |
| [**TrainingService**](https://github.com/FitLife-Digital-HISE/TrainingService) | Personlig træning, træningssessioner og træningsdata |
| [**Frontend**](https://github.com/FitLife-Digital-HISE/Frontend) | Blazor WebAssembly-brugerflade til medlemmer og trænere |
| [**Docker-compose-services**](https://github.com/FitLife-Digital-HISE/Docker-compose-services) | Compose-fil til services, frontend og gateway, Postman-collections og API-test-pipeline |
| [**Docker-compose-common**](https://github.com/FitLife-Digital-HISE/Docker-compose-common) | Den fælles infrastruktur: MongoDB, RabbitMQ, Vault, Loki og Grafana |
| [**Production**](https://github.com/FitLife-Digital-HISE/Production) | Bicep-scripts (IaC) til deployment i Azure |

**Teknologier:** C# / .NET 10 · ASP.NET Core Web API · Blazor WebAssembly · MongoDB · RabbitMQ · HashiCorp Vault · Nginx · Docker · Loki · Grafana · Azure (Bicep) · GitHub Actions · GitVersion · MSTest + Moq · Postman / Newman

---

## 📚 Her finder du vores guides

| Hvis du vil …                                                         | Så se |
|-----------------------------------------------------------------------|---|
| **deploye løsningen til Azure** (trin for trin) det er til os selv ;) | [`Production/README.md`](https://github.com/FitLife-Digital-HISE/Production#readme) |
| **køre API- og end-to-end-tests**                                     | Mappen [`postman/`](https://github.com/FitLife-Digital-HISE/Docker-compose-services/tree/main/postman) i Docker-compose-services. Kør med `newman run postman/collection.json --environment postman/environment.json` | | [`ci/start-test-env.sh`](https://github.com/FitLife-Digital-HISE/Docker-compose-services/blob/main/ci/start-test-env.sh) i Docker-compose-services |
| **se CI-pipelines og testkørsler**                                    | Fanen **Actions** i hvert repository |

**Kort fortalt:** Vores guides ligger som `README.md` eller scripts direkte i det repository, de handler om. Åbn repositoriet på listen ovenfor, og læs README'en på forsiden.

---

## 💻 Kør det lokalt

**1. Clone de to compose-repos**

```bash
git clone https://github.com/FitLife-Digital-HISE/Docker-compose-common.git
git clone https://github.com/FitLife-Digital-HISE/Docker-compose-services.git
```

**2. Start infrastrukturen** (MongoDB, RabbitMQ, Vault, Loki og Grafana)

```bash
cd Docker-compose-common
docker compose up -d
```

**3. Initialisér Vault**

Vault skal initialiseres og unseales, og secrets skal lægges ind. Vores services henter dem, når de starter, fx JWT-nøglen, connection string til MongoDB og login til RabbitMQ, og uden dem kan de ikke starte. Secrets ligger af gode grunde ikke på GitHub. De er nogle, vi har, så **skriv til os, hvis du vil have dem** 😄

**4. Start services, frontend og gateway** (kræver en udfyldt `.env` med Vault-login)

```bash
cd ../Docker-compose-services
docker compose up -d
```

Når alt kører:

| Adresse | Hvad |
|---|---|
| http://localhost:5005 | Frontend |
| http://localhost:4000 | fitGateway (API) |
| http://localhost:3000 | Grafana |
| http://localhost:15672 | RabbitMQ Management |
