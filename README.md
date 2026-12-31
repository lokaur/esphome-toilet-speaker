# Колонка в санузле на ESP32-S3

## 1. Установка ESPHome

Требуется Homebrew.

```bash
brew update
brew install esphome
```

Проверить установку:

```bash
esphome version
```

## 2. Подготовка проекта

Создать локальный `secrets.yaml` в папке с конфигурацией ESPHome:

```yaml
wifi_ssid: "ИМЯ_WIFI"
wifi_password: "ПАРОЛЬ_WIFI"
```

## 3. Проверка конфигурации

```bash
esphome config toilet-speaker.yaml
```

## 4. Первая прошивка через USB

1. Отключить питание ESP32.
2. Зажать **BOOT**.
3. Не отпуская BOOT, нажать и отпустить **RST** (или EN).
4. Отпустить BOOT.

Найти порт:

```bash
ls /dev/cu.*
```

Запустить прошивку:

```bash
esphome run toilet-speaker.yaml --device /dev/cu.usbmodem<ПОРТ>
```

## 5. Обновление по Wi-Fi

После первой успешной прошивки USB больше не нужен.

```bash
esphome run toilet-speaker.yaml --device toilet-speaker.local
```

Если имя не разрешается, можно указать IP-адрес ESP32:

```bash
esphome run toilet-speaker.yaml --device 192.168.1.X
```

## 6. Просмотр логов

```bash
esphome logs toilet-speaker.yaml --device toilet-speaker.local
```