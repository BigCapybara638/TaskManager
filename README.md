# TaskManager

Менеджер задач для **Android, iOS и Desktop** на Kotlin Multiplatform. После входа пользователь создаёт категории, добавляет задачи, меняет их описание и отмечает выполненные.

## Что разделяют три клиента

**50 из 59 Kotlin-файлов** в `composeApp/src` лежат в [commonMain](composeApp/src/commonMain). Остальные 9 распределены поровну между [androidMain](composeApp/src/androidMain), [iosMain](composeApp/src/iosMain) и [jvmMain](composeApp/src/jvmMain). Подсчёт относится к файлам `.kt`, без Swift, ресурсов и Gradle-скриптов.

| Задача | Реализация |
| --- | --- |
| Выбрать стартовый экран по состоянию сессии | [App.kt](composeApp/src/commonMain/kotlin/com/example/testkmp/App.kt) |
| Обновить список задач отдельно от списка категорий | [HomeViewModel.kt](composeApp/src/commonMain/kotlin/com/example/testkmp/presentation/HomeViewModel.kt) — два потока `tasksState` и `dataState` |
| Сохранить изменения | [DatabaseRepositoryImpl.kt](composeApp/src/commonMain/kotlin/com/example/testkmp/data/repositories/DatabaseRepositoryImpl.kt) — запросы к таблицам `tasks` и `categories` через Supabase |
| Подключить HTTP-клиент | [HttpClientEngine.kt](composeApp/src/commonMain/kotlin/com/example/testkmp/data/network/HttpClientEngine.kt) и реализации для [Android](composeApp/src/androidMain/kotlin/com/example/testkmp/data/network/HttpClientEngine.android.kt), [iOS](composeApp/src/iosMain/kotlin/com/example/testkmp/data/network/HttpClientEngine.ios.kt) и [JVM](composeApp/src/jvmMain/kotlin/com/example/testkmp/data/network/HttpClientEngine.jvm.kt) |

## Запуск

1. Откройте корень проекта в Android Studio с JDK 17. Параметры платформ описаны в [сборке модуля](composeApp/build.gradle.kts).
2. Для входа и работы с данными настройте собственный проект Supabase в [SupabaseClient.kt](composeApp/src/commonMain/kotlin/com/example/testkmp/data/SupabaseClient.kt). Сверьте схему с [Task.kt](composeApp/src/commonMain/kotlin/com/example/testkmp/domain/models/Task.kt) и [Categories.kt](composeApp/src/commonMain/kotlin/com/example/testkmp/domain/models/Categories.kt). Готовых SQL-миграций в репозитории нет. Для функций GigaChat потребуется отдельное подключение.
3. Выберите платформу.

| Платформа | Команда из корня проекта |
| --- | --- |
| Desktop | `./gradlew :composeApp:run` |
| Android | `./gradlew :composeApp:assembleDebug` либо запуск из Android Studio |
| iOS | На macOS откройте `iosApp/iosApp.xcodeproj` в Xcode и выберите устройство или симулятор Apple Silicon |

В Windows используйте `.\gradlew.bat` вместо `./gradlew`.

**Проверка синхронизации.** Создайте категорию и задачу на одном клиенте. Отметьте задачу выполненной, войдите под той же учётной записью на другом клиенте и заново загрузите список. Проверьте категорию и статус задачи.
