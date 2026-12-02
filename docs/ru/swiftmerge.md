# Swift Merge

**Версия 1.0.0** · **Лицензия:** Fab Standard License (см. `LICENSE.txt`)

> **Честная область применения:** Swift Merge — это детерминированный **недеструктивный запекатель мешей и материалов, маршрутизатор сцены и рантайм-сборщик модульных скелетных мешей** для Unreal Engine 5.5+. Он хранит каждый рецепт слияния как источник истины, разделяет несовместимые шейдерные домены перед запеканием атласов, калибрует технические каналы текстур (нормали BC5 и линейные ORM), переводит повторяющиеся пропсы в HISM с отменой слияния в 1 клик (Unmerge) и явно обрабатывает ограничения `FSkeletalMeshMerge` (Morph Targets и Chaos Cloth) с реальным резервным режимом `LeaderPose` вместо того, чтобы молча их удалять.

Swift Merge поставляется в виде двух чистых модулей — **`SwiftMergeRuntime`** (100% без зависимостей от редактора, проверен для Shipping-сборок) и **`SwiftMergeEditor`** (`LoadingPhase: Default`) — без каких-либо зависимостей от других плагинов (`"Plugins": []`). Он открывается отдельно через **`Window > Swift Merge`** и автоматически добавляется в общий хаб **Swift Suite** (`SortOrder = 4`), если установлен вместе со Swift Clean, Swift Pack или Swift Perf.

- **Модули:** `SwiftMergeRuntime` (`Runtime`, `Default`) + `SwiftMergeEditor` (`Editor`, `Default`)
- **Зависимости от плагинов:** отсутствуют (`"Plugins": []`)
- **Интерфейс:** хаб Swift Suite (`SortOrder = 4`) + `Window > Swift Merge` (изменяемая разделённая компоновка: *Recipe Baker*, *Scene Router* и *Runtime Assembler*)
- **Командлет для CI:** `-run=SwiftMergeBake`
- **Данные:** `Saved/SwiftMergeBackups/` (резервные копии перед перезаписью), `Saved/SwiftMergeBakeReport.md` (отчёт CI)

---

## Требования

- Unreal Engine **5.5+** (Win64 проверено с `RunUAT BuildPlugin -StrictIncludes` для `UnrealEditor Development`, `UnrealGame Development` и `UnrealGame Shipping`).
- Проект C++ или Blueprint (Visual Studio 2022 + инструментарий UE C++ при сборке из исходного кода).
- Система контроля версий необязательна; SVN, Perforce и Git обрабатываются через API активного провайдера Unreal (fail-closed предпроверка; автоматические коммиты никогда не выполняются).

---

## Установка

### Из Fab

1. Добавьте **Swift Merge** в библиотеку и установите его для Unreal Engine 5.5.
2. Включите **Swift Merge** в **Edit > Plugins** и перезапустите редактор.

### Из исходного кода

1. Распакуйте папку `SwiftMerge/` в `<YourProject>/Plugins/SwiftMerge/`.
2. Включите **Swift Merge** в **Edit > Plugins** и перезапустите редактор.
3. Соберите цели редактора и игры вашего проекта, если будет предложено.

---

## Недеструктивные рецепты (`USwiftMergeRecipe`)

В Swift Merge **`USwiftMergeRecipe`** (`UPrimaryDataAsset`) выступает **единым источником истины**. Запечённые меши, материалы и текстурные атласы — это воспроизводимые артефакты, которые можно перегенерировать в любой момент в редакторе или в автономном CI.

### Создание рецепта

- **Content Browser:** ПКМ → **Miscellaneous → Data Asset** → выберите **`SwiftMerge Recipe`**.
- **Из выделения на уровне:** выделите акторы Static Mesh во вьюпорте, откройте **`Window > Swift Merge → Recipe Baker`** и нажмите **Create from Selection**. Swift Merge отцентрирует трансформации относительно пивота группы и автоматически заполнит `Sources`.

### Основные поля рецепта

