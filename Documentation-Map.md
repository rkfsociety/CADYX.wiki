# CADYX documentation map

[Русский](#русский) · [English](#english)

## Русский

Источник истины — текущий код `main`, прежде всего `cadyx/migrations.py`, `cadyx/capabilities.py`, `cadyx/web_routes.py`, `cadyx/api_contracts.py` и тесты. Карта служит навигацией, а не дополнительной спецификацией. Оболочка проекта — **v1**, документ — **v12**, граф сборки — **v3**. Старые версии контрактов описывают возможности на момент их введения; поздние версии могут менять ограничения.

### Начало работы

- [Запуск и эксплуатация на русском](RU-Operations) / [English](EN-Operations): установка Windows x64, сеть, MCP и проверки.
- [Подготовка к публикации](Publication-Readiness#русский), [участие в разработке](Contribution-Guide#русский), [безопасность](Security-Policy#русский).
- [Правила агента](https://github.com/rkfsociety/CADYX/blob/main/AGENTS.md), [CADYX Operator](https://github.com/rkfsociety/CADYX/blob/main/.agents/skills/cadyx-operator/SKILL.md).
- [Архитектура](EN-Architecture), [viewport API EN](EN-codex-docs-viewport-api) · [RU](RU-codex-docs-viewport-api), [хранение и миграции EN](EN-codex-docs-project-format-v1) · [RU](RU-codex-docs-project-format-v1).
- [Отмена Agent Runtime](EN-codex-docs-agent-runtime-execution), [компактная инспекция](EN-codex-docs-compact-inspection), [проверка проекта](EN-codex-docs-project-checks).

### Контракты по темам

| Область | Документация |
| --- | --- |
| Плоскости эскизов, документ v12 | [XY/XZ/YZ, CUSTOM и FACE](EN-docs-sketch-workplanes) |
| Профили и зависимые тела | [Базовый контракт v7](EN-codex-docs-document-model-v7), [сложные тела EN](EN-docs-advanced-solid-modeling) · [RU](RU-docs-advanced-solid-modeling), [трассировка кривых EN](EN-codex-docs-curve-editing) · [RU](RU-codex-docs-curve-editing) |
| Параметры и перестроение | [Документ v8 EN](EN-codex-docs-document-model-v8) · [RU](RU-codex-docs-document-model-v8) |
| Сборки, сопряжения и материалы | [v9 EN](EN-codex-docs-document-model-v9) · [RU](RU-codex-docs-document-model-v9), [v10 EN](EN-codex-docs-document-model-v10) · [RU](RU-codex-docs-document-model-v10), [v11 EN](EN-codex-docs-document-model-v11) · [RU](RU-codex-docs-document-model-v11) |
| Масса и зазоры сборки | [Масса EN](EN-docs-assembly-mass) · [RU](RU-docs-assembly-mass), [положения EN](EN-docs-assembly-fit) · [RU](RU-docs-assembly-fit) |
| Проверка геометрии | [Инженерные проверки EN](EN-docs-engineering-validation) · [RU](RU-docs-engineering-validation), [спецификации модели EN](EN-codex-docs-model-specifications) · [RU](RU-codex-docs-model-specifications), [проверка проекта EN](EN-codex-docs-project-checks) · [RU](RU-codex-docs-project-checks) |
| История ревизий | [Сравнение моделей EN](EN-docs-revision-comparison) · [RU](RU-docs-revision-comparison) |
| Реконструкция по сканам | [Сетка → CAD EN](EN-codex-docs-scan-reverse-engineering) · [RU](RU-codex-docs-scan-reverse-engineering), [STL-референсы EN](EN-codex-docs-stl-reference) · [RU](RU-codex-docs-stl-reference) |
| Облака точек | [Обработка EN](EN-docs-point-cloud-processing) · [RU](RU-docs-point-cloud-processing) |
| Треугольные сетки | [Обработка EN](EN-docs-mesh-processing) · [RU](RU-docs-mesh-processing) |
| Опоры для реконструкции | [Распознавание EN](EN-docs-mesh-recognition) · [RU](RU-docs-mesh-recognition) |
| Стандартные детали | [Каталог EN](EN-docs-standard-part-catalog) · [RU](RU-docs-standard-part-catalog) |
| Отложенные инструменты | [Backlog эскизов — не список реализованного](EN-Sketch-Tools-Backlog) |
| Revopoint | [Инструменты сканера — EN, RU в процессе](EN-Revopoint-Tools), [калибровка RU/EN](Scanner-Calibration) |

### Версии и достоверность

Исторические [v4 EN](EN-codex-docs-document-model-v4) · [RU](RU-codex-docs-document-model-v4), [v5 EN](EN-codex-docs-document-model-v5) · [RU](RU-codex-docs-document-model-v5), [v6 EN](EN-Document-Model-v6) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v6.ru.md) и [v7 EN](EN-codex-docs-document-model-v7) · [RU](RU-codex-docs-document-model-v7) описывают последовательные изменения эскизов, геометрии и импорта. [v8](RU-codex-docs-document-model-v8) добавила параметры; [v9](RU-codex-docs-document-model-v9) — граф сборки v1; [v10](RU-codex-docs-document-model-v10) — сопряжения и граф v2; [v11](EN-codex-docs-document-model-v11) · [RU](RU-codex-docs-document-model-v11) — материалы и граф v3; [v12](Document-Model-v12) — сохраняемые системы координат эскизов.

Текущие команды доступны через `GET /api/v1/agent/capabilities`, ограниченная инспекция — через `GET /api/v1/agent/projects/{id}/inspection`. [CI](https://github.com/rkfsociety/CADYX/blob/main/.github/workflows/ci.yml) содержит source-проверки и нативные Windows-проверки. Документационная правка не подтверждает прохождение нативных тестов.

[План развития](https://github.com/rkfsociety/CADYX/blob/main/.codex/roadmap.md), [решения](https://github.com/rkfsociety/CADYX/blob/main/.codex/decisions.md) и [память](https://github.com/rkfsociety/CADYX/blob/main/.codex/memory.md) содержат контекст и намерения; не используйте их как перечень текущих возможностей без проверки кода.

### Языковое покрытие

README, эта карта, руководства участия, безопасности и публикации содержат русскую и английскую версии. Запуск описан в отдельных RU/EN-руководствах. Полноценные русские и английские версии технических спецификаций — обязательное требование перед созданием Wiki. Сейчас во многих спецификациях есть лишь русские обзоры; они не считаются выполненным переводом. Сохраняйте обе полные языковые версии и общую навигацию для будущей RU/EN Wiki. Имена API, поля JSON, команды и пути сохраняются без перевода. Агентные правила и рабочая память `.codex/` не являются пользовательской локализацией. Wiki не включена, публикация не выполнялась.

## English

**Source of truth:** current `main` implementation, particularly `cadyx/migrations.py`, `cadyx/capabilities.py`, `cadyx/web_routes.py`, `cadyx/api_contracts.py` and the tests. This map is an entry point, **not** an extra versioned specification. The project envelope is **v1**, the document schema is **v12**, and the assembly graph schema is **v3** (introduced in Document v11). Older document-model files record an introduction-era contract; later versions can supersede their stated limitations.

## Get started and operate

- [Setup and operations](EN-Operations): Windows x64 setup, authentication, operator MCP integration, CI entry points.
- [Publication readiness gate](Publication-Readiness): security, third-party rights, Git history and CI evidence required before opening the repository or releasing software.
- [Contributing](Contribution-Guide), [security](Security-Policy) and [agent instructions](https://github.com/rkfsociety/CADYX/blob/main/AGENTS.md).
- [CADYX Operator skill](https://github.com/rkfsociety/CADYX/blob/main/.agents/skills/cadyx-operator/SKILL.md): modeling operations via Agent API/MCP, without browser automation.
- [Project architecture](EN-Architecture), [viewport contract](EN-codex-docs-viewport-api) · [RU](RU-codex-docs-viewport-api), [project persistence/migrations](EN-codex-docs-project-format-v1) · [RU](RU-codex-docs-project-format-v1).
- [Agent Runtime cancellation](EN-codex-docs-agent-runtime-execution) · [RU](RU-codex-docs-agent-runtime-execution), [compact inspection](EN-codex-docs-compact-inspection) · [RU](RU-codex-docs-compact-inspection), [project checks](EN-codex-docs-project-checks) · [RU](RU-codex-docs-project-checks).
- Russian scan reverse-engineering contract: [RU](RU-codex-docs-scan-reverse-engineering).

## Current capabilities by topic

| Area | Contract |
| --- | --- |
| Sketch work planes, Document v12 | [Named YZ, CUSTOM and FACE EN](EN-docs-sketch-workplanes) · [RU](RU-docs-sketch-workplanes) |
| Sketch profiles and dependent solids | [Document v7 base contract](EN-codex-docs-document-model-v7) · [RU](RU-codex-docs-document-model-v7), [advanced solids](EN-docs-advanced-solid-modeling) · [RU](RU-docs-advanced-solid-modeling), [curve tracing](EN-codex-docs-curve-editing) · [RU](RU-codex-docs-curve-editing) |
| Parameters and atomic rebuilds | [Document v8](EN-codex-docs-document-model-v8) · [RU](RU-codex-docs-document-model-v8) |
| Assembly graph, mates, materials | [v9 EN](EN-codex-docs-document-model-v9) · [RU](RU-codex-docs-document-model-v9), [v10 EN](EN-codex-docs-document-model-v10) · [RU](RU-codex-docs-document-model-v10), [v11 EN](EN-codex-docs-document-model-v11) · [RU](RU-codex-docs-document-model-v11) |
| Assembly properties and fit | [Mass/inertia](EN-docs-assembly-mass), [discrete-pose fit](EN-docs-assembly-fit) |
| Geometry verification | [Engineering validation](EN-docs-engineering-validation), [model specifications](EN-codex-docs-model-specifications), [project checks](EN-codex-docs-project-checks) |
| Revision history and comparison | [Revision diff](EN-docs-revision-comparison) |
| PLY/scan reverse engineering | [Mesh-based scan-to-CAD](EN-codex-docs-scan-reverse-engineering), [STL references](EN-codex-docs-stl-reference) · [RU](RU-codex-docs-stl-reference) |
| Point-only cloud cleanup and history | [Processing tools and persisted stages](EN-docs-point-cloud-processing) |
| Triangle-mesh cleanup and smoothing | [Agent mesh processing](EN-docs-mesh-processing) |
| Reconstruction datums, sections and support curves | [Mesh recognition](EN-docs-mesh-recognition) |
| Catalog and standard parts | [Standard-part presets](EN-docs-standard-part-catalog) |
| Backlog, not implemented feature list | [Sketch tool backlog](EN-Sketch-Tools-Backlog) |
| Revopoint scanner tooling | [Scanner README — EN, RU in progress](EN-Revopoint-Tools), [calibration notes RU/EN](Scanner-Calibration) |

## Version history (not current-limit declarations)

- [Document v4](EN-codex-docs-document-model-v4) · [RU](RU-codex-docs-document-model-v4), [v5](EN-codex-docs-document-model-v5) · [RU](RU-codex-docs-document-model-v5), [v6](EN-Document-Model-v6) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v6.ru.md), [v7 EN](EN-codex-docs-document-model-v7) · [RU](RU-codex-docs-document-model-v7): successive sketch, geometry, import, and feature contracts.
- [Document v8](EN-codex-docs-document-model-v8): named parameters and rebuilds.
- [Document v9](EN-codex-docs-document-model-v9): assembly graph v1.
- [Document v10](EN-codex-docs-document-model-v10): assembly mates, graph v2.
- [Document v11](EN-codex-docs-document-model-v11) · [RU](RU-codex-docs-document-model-v11): material records, graph v3.
- [Document v12](Document-Model-v12): current-schema entry point and [persistent work-plane frames](EN-docs-sketch-workplanes).

## Validation and scope

`GET /api/v1/agent/capabilities` discovers runtime routes and commands, and `GET /api/v1/agent/projects/{id}/inspection` supplies bounded read-only project inspection. Programmatic source/contract checks are in [CI](https://github.com/rkfsociety/CADYX/blob/main/.github/workflows/ci.yml). Tests that require Windows native OCCT/Open3D must run in the configured Windows environment. A source review or documentation-only commit **is not** evidence that native tests passed.

The [project roadmap](https://github.com/rkfsociety/CADYX/blob/main/.codex/roadmap.md), [architectural decisions](https://github.com/rkfsociety/CADYX/blob/main/.codex/decisions.md), and [memory](https://github.com/rkfsociety/CADYX/blob/main/.codex/memory.md) record history, design intent, and pending work; they must not be treated as a live capability inventory without cross-checking code.

## Language coverage

The README, this map, contribution guide, security policy and publication gates have Russian and English sections. Setup has separate RU/EN guides. Complete Russian and English technical specifications are required before creating the Wiki. Many specifications currently have only Russian overviews; these do not count as translations. Maintain both full language versions and shared navigation for the future RU/EN Wiki. API identifiers, JSON keys, commands and paths stay unchanged. Agent rules and working memory are not user-facing localization. GitHub Wiki remains disabled; documentation preparation does not authorize publication.
