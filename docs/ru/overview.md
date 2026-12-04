Swift — это семейство плагинов только для редактора для **Unreal Engine 5.5-5.8**; SwiftClean также проверен на **5.7** и **5.8**. Каждый плагин решает одну переиспользуемую задачу внутри общего проекта `SwiftDev`. Плагины находятся в `SwiftDev/Plugins/Swift<Name>` и объединены общим хабом **Swift Suite**.

## Плагины

| Плагин | Роль | Статус |
| --- | --- | --- |
| [Swift Clean](/docs/swift/swiftclean) | Поиск осиротевших ассетов, восстанавливаемая корзина, поиск дубликатов и аудит путей | Доступен |
| [Swift Pack](/docs/swift/swiftpack) | Оптимизатор ассетов и кука | Доступен |
| [Swift Perf](/docs/swift/swiftperf) | Профайлер сцены для Lumen/VSM, Nanite, материалов, простаивающего Tick и коллизий | Доступен |
| [Swift Merge](/docs/swift/swiftmerge) | Неразрушающий бейкер мешей и материалов, калибровка BC5/ORM, роутер HISM/Nanite и модульный скелетный сборщик для рантайма (`Runtime + Editor`) | Доступен |
| [Swift Scheme](/docs/swift/swiftscheme) | Переиспользуемые схемы узлов с векторным предпросмотром, вставкой/заменой и drag-and-drop | Доступно |
| Swift Data | Массовый редактор DataAsset и таблиц | Запланирован |
| Swift Lock | Оверлей системы контроля версий во вьюпорте | Запланирован |

## Swift Suite

Хаб открывается через **Window > Swift Clean**, **Window > Swift Pack**, **Window > Swift Perf** или **Window > Swift Merge** и содержит по одному фиксированному слоту на каждый официальный плагин:

1. **Swift Clean** — очистка проекта и ассетов.
2. **Swift Pack** — оптимизатор ассетов и кука.
3. **Swift Perf** — профайлер сцены и Lumen.
4. **Swift Merge** — неразрушающий бейкер мешей и материалов.
5. **Swift Data** — массовый редактор DataAsset и таблиц.
6. **Swift Lock** — оверлей системы контроля версий во вьюпорте.
7. **Swift Scheme** - Библиотека схем узлов.

Установленные плагины доступны для выбора. Отсутствующие плагины остаются видимыми, но неактивными, со значком замка и подсказкой. Хаб обновляется при регистрации или отмене регистрации функции.

## Требования

- Unreal Engine 5.5-5.8 (SwiftClean: 5.5, 5.7 и 5.8; Swift Scheme: 5.6, 5.7 и 5.8)
- Редактор Windows
- Visual Studio 2022 с инструментами C++ для UE
- Система контроля версий необязательна; SVN, Perforce и Git используются через API провайдера движка

## Сборка

```powershell
& "E:\Softwares\Engines\UE5\UE_5.5\Engine\Build\BatchFiles\Build.bat" `
  SwiftDevEditor Win64 Development `
  -Project="F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -WaitMutex -NoHotReloadFromIDE -NoUBA -NoUBALocal
```

## Тесты

Откройте редактор и запустите `SwiftClean.*` или `SwiftPack.*` в Session Frontend либо запустите их без интерфейса. Для SwiftPack замените `SwiftClean` на `SwiftPack` в команде ниже:

```powershell
UnrealEditor-Cmd.exe "F:\Projects\UE\5.5\Swift\SwiftDev\SwiftDev.uproject" `
  -ExecCmds="Automation RunTests SwiftClean; Quit" `
  -unattended -nopause -nosplash -nullrhi -log
```

## Соглашения

- Код проекта, комментарии, логи и интерфейс — на английском.
- Плагины работают только в редакторе и находятся в `SwiftDev/Plugins/Swift<Name>`.
- Данные корзины хранятся вне `Content/`, в `SwiftDev/Saved/SwiftCleanTrash/`.
- Тестовый контент новых плагинов размещается в `SwiftDev/Content/Test/<Plugin>/`.

## Репозиторий

Документация, задачи и релизы: [github.com/breno-777/swift-ue5-docs](https://github.com/breno-777/swift-ue5-docs).