| Раздел | Свойство | Назначение |
| --- | --- | --- |
| **Recipe** | `DisplayName` | Читаемое имя, отображаемое во вкладке Recipes и отчётах CI. |
| **Sources** | `StaticMesh` / `SkeletalMesh`, `RelativeTransform`, `MaterialSlotOverride`, `MaterialOverride`, `bInclude` | Исходные элементы для запекания или модульной сборки. Отключённые элементы (`bInclude = false`) исключаются из валидации, подсчётов и запекания. |
| **Settings** | `Route` (`Auto` / `MeshMerge` / `Instancing`), `OutputMode` (`NewAsset` / `ReplaceInPlace` / `PreviewOnly`) | Верхнеуровневая стратегия слияния и режим вывода. |
| **Materials** | `bMergeMaterials`, `bGenerateAtlas`, `bSplitByDomain`, `NormalPolicy` (`NormalizeAndBC5` / `PreserveSource` / `Recompute`), `TargetTexelDensity` | Управляет генерацией атласов, разделением по доменам и калибровкой каналов. |
| **UV** | `AtlasSize` (64–8192, по умолчанию `2048`), `PaddingPixels` (по умолчанию `4`), `bGenerateLightmapUV`, `TargetUVChannel`, `bAllowRotation` | Разрешение атласа, отступы между UV-островами и опциональная генерация UV для карт освещения (lightmap). |
| **Geometry** | `bAllowNanite`, `bMergePhysicsData`, `bCreateHISM`, `bRequireCompatibleSkeleton` | Правила слияния геометрии и использования Nanite. |
| **Output** | `OutputPath` (`/Game/...`), `AssetName`, `bOverwriteExisting`, `bSaveAssets`, `bCreateNanite` | Целевой длинный путь пакета и поведение при перезаписи/сохранении. |
| **MaterialRules** | `SourceSlot`, `TargetSlot`, `OverrideMaterial`, `Domain`, `bSRGB`, `bPreserveAlpha` | Явные переопределения по слотам и ограничения доменов. |
| **Skeletal** | `CommonSkeleton`, `PhysicsAssetOverride`, `AnimInstanceClass` | Общий скелет, переопределение Physics Asset и AnimBP для скелетных сборок. |

### Предварительная валидация (`ValidateRecipe`)

Перед запеканием или запуском CI метод `USwiftMergeRecipe::ValidateRecipe()` проверяет:
- Существует как минимум один включённый (`bInclude = true`) исходный элемент, и в рецепте указаны только `StaticMesh` или только `SkeletalMesh`.
- Для скелетных рецептов назначен `CommonSkeleton`, если `bRequireCompatibleSkeleton` установлен в true.
- `OutputPath` является корректным длинным путём пакета (`FPackageName::IsValidLongPackageName`), а `AssetName` содержит только безопасные символы.
- Конфликтующие настройки (`bCreateHISM = true` вместе с `Route = MeshMerge`) блокируются ещё до обращения к ассетам.

---

## Запекание с разделением по доменам и калибровка каналов (BC5 и линейные ORM)

### Автоматическое разделение шейдерных доменов

Когда `bSplitByDomain = true` (по умолчанию), Swift Merge проверяет каждый `UMaterialInterface` (`BlendMode`, `ShadingModels`, `TwoSided`, `MaterialUsesWorldPositionOffset_GameThread()` и Pixel Depth Offset) и распределяет источники по чистым группам доменов:

| Домен | Суффикс (при нескольких доменах) | Совместим с Nanite? |
| --- | --- | --- |
| `Opaque` | `_Opaque` | Да (если правила WPO/PDO не запрещают) |
| `Masked` | `_Masked` | Оценивается по флагам шейдера |
| `Translucent` | `_Translucent` | Нет (автоматически остаётся без Nanite) |
| `Cloth` | `_Cloth` | Нет |
| `Other` (Subsurface / TwoSided / WPO / PDO) | `_Other` | Оценивается по флагам шейдера |

Каждый домен создаёт детерминированный выходной пакет через `IMeshMergeUtilities::MergeComponentsToStaticMesh` движка Unreal и выводит отчёт по числу draw calls до/после, слотам материалов, откалиброванным текстурам, предупреждениям и длительности операции.

