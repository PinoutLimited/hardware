[EN](./README.md) | [RU](./README.ru.md)

Что бы самостоятельно скомпилировать прошивку из оригинального репозитория Tasmota используйте команду
pio run -e em-esp32s3 -e es-sds-esp8266 -e ir-esp32 -e ir-esp32c6 -e sws-1g-e-esp32 -e sws-2g-e-esp32

## IR Remote (ESP32): официальный Tasmota IR и наш шаблон

На IR Remote ставится официальная сборка Tasmota IR, отдельная прошивка не нужна.

В наборе — собранный прибор: плата в корпусе с шестью выводными ИК-светодиодами по краю и внешней Wi-Fi-антенной. Голая плата без этих светодиодов умеет только принимать ИК.

1. Подключите плату по USB-C. На ней USB-последовательный мост (CH340) с автосбросом, кнопку Boot держать не нужно.
2. Запишите `tasmota32-ir.factory.bin` через официальный [веб-установщик Tasmota](https://tasmota.github.io/install/) (вариант **Tasmota32 IR**) или через esptool:
   ```bash
   python -m esptool --port <PORT> --chip esp32 --baud 921600 write_flash 0x0 tasmota32-ir.factory.bin
   ```
   Файл: https://ota.tasmota.com/tasmota32/release/tasmota32-ir.factory.bin
3. Подключитесь к точке доступа платы `tasmota-XXXXXX`, откройте http://192.168.4.1 и подключите плату к своей Wi-Fi.
4. В **Configuration → Template** вставьте шаблон и отметьте **Activate**:
   ```json
   {"NAME":"Robonomics IR remote","GPIO":[1,1,1,1,1056,1088,1,1,1,1,1,1,1,1,1,1,0,1,1,1,0,1,1,1,0,0,0,0,1,1,1,1,1,0,0,1],"FLAG":0,"BASE":1}
   ```
   GPIO4 управляет ИК-светодиодами, GPIO5 — ИК-приёмник.
5. Проверка в **Console**: направьте любой пульт на плату и нажмите кнопку, Tasmota напишет `IrReceived`. Отправка: `IRsend` для телевизоров и `IRhvac` для кондиционеров, например `IRhvac {"Vendor":"GREE","Power":"On","Mode":"Cool","Temp":24}`.

Раздел **Configuration** в конце страницы (скрипт отправки в Robonomics) — для Energy Monitor.

# Инструкция по прошивке устройств Robonomics Hardware
## На русском языке

### 1. Установка ESPTool
1. Скачайте последнюю версию утилиты `esptool` с [официального репозитория](https://github.com/espressif/esptool/releases).
2. Распакуйте архив в отдельную папку.

### 2. Подготовка прошивки
1. Загрузите актуальную версию прошивки для вашего устройства с [релизов Robonomics Hardware](https://github.com/PinoutLimited/hardware/releases).
2. Поместите файл прошивки (например, `em-esp32c6.factory.bin`) в папку с `esptool`.

### 3. Подключение устройства
1. Зажмите кнопку **Boot** на плате устройства.
2. Подключите устройство к компьютеру через USB-C.
3. Отпустите кнопку **Boot** после подключения.

### 4. Определение COM-порта
- **Windows**: Используйте Диспетчер устройств (порт будет обозначен как `COMXX`, например `COM3`).
- **Linux/Mac**: Используйте команду `ls /dev/tty*` для поиска порта (обычно `/dev/ttyUSB0` или `/dev/ttyACM0`).

### 5. Очистка памяти
Выполните в командной строке:
```bash
esptool.exe --port <COM_PORT> erase_flash
```
Пример для COM3:
```bash
esptool.exe --port COM3 erase_flash
```

### 6. Запись прошивки
Используйте команду в соответствии с вашим устройством:

| Устройство           | Команда                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Robo-EM-ESP32C6      | `esptool.exe --port <COM_PORT> --chip esp32c6 --baud 921600 write_flash 0x0 em-esp32c6.factory.bin` |
| Robo-ES-SDS-ESP8266  | `esptool.exe --port <COM_PORT> --chip esp8266 --baud 460800 write_flash 0x0 es-sds-esp8266.bin`    |
| Robo-IR-ESP32        | `esptool.exe --port <COM_PORT> --chip esp32 --baud 921600 write_flash 0x0 ir-esp32.bin`            |

### 7. Завершение
1. После успешной записи перезагрузите устройство.
2. Настройте устройство через веб-интерфейс Tasmota.

### Примечания / Notes
- Для ESP32-C6 и ESP32-S3 используйте `--baud 921600`. Для ESP8266 — `--baud 460800`.
- Если возникли ошибки, попробуйте снизить скорость (`--baud 115200`).
- Для Linux/Mac замените `esptool.exe` на `python -m esptool`.

## Конфигурация
### 1. Создание скрипта
В веб-интерфейсе Tasmota перейдите в `Tools > Manage File System` и создайте новый файл с именем `/autoexec.be`.

### 2. Вставка содержимого скрипта
Скопируйте содержимое файла [robonomics_send.be](https://github.com/LoSk-p/esp-robonomics-client/blob/main/examples/Tasmota_driver/robonomics_send.be) и вставьте его в только что созданный файл `autoexec.be`.

### 3. Сохранение и перезапуск
Нажмите кнопку `Save`. Затем вернитесь в главное меню и нажмите `Restart`. После перезапуска в главном меню появится новая кнопка c надписью `Robonomics Sending Config`.

### 4. Настройка Robonomics
Адрес Robonomics вашего счётчика энергии отображается в верхней части страницы `Configure Robonomics`.
Если вы хотите использовать RWS, отметьте опцию `Use RWS` и введите адрес вашего владельца подписки в поле `RWS Owner`.
Не забудьте добавить адрес счётчика энергии в список устройств RWS под вашей учётной записью владельца.