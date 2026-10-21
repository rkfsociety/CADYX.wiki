# Document Model v12 / Документ модели v12

[Русский](#русский) · [English](#english)

## Русский

Текущая версия документа — **v12**, определённая в [`cadyx/migrations.py`](https://github.com/rkfsociety/CADYX/blob/main/cadyx/migrations.py). Версия оболочки проекта остаётся **v1**, графа сборки — **v3**. Номер схемы не является ревизией конкретного проекта: `expected_revision` должен соответствовать сохранённой ревизии этого проекта.

v12 добавляет сохраняемые рабочие плоскости эскизов YZ, CUSTOM и FACE, сохраняя прежние XY/XZ, локальные координаты и смещения. Каноническое описание полей, правил привязки к грани, миграции v11→v12 и ограничений операций находится в [контракте рабочих плоскостей](EN-docs-sketch-workplanes). Эта страница — входная точка текущей версии, не копия схемы.

Остальные действующие контракты:

- [Формат проекта и сохранение](EN-codex-docs-project-format-v1).
- [Геометрия, импорт и экспорт](EN-codex-docs-document-model-v7), [параметры и перестроение](EN-codex-docs-document-model-v8).
- [Граф сборки](EN-codex-docs-document-model-v9), [сопряжения](EN-codex-docs-document-model-v10), [материалы](EN-codex-docs-document-model-v11).
- [Карта текущих возможностей](Documentation-Map#русский).

Старые документы описывают контракт на момент введения; поздние версии и текущая реализация могут заменять их ограничения. Изменения модели проходят общий Command System с проверкой ревизии, блокировкой проекта и атомарным сохранением. Чтение и миграция в памяти сами по себе не переписывают пользовательские файлы.

## English

The current document version is **v12**, defined in [`cadyx/migrations.py`](https://github.com/rkfsociety/CADYX/blob/main/cadyx/migrations.py). The project envelope remains **v1** and the assembly graph remains **v3**. A schema version is distinct from a project revision: `expected_revision` must match that project's saved revision.

v12 adds persisted YZ, CUSTOM and FACE sketch work planes while preserving legacy XY/XZ sketches, local coordinates and offsets. The authoritative field definitions, face-attachment rules, v11→v12 migration and operation limitations live in the [work-plane contract](EN-docs-sketch-workplanes). This page is the current-version entry point rather than a duplicate schema.

Other applicable contracts:

- [Project format and persistence](EN-codex-docs-project-format-v1).
- [Geometry, import and export](EN-codex-docs-document-model-v7), [parameters and rebuilds](EN-codex-docs-document-model-v8).
- [Assembly graph](EN-codex-docs-document-model-v9), [mates](EN-codex-docs-document-model-v10), [materials](EN-codex-docs-document-model-v11).
- [Current capability map](Documentation-Map#english).

Older documents describe introduction-era contracts; later versions and the current implementation may supersede their limitations. Model mutations use the shared Command System with revision checks, a project edit lease and atomic persistence. Reading and in-memory migration alone do not rewrite user files.