### Калибровка технических каналов

Каждая запечённая текстура атласа проходит через `SwiftMergeChannelCalibrator` и дожидается завершения `FTextureCompilingManager::Get().FinishCompilation()` перед сохранением:

| Канал | Сжатие | `SRGB` | Сжатие с потерями | Обработка |
| --- | --- | --- | --- | --- |
| **BaseColor / Emissive** | Платформенный цвет (BC7/BC1/BC3) | `true` | По умолчанию | Сохраняется как цвет; альфа-канал сохраняется при необходимости. |
| **Normal** | `TC_Normalmap` (BC5) | **`false`** | **`TLCA_None`** | Декодирует тангентные RG → восстанавливает Z → ренормализует до единичной длины → чисто кодирует с расширением краёв UV (gutter dilation). |
| **ORM / ARM** (`R=AO, G=Roughness, B=Metallic`) | `TC_Masks` | **`false`** | **`TLCA_None`** | Упаковывает линейные каналы масок без сдвига гаммы sRGB и применяет расширение краёв UV для предотвращения просачивания на мип-уровнях. |
| **Opacity / OpacityMask** | `TC_Grayscale` | **`false`** | **`TLCA_None`** | Сохраняется строго линейной одноканальной маской. |

### Dry Run, резервные копии и система контроля версий

- **Dry Run:** валидирует рецепт и показывает план разделения доменов, не изменяя и не помечая ассеты как грязные.
- **Автоматические резервные копии:** копирует существующие пакеты в `Saved/SwiftMergeBackups/<Timestamp>/` перед перезаписью.
- **Fail-Closed система контроля версий:** берёт на изменение существующие пакеты (`FCheckOut`), помечает новые пакеты для добавления (`MarkForAdd`), блокирует оффлайн-, устаревшие, конфликтные и заблокированные файлы, а также активные сессии PIE/GC/Save, и никогда не коммитит автоматически.

---

## Маршрутизатор сцены: HISM, Mesh Merge или Keep Nanite (+ Unmerge в 1 клик)

Откройте **`Window > Swift Merge → Scene Router`**, выделите акторы в Level Editor и нажмите **Analyze Selection**. Swift Merge оценивает количество экземпляров, флаги Nanite, покрашенные цвета вершин (`FStaticMeshComponentLODInfo::OverrideVertexColors`) и домены материалов:

| Паттерн сцены | Рекомендуемый маршрут | Почему |
| --- | --- | --- |
| Повторяющиеся одинаковые Static Mesh (количество ≥ порога, по умолчанию `3`) | **HISM** | Преобразует в `UHierarchicalInstancedStaticMeshComponent`, сохраняя поэкземплярное отсечение и совместимость с Nanite. |
| Различные Static Mesh без Nanite | **Mesh Merge** | Объединяет draw calls и слоты материалов через недеструктивный `USwiftMergeRecipe`. |
| Небольшое количество Static Mesh с Nanite | **Keep Nanite** | Сохраняет виртуализированную геометрию Nanite без накладных расходов на слияние. |
| Акторы Skeletal Mesh | **Runtime Assembler** | Статическое слияние/HISM не применимо; используйте `USwiftModularMergeComponent`. |
| Акторы с покраской вершин или пограничные случаи | **Review** | Помечает пользовательскую поэкземплярную покраску вершин перед применением изменений. |

### Недеструктивный HISM и Unmerge в 1 клик

1. **Preview HISM:** предпросмотр только для чтения через `IMeshMergeUtilities` (никогда не изменяет мир).
2. **Apply HISM (Keep Originals):** выполняется внутри одной `FScopedTransaction` (полная поддержка Undo/Redo через **Ctrl+Z**). Создаёт HISM-актор с тегом `SwiftMerge_HISMGroup` и скрывает оригиналы с тегом **`SwiftMerge_HiddenOriginal`**, не удаляя их.
3. **Unmerge в 1 клик (`UnmergeHiddenOriginals`):** восстанавливает все скрытые оригиналы и удаляет сгенерированные HISM-акторы в одной отменяемой транзакции.
4. **Create from Selection *(в Recipe Baker)*:** преобразует выделенные акторы Static Mesh напрямую в отцентрированный по пивоту `USwiftMergeRecipe`.

