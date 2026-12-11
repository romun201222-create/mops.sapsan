МОПС СИМУЛЯТОР: САПСАН — Android project

В проекте:
- HTML5-игра в app/src/main/assets/index.html
- Android WebView оболочка
- сохранение косточек и улучшений
- GitHub Actions workflow для автоматической сборки APK

Сборка локально:
1. Установи Android Studio на компьютер.
2. Открой эту папку через File > Open.
3. Дождись синхронизации Gradle.
4. Выполни Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK будет в app/build/outputs/apk/debug/app-debug.apk.

Автоматическая сборка через GitHub:
1. Создай новый репозиторий на GitHub.
2. Загрузи туда содержимое этой папки (не сам ZIP).
3. Открой вкладку Actions и запусти workflow "Build Android APK"
   (или он запустится после push в main/master).
4. Открой завершённый запуск workflow и скачай artifact
   "Mops-Sapsan-debug-apk". Внутри будет app-debug.apk.

Важно:
В текущей среде нет Android SDK/Gradle, поэтому сам APK здесь не был скомпилирован.
Архив содержит готовый исходный проект и автоматизацию сборки.
