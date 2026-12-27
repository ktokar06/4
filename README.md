# Espresso UI test

Android-проект с UI-тестом на Espresso для проверки текста на главном экране приложения.

## Требования

- Android Studio или установленный Android SDK;
- JDK, совместимый с используемой версией Android Gradle Plugin;
- Android-эмулятор или подключённое устройство.

## Запуск тестов

Откройте проект в Android Studio и запустите тестовый класс `HomeScreenTest` на эмуляторе или устройстве.

Либо выполните из корня проекта:

```bash
./gradlew connectedDebugAndroidTest
```

Путь к Android SDK задайте локально в `local.properties` или через `ANDROID_HOME`/`ANDROID_SDK_ROOT`. Файл `local.properties` не следует добавлять в Git.
