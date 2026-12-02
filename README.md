<img src="nutri-web/access/nutriflow-mark.png" alt="Nutri-flow logo" width="80" height="80">

# Nutri-flow

A meal photo goes in. Nutri-flow outlines each food and estimates its weight by scaling a typical portion for that food class using the mask and bounding-box areas. Per-100 g nutrition values turn those estimated weights into calories and macronutrients. [Portion and nutrition calculations](nutri-ai-mcp/app/inference/__init__.py#L467-L531)

![Two archived Nutri-flow screenshots. The web result outlines regions on a plate, and the Flutter client previews a different meal before submission.](docs/readme/meal-analysis.webp)

These captures come from the project's thesis. The left panel crops the web result to show the original mask outlines. The right panel shows a separate mobile upload. [Full web capture](https://github.com/kianbqh/sunnxz.dev/blob/1cc4f7a9fed59b902aef61691e933ba632eae36b/public/images/nutriflow-segmentation.webp) · [Mobile capture](https://github.com/kianbqh/sunnxz.dev/blob/1cc4f7a9fed59b902aef61691e933ba632eae36b/public/images/nutriflow-mobile.webp) · [Image credits and source](https://github.com/kianbqh/sunnxz.dev/blob/1cc4f7a9fed59b902aef61691e933ba632eae36b/ASSET_SOURCES.md)

In a separate archived test, the model labeled part of a dinner as candy, adding 115.5 kcal to its estimate for a food that was absent. The report traces how that label reached the dietary advice and records the follow-up change. [Read the test report (Chinese)](docs/软件工程文档包/20_公网用户视角验收测试报告.md)

Nutri-flow is a graduation project that brings computer vision and an agent workflow into a working application structure. Vue and Flutter clients submit images; a Spring Boot API dispatches analysis through RabbitMQ; a LangGraph worker calls a segmentation service, retrieves context, and returns a report for the client to display and keep in its history.

The repository is useful for studying the full path from an ML model to application APIs, task states, persistent records, and two client implementations. Running inference requires a separate model checkpoint; weights and datasets are not included in Git.

[Architecture](#how-an-analysis-runs) · [Run the project](#run-the-project) · [Engineering docs](docs/README.md) · [Deployment guide](docs/PUBLIC_DEPLOYMENT.md)

## What is implemented

- **Meal analysis:** image upload, asynchronous task polling, food labels, segmentation previews, and estimated calories and macronutrients.
- **Dietary feedback:** a LangGraph workflow combines segmentation results, user context, nutrition knowledge retrieval, and rule-based advice. An optional LLM adds generated coaching when configured.
- **Web and mobile interfaces:** Vue 3 and Flutter implementations of upload, processing, result details, profile, goals, and history.
- **Backend integration:** Spring Boot, MySQL, Redis, RabbitMQ, and S3-compatible image storage through MinIO or an OSS endpoint.
- **Model and workflow inspection:** training and evaluation code, model-version output, shared task contracts, and task trace endpoints.

## How an analysis runs

```text
Vue / Flutter
      │ upload a meal image
      ▼
Spring Boot API ────────────── MySQL / Redis / MinIO
      │ enqueue analysis task
      ▼
RabbitMQ task queue
      │
      ▼
LangGraph worker
      ├── REST /v1/segment ─── FastAPI + PyTorch
      ├── user context ────── Chroma / local knowledge fallback
      └── dietary advice ──── rules + optional LLM
      │ publish report
      ▼
RabbitMQ result queue → Spring Boot → client polling / history
```

Segmentation runs first. The worker then retrieves user memory and nutrition knowledge in parallel before generating advice and publishing the result. The application calls the inference service through **REST**; the service also provides an **MCP SSE** interface for tool-protocol experiments.

| Component | Main responsibility | Source entry |
| --- | --- | --- |
| `nutri-web` | Vue application and API client | [src](nutri-web/src/) |
| `nutri-mobile` | Flutter pages, upload and polling | [lib](nutri-mobile/lib/) |
| `nutri-business` | Business API, persistence and queues | [Java source](nutri-business/src/main/java/com/nutriflow/) |
| `nutri-agent` | LangGraph analysis and advice workflow | [graph.py](nutri-agent/app/graph.py) |
| `nutri-ai-mcp` | Segmentation, region extraction and nutrition estimates | [inference module](nutri-ai-mcp/app/inference/__init__.py) |
| `contracts` | Shared message schema | [analysis task](contracts/image_analysis_task.schema.json) |

## Segmentation and nutrition estimation

The inference code uses a **Swin-Tiny backbone, BiFPN, and Coordinate Attention**. It predicts food semantic labels and extracts connected regions from the resulting masks. API fields named `instances` represent these extracted regions; they do not establish a separately evaluated instance-segmentation model.

The local launcher selects **Stage7S1 Phase A** with this checkpoint filename:

```text
best_stage7s1_tiny_img512_mask135_cls095_phaseA_12ep.pth
```

Checkpoint binaries are excluded from the repository. Configure `NUTRI_SEG_CHECKPOINT` when launching inference directly. The container profile expects a separately supplied file at [`models/stage7s1.pth`](models/README.md).

Portion weights are estimated from image regions and category priors; nutrient totals are derived from those estimated weights and food-category nutrition tables. A photo does not supply a measured serving weight. Segmentation metrics such as mIoU measure mask quality and should not be read as calorie accuracy. Results are intended for an educational dietary-feedback workflow, not clinical measurement.

Model selection and evaluation records are documented in the [model baseline](docs/软件工程文档包/18_模型版本基线与默认发布说明.md) and [capability boundaries](docs/软件工程文档包/13_模型现状评估与能力边界.md).

## Run the project

### Container deployment for invited testing

The repository includes application Dockerfiles, [`compose.prod.yml`](compose.prod.yml), and a Caddy gateway for a protected staging installation. Start with the [deployment guide](docs/PUBLIC_DEPLOYMENT.md): it covers Docker, domain configuration, secrets, checkpoint transfer, startup, verification, backups, and rollback.

Before starting, supply your own `.env.prod` configuration and model checkpoint. From the repository root, after completing the guide's prerequisites:

```sh
docker compose --env-file .env.prod -f compose.prod.yml config --quiet
docker compose --env-file .env.prod -f compose.prod.yml up -d --build
docker compose --env-file .env.prod -f compose.prod.yml ps
```

The inference image uses CPU PyTorch by default. The Compose profile makes checkpoint loading mandatory, exposes the gateway, and keeps application services and infrastructure on a private Docker network.

### Windows development

The local stack uses Docker Desktop for infrastructure and native processes for Python inference, the agent, and Spring Boot. The source configuration uses Java 21, Python 3.11 in its Dockerfiles, Node.js 22 in the web Dockerfile, Maven, and an optional Flutter SDK for mobile work. Install Python dependencies from the two services' `requirements.txt` files in your chosen environment.

[`scripts/dev-up.ps1`](scripts/dev-up.ps1) is a workspace launcher with explicit paths. Before running it, provision or adjust its `$pythonExe`, `$mavenCmd`, and `$checkpoint` settings:

| Launcher setting | Path expected relative to the repository |
| --- | --- |
| Python environment | `../envs/test/python.exe` |
| Maven executable | `.tools/apache-maven-3.9.9/bin/mvn.cmd` |
| Checkpoint | `nutri-ai-mcp/weights_by_category/foodseg103/stage7s1/stage7s1_tiny_img512_mask135_cls095_phaseA_12ep/` plus the filename above |

These environments, tools, and weights are not bundled. The script checks for them before starting services; a fresh clone alone is insufficient.

After configuring those paths, run from the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/dev-up.ps1
powershell -ExecutionPolicy Bypass -File scripts/dev-health.ps1
```

Use `-SkipDocker` on `dev-up.ps1` when the infrastructure is already running. The launcher starts the backend services; start the web client separately:

```sh
cd nutri-web
npm ci
npm run dev
```

Open `http://localhost:3000`. Vite proxies `/api` to the business service on port `18080`; inference health is available on port `18001`. Managed backend logs are stored in `.runtime/logs`. To stop the managed backend processes, run `scripts/dev-down.ps1` from PowerShell.

For Flutter, install dependencies in `nutri-mobile/` with `flutter pub get`. Explicitly set `NUTRI_API_BASE` for your target device so it points at your own backend:

```sh
flutter run --dart-define=NUTRI_API_BASE=http://YOUR_BACKEND_HOST:18080/api/v1
```

Use a host address the emulator or physical device can reach. Additional mobile and protected staging setup is covered in the [deployment guide](docs/PUBLIC_DEPLOYMENT.md).

## Development checks

With the appropriate toolchains and dependencies installed:

| Working directory | Command | Scope |
| --- | --- | --- |
| `nutri-business` | `mvn test` | Java tests |
| `nutri-business` | `mvn -DskipTests compile` | Java compilation |
| `nutri-web` | `npm ci` then `npm run build` | Web dependency installation and production build |
| `nutri-mobile` | `flutter pub get` then `flutter analyze` | Flutter dependency resolution and static analysis |
| Repository root | `powershell -ExecutionPolicy Bypass -File scripts/dev-health.ps1` | Local service reachability and queue consumer checks |

Compilation, static analysis, and health checks cover different layers. An end-to-end check still requires a configured stack, a checkpoint, an uploaded image, and confirmation that the task reaches `COMPLETED` and appears in history. Model accuracy and real-device behavior need their own evaluation.

## Before sharing an instance

The login and API identity flow is a demo scaffold. The current Spring Security configuration permits application requests without enforcing authenticated users; the Caddy invitation code limits entry to staging but does not provide per-user data isolation. Replace the scaffold with authenticated identity and ownership checks before accepting untrusted users or real personal data.

Debug verification codes also need a real verification provider for public use. See [SECURITY.md](SECURITY.md) for deployment and private vulnerability reporting, and keep credentials, meal images, model binaries, and runtime data out of Git.

## Read further

Most detailed engineering and research documents are in Chinese:

- [Documentation guide](docs/README.md) — a reading order for the project.
- [Software engineering document set](docs/软件工程文档包/README.md) — requirements, architecture, database, API, state machines, tests, and model records.
- [Agent workflow design](docs/软件工程文档包/14_Agent工作流设计.md) — workflow and context retrieval.
- [Training and evaluation code](nutri-ai-mcp/app/training/) — experiment implementation.
- [Development and optimization records](docs/开发与优化记录/README.md) — supporting engineering history.
