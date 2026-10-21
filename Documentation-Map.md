# CADYX documentation map

[Русский](#русский) · [English](#english)

## Русский

Источник истины — текущий код `main`, прежде всего `cadyx/migrations.py`, `cadyx/capabilities.py`, `cadyx/web_routes.py`, `cadyx/api_contracts.py` и тесты. Карта служит навигацией, а не дополнительной спецификацией. Оболочка проекта — **v1**, документ — **v12**, граф сборки — **v3**. Старые версии контрактов описывают возможности на момент их введения; поздние версии могут менять ограничения.

### Начало работы

- [Запуск и эксплуатация на русском](https://github.com/rkfsociety/CADYX/blob/main/docs/operations.ru.md) / [English](https://github.com/rkfsociety/CADYX/blob/main/docs/operations.md): установка Windows x64, сеть, MCP и проверки.
- [Подготовка к публикации](https://github.com/rkfsociety/CADYX/blob/main/PUBLISHING.md#русский), [участие в разработке](https://github.com/rkfsociety/CADYX/blob/main/CONTRIBUTING.md#русский), [безопасность](https://github.com/rkfsociety/CADYX/blob/main/SECURITY.md#русский).
- [Правила агента](https://github.com/rkfsociety/CADYX/blob/main/AGENTS.md), [CADYX Operator](https://github.com/rkfsociety/CADYX/blob/main/.agents/skills/cadyx-operator/SKILL.md).
- [Архитектура](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/architecture.md), [viewport API EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/viewport-api.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/viewport-api.ru.md), [хранение и миграции EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-format-v1.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-format-v1.ru.md).
- [Отмена Agent Runtime](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/agent-runtime-execution.md), [компактная инспекция](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/compact-inspection.md), [проверка проекта](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-checks.md).

### Контракты по темам

| Область | Документация |
| --- | --- |
| Плоскости эскизов, документ v12 | [XY/XZ/YZ, CUSTOM и FACE](https://github.com/rkfsociety/CADYX/blob/main/docs/sketch-workplanes.md) |
| Профили и зависимые тела | [Базовый контракт v7](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v7.md), [сложные тела EN](https://github.com/rkfsociety/CADYX/blob/main/docs/advanced-solid-modeling.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/advanced-solid-modeling.ru.md), [трассировка кривых EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/curve-editing.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/curve-editing.ru.md) |
| Параметры и перестроение | [Документ v8 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v8.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v8.ru.md) |
| Сборки, сопряжения и материалы | [v9 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v9.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v9.ru.md), [v10 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v10.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v10.ru.md), [v11 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.ru.md) |
| Масса и зазоры сборки | [Масса EN](https://github.com/rkfsociety/CADYX/blob/main/docs/assembly-mass.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/assembly-mass.ru.md), [положения EN](https://github.com/rkfsociety/CADYX/blob/main/docs/assembly-fit.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/assembly-fit.ru.md) |
| Проверка геометрии | [Инженерные проверки EN](https://github.com/rkfsociety/CADYX/blob/main/docs/engineering-validation.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/engineering-validation.ru.md), [спецификации модели EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/model-specifications.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/model-specifications.ru.md), [проверка проекта EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-checks.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-checks.ru.md) |
| История ревизий | [Сравнение моделей EN](https://github.com/rkfsociety/CADYX/blob/main/docs/revision-comparison.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/revision-comparison.ru.md) |
| Реконструкция по сканам | [Сетка → CAD EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/scan-reverse-engineering.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/scan-reverse-engineering.ru.md), [STL-референсы EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/stl-reference.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/stl-reference.ru.md) |
| Облака точек | [Обработка EN](https://github.com/rkfsociety/CADYX/blob/main/docs/point-cloud-processing.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/point-cloud-processing.ru.md) |
| Треугольные сетки | [Обработка EN](https://github.com/rkfsociety/CADYX/blob/main/docs/mesh-processing.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/mesh-processing.ru.md) |
| Опоры для реконструкции | [Распознавание EN](https://github.com/rkfsociety/CADYX/blob/main/docs/mesh-recognition.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/mesh-recognition.ru.md) |
| Стандартные детали | [Каталог EN](https://github.com/rkfsociety/CADYX/blob/main/docs/standard-part-catalog.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/standard-part-catalog.ru.md) |
| Отложенные инструменты | [Backlog эскизов — не список реализованного](https://github.com/rkfsociety/CADYX/blob/main/docs/sketch-tools-backlog.md) |
| Revopoint | [Инструменты сканера — EN, RU в процессе](https://github.com/rkfsociety/CADYX/blob/main/tools/revopoint/README.md), [калибровка RU/EN](https://github.com/rkfsociety/CADYX/blob/main/tools/revopoint/calibration/README.md) |

### Версии и достоверность

Исторические [v4 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v4.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v4.ru.md), [v5 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v5.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v5.ru.md), [v6 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v6.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v6.ru.md) и [v7 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v7.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v7.ru.md) описывают последовательные изменения эскизов, геометрии и импорта. [v8](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v8.ru.md) добавила параметры; [v9](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v9.ru.md) — граф сборки v1; [v10](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v10.ru.md) — сопряжения и граф v2; [v11](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.ru.md) — материалы и граф v3; [v12](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v12.md) — сохраняемые системы координат эскизов.

Текущие команды доступны через `GET /api/v1/agent/capabilities`, ограниченная инспекция — через `GET /api/v1/agent/projects/{id}/inspection`. [CI](https://github.com/rkfsociety/CADYX/blob/main/.github/workflows/ci.yml) содержит source-проверки и нативные Windows-проверки. Документационная правка не подтверждает прохождение нативных тестов.

[План развития](https://github.com/rkfsociety/CADYX/blob/main/.codex/roadmap.md), [решения](https://github.com/rkfsociety/CADYX/blob/main/.codex/decisions.md) и [память](https://github.com/rkfsociety/CADYX/blob/main/.codex/memory.md) содержат контекст и намерения; не используйте их как перечень текущих возможностей без проверки кода.

### Языковое покрытие

README, эта карта, руководства участия, безопасности и выпуска содержат русскую и английскую версии. Запуск описан в отдельных RU/EN-руководствах. GitHub Wiki включена и содержит RU/EN-навигацию, а также доступные полные пары спецификаций; незавершённые переводы явно отмечены. Завершите все русские версии и обновите Wiki по мере готовности. Имена API, поля JSON, команды и пути сохраняются без перевода. Агентные правила и рабочая память `.codex/` не являются пользовательской локализацией.

## English

**Source of truth:** current `main` implementation, particularly `cadyx/migrations.py`, `cadyx/capabilities.py`, `cadyx/web_routes.py`, `cadyx/api_contracts.py` and the tests. This map is an entry point, **not** an extra versioned specification. The project envelope is **v1**, the document schema is **v12**, and the assembly graph schema is **v3** (introduced in Document v11). Older document-model files record an introduction-era contract; later versions can supersede their stated limitations.

## Get started and operate

- [Setup and operations](https://github.com/rkfsociety/CADYX/blob/main/docs/operations.md): Windows x64 setup, authentication, operator MCP integration, CI entry points.
- [Publication readiness gate](https://github.com/rkfsociety/CADYX/blob/main/PUBLISHING.md): security, third-party rights, Git history and CI evidence required before opening the repository or releasing software.
- [Contributing](https://github.com/rkfsociety/CADYX/blob/main/CONTRIBUTING.md), [security](https://github.com/rkfsociety/CADYX/blob/main/SECURITY.md) and [agent instructions](https://github.com/rkfsociety/CADYX/blob/main/AGENTS.md).
- [CADYX Operator skill](https://github.com/rkfsociety/CADYX/blob/main/.agents/skills/cadyx-operator/SKILL.md): modeling operations via Agent API/MCP, without browser automation.
- [Project architecture](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/architecture.md), [viewport contract](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/viewport-api.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/viewport-api.ru.md), [project persistence/migrations](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-format-v1.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-format-v1.ru.md).
- [Agent Runtime cancellation](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/agent-runtime-execution.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/agent-runtime-execution.ru.md), [compact inspection](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/compact-inspection.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/compact-inspection.ru.md), [project checks](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-checks.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-checks.ru.md).
- Russian scan reverse-engineering contract: [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/scan-reverse-engineering.ru.md).

## Current capabilities by topic

| Area | Contract |
| --- | --- |
| Sketch work planes, Document v12 | [Named YZ, CUSTOM and FACE EN](https://github.com/rkfsociety/CADYX/blob/main/docs/sketch-workplanes.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/sketch-workplanes.ru.md) |
| Sketch profiles and dependent solids | [Document v7 base contract](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v7.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v7.ru.md), [advanced solids](https://github.com/rkfsociety/CADYX/blob/main/docs/advanced-solid-modeling.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/docs/advanced-solid-modeling.ru.md), [curve tracing](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/curve-editing.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/curve-editing.ru.md) |
| Parameters and atomic rebuilds | [Document v8](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v8.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v8.ru.md) |
| Assembly graph, mates, materials | [v9 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v9.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v9.ru.md), [v10 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v10.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v10.ru.md), [v11 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.ru.md) |
| Assembly properties and fit | [Mass/inertia](https://github.com/rkfsociety/CADYX/blob/main/docs/assembly-mass.md), [discrete-pose fit](https://github.com/rkfsociety/CADYX/blob/main/docs/assembly-fit.md) |
| Geometry verification | [Engineering validation](https://github.com/rkfsociety/CADYX/blob/main/docs/engineering-validation.md), [model specifications](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/model-specifications.md), [project checks](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/project-checks.md) |
| Revision history and comparison | [Revision diff](https://github.com/rkfsociety/CADYX/blob/main/docs/revision-comparison.md) |
| PLY/scan reverse engineering | [Mesh-based scan-to-CAD](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/scan-reverse-engineering.md), [STL references](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/stl-reference.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/stl-reference.ru.md) |
| Point-only cloud cleanup and history | [Processing tools and persisted stages](https://github.com/rkfsociety/CADYX/blob/main/docs/point-cloud-processing.md) |
| Triangle-mesh cleanup and smoothing | [Agent mesh processing](https://github.com/rkfsociety/CADYX/blob/main/docs/mesh-processing.md) |
| Reconstruction datums, sections and support curves | [Mesh recognition](https://github.com/rkfsociety/CADYX/blob/main/docs/mesh-recognition.md) |
| Catalog and standard parts | [Standard-part presets](https://github.com/rkfsociety/CADYX/blob/main/docs/standard-part-catalog.md) |
| Backlog, not implemented feature list | [Sketch tool backlog](https://github.com/rkfsociety/CADYX/blob/main/docs/sketch-tools-backlog.md) |
| Revopoint scanner tooling | [Scanner README — EN, RU in progress](https://github.com/rkfsociety/CADYX/blob/main/tools/revopoint/README.md), [calibration notes RU/EN](https://github.com/rkfsociety/CADYX/blob/main/tools/revopoint/calibration/README.md) |

## Version history (not current-limit declarations)

- [Document v4](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v4.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v4.ru.md), [v5](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v5.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v5.ru.md), [v6](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v6.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v6.ru.md), [v7 EN](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v7.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v7.ru.md): successive sketch, geometry, import, and feature contracts.
- [Document v8](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v8.md): named parameters and rebuilds.
- [Document v9](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v9.md): assembly graph v1.
- [Document v10](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v10.md): assembly mates, graph v2.
- [Document v11](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.md) · [RU](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v11.ru.md): material records, graph v3.
- [Document v12](https://github.com/rkfsociety/CADYX/blob/main/.codex/docs/document-model-v12.md): current-schema entry point and [persistent work-plane frames](https://github.com/rkfsociety/CADYX/blob/main/docs/sketch-workplanes.md).

## Validation and scope

`GET /api/v1/agent/capabilities` discovers runtime routes and commands, and `GET /api/v1/agent/projects/{id}/inspection` supplies bounded read-only project inspection. Programmatic source/contract checks are in [CI](https://github.com/rkfsociety/CADYX/blob/main/.github/workflows/ci.yml). Tests that require Windows native OCCT/Open3D must run in the configured Windows environment. A source review or documentation-only commit **is not** evidence that native tests passed.

The [project roadmap](https://github.com/rkfsociety/CADYX/blob/main/.codex/roadmap.md), [architectural decisions](https://github.com/rkfsociety/CADYX/blob/main/.codex/decisions.md), and [memory](https://github.com/rkfsociety/CADYX/blob/main/.codex/memory.md) record history, design intent, and pending work; they must not be treated as a live capability inventory without cross-checking code.

## Language coverage

The README, this map, contribution guide, security policy and release readiness guide have Russian and English sections. Setup has separate RU/EN guides. GitHub Wiki is enabled and has RU/EN navigation with completed specification pairs; unfinished translations are explicitly marked. Complete remaining Russian counterparts and update the Wiki as they are ready. API identifiers, JSON keys, commands and paths stay unchanged. Agent rules and working memory are not user-facing localization.
