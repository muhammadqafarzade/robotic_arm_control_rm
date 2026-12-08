# Манипулятор: пульт + прошивка

- `arduino/arm_control/arm_control.ino` — прошивка (Arduino + PCA9685 + шаговик + HC-06)
- `www/index.html` — интерфейс (работает и в браузере как демо)
- `config.xml` + `.github/workflows/build-apk.yml` — сборка APK в облаке GitHub

## Как получить APK
1. Создай на github.com пустой репозиторий, загрузи в него всё содержимое этой папки (Add file → Upload files, вместе с папкой `.github`).
2. Вкладка Actions → Build APK → дождись зелёной галочки (5–8 минут).
3. Внутри запуска скачай артефакт `arm-control-apk`, распакуй, поставь `app-debug.apk` на телефон (разреши установку из неизвестных источников).
4. Спарь HC-06 в настройках Bluetooth телефона (PIN 1234 или 0000), открой приложение → «Bluetooth» → выбери HC-06.

Демо без Bluetooth: просто открой `www/index.html` в браузере.