---

## Рантайм-сборщик модульных мешей (`USwiftModularMergeComponent`) и мультиплеер

**`USwiftModularMergeComponent`** (`SwiftMergeRuntime`) собирает модульные части `USkeletalMesh` в рантайме с серверной авторитативной репликацией, общим для мира кэшем VRAM и пересборкой в рамках бюджета кадра:

```cpp
// Server-authoritative slot updates (replicated to all clients via OnRep_Parts)
ModularMerge->SetPartBySlot(TEXT("Body"), BaseBodyMesh, {});
ModularMerge->SetPartBySlot(TEXT("Helmet"), SteelHelmetMesh, { GoldTrimMaterial });
ModularMerge->SetPartBySlot(TEXT("Backpack"), PackMesh, {}, TEXT("spine_03"));

ModularMerge->RemovePartBySlot(TEXT("Helmet"));
ModularMerge->ApplySkeletalRecipe(KnightLoadoutRecipe);
ModularMerge->OnMergeCompleted.AddDynamic(this, &AMyCharacter::OnCharacterMerged);
```

### Ключевые возможности рантайма

- **Общий для мира LRU-кэш (`USwiftMergeCacheSubsystem`):** `bUseSharedCache = true`, `MaxCacheEntries = 64`. Одинаковые комплекты снаряжения у разных NPC разделяют **1 объединённый `USkeletalMesh` в VRAM**.
- **Бюджет пересборок на кадр:** `bUseFrameBudget = true`, `MaxRebuildsPerFrame = 2`. Массовый спавн NPC плавно распределяется по тикам в Game Thread без фризов.
- **Усиление репликации:** ограничение `MaxReplicatedParts = 64` и дедупликация пустых обновлений через `FSwiftMergePart::operator==`.
- **Быстрый путь для выделенного сервера:** `bSkipMeshMergeOnDedicatedServer = true` пропускает слияние GPU-мешей, сохраняя базовый скелет и `UPhysicsAsset`.
- **Масштабируемость и аксессуары на сокетах:** `StripTopLODs` с безопасным ограничением по скомпилированным `LODRenderData`, а также управляемые дочерние компоненты с `AttachSocket` + `RelativeTransform` для жёстких аксессуаров.
- **Безопасное завершение работы:** `EndPlay` / `OnUnregister` отменяют ожидающие таймеры, убирают запланированные пересборки из очереди и уничтожают управляемые дочерние компоненты.

---

## Явные политики для Morph Target и Chaos Cloth

Штатный `FSkeletalMeshMerge` в Unreal не сохраняет Morph Targets и Chaos Cloth. `USwiftModularMergeComponent` проверяет каждую объединяемую часть (`GetMorphTargets()` и `HasActiveClothingAssets() || GetMeshClothingAssets()`) и применяет явные политики:

| Свойство политики | Вариант | Поведение |
| --- | --- | --- |
| `MorphPolicy` / `ClothPolicy` | **`RejectMerge`** *(по умолчанию)* | Завершается явной ошибкой с понятным `LastError` и вызовом `OnMergeCompleted(false, ...)`. |
| `MorphPolicy` / `ClothPolicy` | **`FallbackToParts`** | **Настоящий резервный режим в рантайме:** назначает часть 0 ведущей позой на `TargetMeshComponent` и создаёт управляемые ведомые `USkeletalMeshComponent` через **`SetLeaderPoseComponent(TargetMeshComponent)`**, полностью сохраняя и Morph Targets, и Chaos Cloth (`RuntimeMode == FallbackParts`). |
| `MorphPolicy` / `ClothPolicy` | **`IgnoreMorphTargets`** / **`IgnoreClothing`** | Явное согласие всё равно выполнить слияние (выводит предупреждение в лог о том, что морфы/ткань не сохранятся). |

---

## Автономный командлет для CI (`-run=SwiftMergeBake`)

