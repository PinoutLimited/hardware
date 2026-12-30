# Настройки Meshtastic для Altruist LoRa Backpack

Altruist LoRa Backpack — аксессуар для Altruist Urban, в разработке, для
оценки. Внутри Heltec WiFi LoRa 32 V4-R8 с OLED и штатной прошивкой
Meshtastic. Настройки лежат в файле
[`config/backpack-meshtastic.yaml`](../config/backpack-meshtastic.yaml): в нём
только то, что отличается от заводских значений Meshtastic.

| Что | Значение | Почему |
| --- | --- | --- |
| Канал | заводской, LongFast | в файле его нет, он остаётся после чистой прошивки |
| `lora.tx_power` | 17 дБм | потолок до замера антенны; где регион разрешает меньше, прошивка снизит сама |
| `serial` | `PROTO`, 115200, RXD 48, TXD 47 | по этому UART Urban передаёт измерения |
| `lora.region` | в файле нет | задаётся под страну, где прибор будет работать |

## Как применить

Подключайте Heltec по USB, пока она отсоединена от Urban, и только
с установленной антенной.

1. Прошейте плату через [Meshtastic Web Flasher](https://flash.meshtastic.org/):
   target `heltec-v4-r8-oled`, сборка VANILLA, режим **Erase and Install**.
   Он стирает прежние каналы и ключи.
2. Примените файл и дождитесь перезагрузки:

   ```bash
   meshtastic --port "$PORT" --configure backpack-meshtastic.yaml
   ```

3. Задайте регион страны, где будет стоять прибор. Пока регион `UNSET`, плата
   ничего не передаёт. Чужой регион включает полосу, которая в этой стране может
   быть запрещена. Для стран ЕС это `EU_868`:

   ```bash
   meshtastic --port "$PORT" --set lora.region EU_868
   ```

   То же можно сделать в приложении Meshtastic: **LoRa → Region**.
   [Список регионов](https://meshtastic.org/docs/configuration/region-by-country/).
4. Проверьте результат:

   ```bash
   meshtastic --port "$PORT" --get lora.region --get lora.tx_power --get serial
   ```

   CLI выводит номера: `serial.mode: 2` — это `PROTO`, `serial.baud: 11` —
   `BAUD_115200`, `lora.region: 3` — `EU_868`. `lora.tx_power` должен быть 17 или
   меньше, если такой предел у региона.

Установка CLI, распиновка и настройка самого Urban описаны в руководстве
[«Altruist Urban C6 и Meshtastic через USB»](urban-meshtastic-usb.ru.md).
Радиопрофиль оттуда (`LONG_MODERATE`, 10 дБм) — для стенда из двух плат,
к рюкзаку он не относится.

Файл проверен с Meshtastic CLI 2.7.11 на имитаторе ноды и по исходному коду
прошивки 2.7.26. На собранном рюкзаке ещё не проверялся.
