# ICAura — MQTT

Інструкція з налаштування та роботи з MQTT для прошивки **ICAura 2.5.1** (ESP32 і ESP32-S3).

- [1. Що це](#1-що-це)
- [2. Налаштування](#2-налаштування-вкладка-mqtt)
- [3. Топіки відправки](#3-топіки-відправки)
- [4. Керування інвертором](#4-керування-інвертором)
- [5. Керування патчами](#5-керування-патчами)
- [6. Home Assistant вручну](#6-home-assistant-вручну)
- [7. Файл для Home Assistant](#7-файл-для-home-assistant)
- [8. openHAB](#8-openhab)
- [9. Усунення проблем](#9-усунення-проблем)

> [!WARNING]
> Неправильні налаштування можуть пошкодити АКБ або обладнання. Вмикайте керування лише у захищеній мережі
> (бажано логін/пароль на брокері й TLS): будь-хто, хто може публікувати в топік `set/`, змінює налаштування інвертора.

---

## 1. Що це

Вкладка **MQTT** (потрібен **Level 2**) дозволяє:

- відправляти стан інвертора і патчів на MQTT-брокер (Mosquitto, Home Assistant, openHAB тощо);
- за бажанням — приймати команди: змінювати налаштування інвертора і керувати патчами
  (віртуальна BMS, «CAN/UART BMS», «Нічний заряд»).

MQTT працює, лише коли:

- пристрій на Level 2;
- підключений до Wi-Fi (не в режимі точки доступу);
- увімкнено «Увімкнути відправку по MQTT» і вказано адресу брокера.

Під час виконання патча інвертора або оновлення прошивки пристрій тимчасово відключається від брокера (`status` = `offline`).

## 2. Налаштування (вкладка MQTT)

| Поле | Опис |
|---|---|
| **Увімкнути відправку по MQTT** | Головний вимикач. |
| **Адреса брокера та порт** | Наприклад `192.168.1.10` і `1883`. Адреса: латиниця, цифри, `.` `-` `_` (до 80 символів); порт 1–65535. |
| **TLS** | Шифроване з'єднання (порт зазвичай `8883`). Сертифікат брокера **не перевіряється**. |
| **Логін / пароль** | Якщо брокер їх вимагає (до 64 / 96 символів). Збережений пароль у формі не показується; порожнє поле — залишити старий; «Очистити збережений пароль» — прибрати його. |
| **Базовий топік** | **Фіксований:** `icaura/<MAC>` — 12 hex-символів заводського MAC малими літерами без двокрапок (напр. `icaura/a1b2c3d4e5f6`). Поле лише для читання. |
| **Інтервал (с)** | Як часто відправляти стан, 1–3600 с (за замовчуванням 10). |
| **Окремі топіки по датчиках** | Додатково публікувати кожен датчик у свій топік. |
| **Дозволити керування** | Приймати команди (розділи 4–5). За замовчуванням **вимкнено**. |
| **Retain** | Брокер зберігатиме останні `state` / `settings` / `sensors` (корисно для Home Assistant / openHAB після їх перезапуску). |

- **Зберегти** — пристрій перепідключиться з новими налаштуваннями.
- **Опублікувати зараз** — відправити стан негайно (якщо зв'язку з брокером немає — одразу пробує підключитися).
- **Файл для Home Assistant (.yaml)** — див. [розділ 7](#7-файл-для-home-assistant).

Рядок статусу показує: підключено / помилку (таймаут, невірний логін або пароль, доступ заборонено тощо),
кількість відправлених повідомлень, виконаних команд і скільки секунд тому була остання успішна відправка.

**Підключення**

- перше — приблизно через 15 с після старту (щоб устиг піднятися Wi-Fi);
- при невдачі — повтор з паузою, що зростає: 5, 10, 15 … до 60 с;
- client id: `icaura-<MAC великими літерами>`, keep-alive 30 с;
- Last Will: `<топік>/status` = `offline` (retain). Після підключення пристрій сам публікує `online`.

Дані інвертора оновлюються приблизно раз на 20 с, тож інтервал менший за це надсилає ті самі значення.

## 3. Топіки відправки

`<топік>` — базовий топік.

| Топік | Вміст |
|---|---|
| `<топік>/status` | `online` / `offline`, завжди з retain. `offline` ставить брокер при обриві або пристрій перед відключенням. |
| `<топік>/state` | JSON з усіма прочитаними датчиками і службовими полями (нижче). |
| `<топік>/settings` | JSON з поточними налаштуваннями інвертора (ключі ті самі, що для команд). Публікується разом зі `state`. |
| `<топік>/sensors/<назва>` | Окреме значення датчика (лише з «Окремі топіки по датчиках»). |
| `<топік>/set_result` | Відповіді на команди ([розділ 4](#4-керування-інвертором)), без retain. |

Retain (якщо увімкнено) діє на `state`, `settings` і `sensors/…`.

### Поля `<топік>/state`

**Службові**

| Поле | Опис |
|---|---|
| `link` | Чи є зв'язок Modbus з інвертором (`true` / `false`) |
| `age` | Вік даних інвертора, с (`null` — даних ще не було) |
| `rssi` | Рівень Wi-Fi, dBm |
| `uptime` | Час роботи пристрою, с |

**Датчики** — за назвами (`grid_voltage`, `grid_power`, `battery_soc`, `pv1_power` тощо).
Датчик, який ще не прочитано або який не відповідає, у JSON відсутній.

**Патч «CAN/UART BMS»** — є завжди

| Поле | Опис |
|---|---|
| `cbms_on` | Патч увімкнено: `1` / `0` |
| `cbms_pgb` | Поріг SOC для PGB, % |
| `cbms_gpb` | Поріг SOC для GPB, % |
| `cbms_bms` | BMS зараз на зв'язку по CAN/UART і передає SOC: `1` / `0` |
| `cbms_soc` | SOC від BMS, % (лише коли `cbms_bms` = 1) |

**Віртуальна BMS** — лише коли автоматику увімкнено в «Патчах»

| Поле | Опис |
|---|---|
| `vbms_mode` | `off` / `charge` / `full` / `force` / `boost` (вимкнено / заряд / повна / примусовий заряд / прискорений заряд, з версії 2.5.4) |
| `vbms_ah` | Спожито від останньої повної АКБ, Ач |
| `vbms_soc` | SOC за лічильником, % (у режимі `full`; під час заряду — коли залишок відомий) |

**Нічний заряд** — лише коли патч увімкнено в «Патчах»

| Поле | Опис |
|---|---|
| `nc_mode` | `off` вимкнено · `notime` немає часу NTP · `nosoc` немає SOC · `day` день · `res` денний резерв · `wait` ніч: очікування · `chg` ніч: заряд · `done` ніч: ціль досягнуто |
| `nc_target` | Ціль цієї ночі, % (100, якщо за графіком відключень є відключення найближчої доби) |
| `nc_soc` | SOC, за яким працює патч, % |

**Уточнений струм АКБ** (з версії 2.5.4) — лише коли корекцію увімкнено в «Патчах» і вона зараз рахується
(система АКБ визначена, дані свіжі)

| Поле | Опис |
|---|---|
| `battery_current_cor` | Уточнений струм АКБ, А, у тому ж знаку, що `battery_current` (зазвичай + розряд, − заряд; з «інвертувати знак» у віртуальній BMS — навпаки) |
| `battery_power_cor` | Уточнена потужність АКБ, Вт, у тому ж знаку, що `battery_current_cor` і `battery_power` (зазвичай + розряд, − заряд) |
| `bc_mode` | Режим розрахунку: `A` без мережі й PV · `B` PV без мережі · `C` мережа |

Сирі `battery_current` і `battery_power` з інвертора лишаються як були. Уточнене значення враховує мертву зону датчика
на малому розряді, заниження заряду і фантомні імпульси заряду на повній АКБ.

Перевірка:

```sh
mosquitto_sub -h 192.168.1.10 -t 'icaura/#' -v
```

## 4. Керування інвертором

Увімкніть **«Дозволити керування»** і збережіть. Пристрій підписується на `<топік>/set/+`.
Команда — публікація числа в топік `<топік>/set/<ключ>`:

```sh
mosquitto_pub -h 192.168.1.10 -t icaura/a1b2c3d4e5f6/set/output_priority_select -m 1
mosquitto_pub -h 192.168.1.10 -t icaura/a1b2c3d4e5f6/set/bat_bulk_volt -m 27.6
mosquitto_pub -h 192.168.1.10 -t icaura/a1b2c3d4e5f6/set/ac_charge_current -m 30
```

Відповідь приходить у `<топік>/set_result`:

```json
{"key":"output_priority_select","set":"1","ok":true,"changed":true,"value":1,"error":""}
```

| Поле | Опис |
|---|---|
| `key` | Ключ команди |
| `set` | Надіслане значення |
| `ok` | Виконано |
| `changed` | Значення в інверторі (або в патчі) справді змінилось |
| `value` | Значення після виконання (`null`, якщо невідоме) |
| `error` | Причина відмови |

Після успішної команди стан і налаштування публікуються одразу.

### Правила та обмеження

- Значення — звичайне число (крапка як десятковий роздільник), до 16 символів; ключ — до 48 символів.
  Довші повідомлення ігноруються без відповіді.
- Ті самі межі, що й у веб-інтерфейсі. Напруги АКБ залежать від системи (24/48 В, визначається за моделлю інвертора)
  і типу АКБ; поки їх не прочитано, команда відхиляється з поясненням. Для свинцевого і рідинного типу bulk/float фіксовані.
- Якщо значення вже таке саме — запис в інвертор не виконується (`changed` = `false`).
- Між записами в інвертор пауза 2 с; черга до 6 команд. Зайві відкидаються з відповіддю «черга команд переповнена».
  Не надсилайте команди швидше, ніж раз на кілька секунд.
- Під час виконання патча інвертора або оновлення прошивки пристрій відключений від брокера: команди, надіслані в цей час,
  не виконуються. Повторіть їх після `status` = `online`.
- `restore_default_settings` (заводські налаштування) через MQTT заборонено.
- Не публікуйте команди з прапорцем **retain**: брокер повторно надсилатиме їх після кожного перепідключення пристрою.

> [!IMPORTANT]
> Якщо в «Патчах» увімкнено автоматику, вона сама керує частиною налаштувань і перепише значення, надіслане по MQTT:
>
> | Патч | Які налаштування змінює |
> |---|---|
> | Віртуальна BMS | `bat_bulk_volt`, `bat_float_volt`; з перемиканням пріоритету — `output_priority_select` |
> | CAN/UART BMS | `output_priority_select` (коли BMS на зв'язку) |
> | Нічний заряд | `output_priority_select`, `charging_priority_select`, `ac_charge_current` (струм лише на час нічного заряду; після ночі повертає попередній) |
>
> Для таких налаштувань змінюйте параметри самого патча ([розділ 5](#5-керування-патчами)).

### Основні ключі

Повний список — у `<топік>/settings`.

| Параметр | Ключ | Значення |
|---|---|---|
| Пріоритет виходу | `output_priority_select` | 0 GPB, 1 PGB, 2 PBG, 3 MKS |
| Режим роботи | `operating_mode_select` | 0 APP, 1 UPS, 2 GEN |
| Пріоритет заряду | `charging_priority_select` | 0 PNG, 1 OPV, 2 PVF |
| Тип АКБ | `battery_type_select` | 0 AGM, 1 Flooded, 2 Li, 3 LiFePO4, 4 User |
| Струм заряду від мережі (меню 06) | `ac_charge_current` | **Ампери**, 2..120; для VMH6KU лише 2, 10, 20 … 120 |
| Макс. загальний струм заряду (меню 07) | `max_charge_current_index` | **Індекс**: 0 = 2 А, 1 = 10 А, 2 = 20 А … 12 = 120 А |
| Макс. струм розряду (меню 61) | `max_discharge_current_index` | Індекс 0…36 = 10…190 А, крок 5 А |
| Напруги АКБ, В | `bat_low_volt_alert`, `bat_shutdown_volt`, `bat_bulk_volt`, `bat_float_volt`, `bat_to_ac_voltage`, `equalization_voltage` | Межі за системою і типом АКБ |
| Мережа, В | `grid_low_voltage`, `grid_high_voltage` | 90..200, 200..280 |
| Вихід | `output_voltage_select`, `output_freq_select` | 1 = 220, 2 = 230, 3 = 240 В; 0 = 50, 1 = 60 Гц |
| Подвійний вихід | `dual_output_cutoff_voltage`, `dual_output_mode` | В; 5..900 хв, 65521 = вимкнено, 65522 = без обмеження |
| Подача в мережу | `feeder_function_select`, `feeder_power_limit_kw` | 0 OFF, 1 INT, 2 MET; 0..12 кВт |
| BMS | `bms_protocol_select`, `bms_id_select`, `bms_shutdown_soc`, `bms_poweroff_soc`, `bms_switch_to_ac_soc` | 0..6; SOC %, 65521 = вимкнено |
| Дистанційне керування | `remote_power_control`, `turn_off_charging` | 0 вимк., 1 ON, 2 OFF; 0/1 |
| PV | `pv_parallel_mode` | 0 два MPPT, 1 один MPPT |
| Перемикачі (0/1) | `backlight_auto_off`, `overheating_restart`, `overload_restart`, `overload_bypass`, `energy_saving`, `auto_mains_freq_detect`, `soft_start`, `bat_open_circuit_warning`, `buzzer_muted`, `fault_return_main`, `warning_main_input_change` | 0 / 1 |

## 5. Керування патчами

Той самий топік `<топік>/set/<ключ>`, галочка «Дозволити керування» і відповідь у `<топік>/set_result`.

| Патч | Ключ | Значення та умови |
|---|---|---|
| Віртуальна BMS | `vbms_force` | `1` — зарядити до 100 % (примусовий заряд, не довше 24 год), `0` — скасувати. Лише коли автоматику увімкнено, вона не призупинена (немає BMS по CAN/UART), система АКБ визначена і тип АКБ не свинцевий / рідинний. |
| CAN/UART BMS | `cbms_on` | `1` — увімкнути, `0` — вимкнути. Увімкнути можна, лише коли АКБ зараз підключена по CAN або UART і BMS передає SOC; вимкнути — завжди. |
| CAN/UART BMS | `cbms_pgb` | SOC для PGB, 1..100 %, більше за поріг GPB |
| CAN/UART BMS | `cbms_gpb` | SOC для GPB, 0..99 %, менше за поріг PGB |
| Нічний заряд | `night_target` | Ціль нічного заряду, 10..100 %, вища за денний резерв. Лише коли патч увімкнено. |

> [!TIP]
> Щоб змінити обидва пороги CAN/UART BMS, надсилайте їх у такому порядку, щоб GPB завжди лишався меншим за PGB.
> Наприклад 95/80 → 90/70: спершу `cbms_gpb` = 70, потім `cbms_pgb` = 90.

Значення зберігаються в пам'ять пристрою, тож сторінка і MQTT показують одне й те саме (картку в «Патчах» оновіть,
щоб побачити зміну). Зміна з'являється в журналі картки з позначкою «(MQTT)».

```sh
mosquitto_pub -h 192.168.1.10 -t icaura/a1b2c3d4e5f6/set/cbms_on -m 1
mosquitto_pub -h 192.168.1.10 -t icaura/a1b2c3d4e5f6/set/cbms_gpb -m 75
mosquitto_pub -h 192.168.1.10 -t icaura/a1b2c3d4e5f6/set/night_target -m 95
mosquitto_pub -h 192.168.1.10 -t icaura/a1b2c3d4e5f6/set/vbms_force -m 1
```

## 6. Home Assistant вручну

`configuration.yaml`:

```yaml
mqtt:
  sensor:
    - name: "Інвертор: потужність мережі"
      state_topic: "icaura/a1b2c3d4e5f6/state"
      value_template: "{{ value_json.grid_power }}"
      unit_of_measurement: "W"
      availability_topic: "icaura/a1b2c3d4e5f6/status"
  select:
    - name: "Інвертор: пріоритет виходу"
      command_topic: "icaura/a1b2c3d4e5f6/set/output_priority_select"
      state_topic: "icaura/a1b2c3d4e5f6/settings"
      value_template: "{{ value_json.output_priority_select | int }}"
      options: ["0", "1", "2", "3"]
  switch:
    - name: "CAN/UART BMS: патч"
      state_topic: "icaura/a1b2c3d4e5f6/state"
      command_topic: "icaura/a1b2c3d4e5f6/set/cbms_on"
      value_template: "{{ value_json.cbms_on }}"
      payload_on: "1"
      payload_off: "0"
      state_on: "1"
      state_off: "0"
  number:
    - name: "Нічний заряд: ціль"
      state_topic: "icaura/a1b2c3d4e5f6/state"
      command_topic: "icaura/a1b2c3d4e5f6/set/night_target"
      value_template: "{{ value_json.nc_target }}"
      min: 10
      max: 100
      step: 1
      unit_of_measurement: "%"
```

## 7. Файл для Home Assistant

Кнопка **«Файл для Home Assistant (.yaml)»** у вкладці MQTT створює `icaura_<MAC>.yaml` за поточним станом пристрою:

- датчики, які інвертор зараз віддає, з одиницями, `device_class` і `state_class`; текстові значення для станів
  (стадія заряду, пріоритети, зв'язок BMS);
- діагностика: затримка даних, Wi-Fi сигнал, час роботи, «зв'язок з інвертором»;
- **віртуальна BMS** (якщо ввімкнена): режим, спожито, SOC; з «Дозволити керування» — перемикач «заряд до 100 %» (`vbms_force`);
- **CAN/UART BMS** (якщо BMS підключена по CAN/UART): «BMS на зв'язку»; з «Дозволити керування» — перемикач патча
  і два числа «SOC для PGB» / «SOC для GPB»; без керування — лише стан патча.

Усі сутності мають доступність `<топік>/status`, `unique_id` і належать одному пристрою **ICAura**.

Підключення: файл у `/config/packages/` (потрібно `packages: !include_dir_named packages` у `configuration.yaml`)
або вміст у `configuration.yaml`, потім перезапуск Home Assistant.
Якщо згодом увімкнули патч, BMS або керування — створіть файл заново.

## 8. openHAB

`.things`:

```java
Bridge mqtt:broker:icaura [ host="192.168.1.10", port=1883 ]
Thing mqtt:topic:icaura:inv (mqtt:broker:icaura) {
  Channels:
    Type number : gridPower [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.grid_power" ]
    Type number : outPrio   [ stateTopic="icaura/a1b2c3d4e5f6/settings", transformationPattern="JSONPATH:$.output_priority_select",
                              commandTopic="icaura/a1b2c3d4e5f6/set/output_priority_select" ]
    Type switch : cbmsOn    [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.cbms_on",
                              commandTopic="icaura/a1b2c3d4e5f6/set/cbms_on", on="1", off="0" ]
    Type number : cbmsPgb   [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.cbms_pgb",
                              commandTopic="icaura/a1b2c3d4e5f6/set/cbms_pgb" ]
    Type number : cbmsGpb   [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.cbms_gpb",
                              commandTopic="icaura/a1b2c3d4e5f6/set/cbms_gpb" ]
    Type string : ncMode    [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.nc_mode" ]
    Type number : batCurCor [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.battery_current_cor" ]
    Type number : batPwCor  [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.battery_power_cor" ]
    Type number : ncTarget  [ stateTopic="icaura/a1b2c3d4e5f6/state", transformationPattern="JSONPATH:$.nc_target",
                              commandTopic="icaura/a1b2c3d4e5f6/set/night_target" ]
    Type string : online    [ stateTopic="icaura/a1b2c3d4e5f6/status" ]
    Type string : setResult [ stateTopic="icaura/a1b2c3d4e5f6/set_result" ]
}
```

Поля `nc_*`, `vbms_*`, `cbms_soc`, `battery_current_cor`, `battery_power_cor` і `bc_mode` є в `state` лише коли відповідний патч увімкнено (або BMS на зв'язку),
інакше JSONPATH не знайде поле і канал не оновиться.

Замініть `icaura/a1b2c3d4e5f6` на ваш базовий топік — він показаний у вкладці MQTT. Назви датчиків дивіться у `<топік>/state`.

## 9. Усунення проблем

| Проблема | Що перевірити |
|---|---|
| «Підключення…» без успіху | Рядок статусу показує причину. Адреса і порт, логін/пароль, TLS-порт, чи доступний брокер з вашої Wi-Fi мережі. |
| Нічого не публікується | Level 2, пристрій не в режимі точки доступу, ввімкнена галочка, вказана адреса брокера; не виконується патч інвертора чи оновлення прошивки. |
| Команда не діє | «Дозволити керування» і `<топік>/set_result` (там причина: невідомий параметр, поза діапазоном, АКБ ще не визначено, патч вимкнено тощо). Якщо відповіді немає зовсім — повідомлення задовге (> 16 символів) або пристрій був відключений від брокера. |
| Значення змінилось і повернулося назад | Ним керує патч ([розділ 4](#4-керування-інвертором), блок про автоматику). |
| «Повідомлення не відправлено» | Обрив зв'язку з брокером або завелике повідомлення. |
| `link` = `false` | Немає зв'язку Modbus; дані в `state` можуть бути застарілими (дивіться `age`). |
| Після оновлення зі старої прошивки нічого не приходить | Раніше топік міг бути свій — оновіть підписки на `icaura/<MAC>`. |