```powershell
# Validate all recipes in CI without modifying assets
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -AllRecipes -DryRun -FailOnWarning `
  -Report="<Path>\Saved\SwiftMergeBakeReport.md" `
  -NullRHI -Unattended -NoSplash -NoSound

# Re-bake a specific Static Mesh recipe headlessly
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -run=SwiftMergeBake -Recipe="/Game/Recipes/DA_Props_Courtyard.DA_Props_Courtyard" `
  -NullRHI -Unattended -NoSplash -NoSound
```

| Флаг | Описание |
| --- | --- |
| `-Recipe=/Game/Path/To/Asset` | Выбирает один конкретный `USwiftMergeRecipe`. |
| `-AllRecipes` | Сканирует Asset Registry и обрабатывает каждый `USwiftMergeRecipe`. |
| `-DryRun` | Выполняет валидацию и планирует домены без записи ассетов. |
| `-FailOnWarning` | Завершается с кодом `1`, если какое-либо запекание выдаёт предупреждения. |
| `-Report=<Path>` | Записывает отчёт Markdown (по умолчанию `Saved/SwiftMergeBakeReport.md`). |

Возвращает **`0`** при чистой валидации/запекании и **`1`** при отсутствии аргументов, ошибках загрузки/валидации/запекания, ошибке записи отчёта или наличии предупреждений при `-FailOnWarning`.

---

## Автоматические тесты

Swift Merge включает **14 тестов Unreal Automation** (`SwiftMerge.*`, только для редактора — ни одного тестового класса в Shipping):

```powershell
UnrealEditor-Cmd.exe "<Path>\YourProject.uproject" `
  -ExecCmds="Automation RunTests SwiftMerge;Quit" `
  -NullRHI -Unattended -NoSplash -NoSound -StdOut -FullStdOutLogOutput
```

---

## Известные ограничения (1.0.0)

- Мультидоменные запекания Static Mesh создают по одному Static Mesh на домен (`_Opaque`, `_Masked`, `_Translucent` и т. д.), вместо того чтобы принудительно объединять несовместимые режимы смешивания в один атлас.
- Слияния скелетных мешей выполняются на Game Thread с использованием общего LRU-кэша `USwiftMergeCacheSubsystem` и бюджета пересборок на кадр вместо небезопасного фонового выделения `UObject`.
- Запекание материалов и атласов работает только в редакторе и CI; рантайм сосредоточен на сборке скелетных мешей и резервном режиме `LeaderPose`.
- Плагин никогда не коммитит автоматически в систему контроля версий.

---

## Поддержка

Используйте страницу продукта на Fab или [amarante.dev](https://www.amarante.dev/), чтобы сообщать о проблемах. Укажите версию Unreal Engine, целевую платформу, провайдер системы контроля версий и приложите экспортированный отчёт `Saved/SwiftMergeBakeReport.md`, если применимо.

## Лицензия

Swift Merge распространяется по **Fab Standard License**. См. `LICENSE.txt` в плагине и полные условия на <https://www.fab.com/legal>.

## Конфиденциальность

Swift Merge не собирает телеметрию и не выполняет собственных сетевых запросов. Всё запекание, маршрутизация и сборка в рантайме выполняются локально; операции системы контроля версий выполняются исключительно через настроенный в вашем проекте провайдер Unreal Engine.

## История изменений

### 1.0.0

- Первый выпуск на Fab для Unreal Engine 5.5+ (`SwiftMergeRuntime` + `SwiftMergeEditor`).
- Недеструктивный конвейер `USwiftMergeRecipe` с разделением шейдерных доменов, калибровкой каналов нормалей BC5 и линейных ORM, Dry Run, резервными копиями и fail-closed системой контроля версий.
- Маршрутизатор сцены (`HISM`, `MeshMerge`, `KeepNanite`, `RuntimeAssembler`) с отменяемым HISM и `Unmerge / Restore` в 1 клик.
- Реплицируемый `USwiftModularMergeComponent` с общим LRU-кэшем `USwiftMergeCacheSubsystem`, бюджетом пересборок на кадр, явными политиками Morph/Cloth (`FallbackToParts` через `LeaderPose`) и автономным CI-командлетом `-run=SwiftMergeBake`.
