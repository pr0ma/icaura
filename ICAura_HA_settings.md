# ICAura → Home Assistant: перемикачі та поля для зміни налаштувань інвертора

## Що потрібно
- У вебінтерфейсі ICAura, вкладка **MQTT**, увімкнути **«Дозволити керування»**.
- Базовий топік пристрою: `icaura/<MAC>` (далі — `<база>`).
- У Home Assistant — інтеграція MQTT з тим самим брокером.

## Як це працює
| Топік | Напрям | Зміст |
|---|---|---|
| `<база>/settings` | ICAura → HA | JSON з поточними налаштуваннями, значення вже в одиницях (В, А, кВт), напр. `{"bat_bulk_volt":56.4,"energy_saving":0}` |
| `<база>/set/<ключ>` | HA → ICAura | число — нове значення налаштування |
| `<база>/set_result` | ICAura → HA | відповідь: `key`, `set`, `ok`, `changed`, `value`, `error` |
| `<база>/status` | ICAura → HA | `online` / `offline` |

- Діють ті самі межі й перевірки, що на вебсторінці.
- Між записами в інвертор щонайменше 2 с.
- Відновлення заводських налаштувань через MQTT не приймається.
- Ключі — назви з таблиці `SETTINGS_TABLE` у прошивці.

### Основні ключі
| Ключ | Що це | Значення |
|---|---|---|
| `bat_bulk_volt` | напруга bulk | В |
| `bat_float_volt` | напруга float | В |
| `bat_low_volt_alert` | попередження про низьку напругу | В |
| `bat_shutdown_volt` | відключення за напругою | В |
| `bat_to_ac_voltage` | перехід на мережу | В |
| `ac_charge_current` | струм заряду від мережі | А |
| `max_charge_current_index` | макс. струм заряду (меню 07) | індекс 0=2 А, 1=10 А, 2=20 А … 12=120 А |
| `output_priority_select` | пріоритет виходу | 0 GPB, 1 PGB, 2 PBG, 3 MKS |
| `charging_priority_select` | пріоритет заряду | 0 PNG, 1 OPV, 2 PVF |
| `operating_mode_select` | режим роботи | 0 APP, 1 UPS, 2 GEN |
| `battery_type_select` | тип АКБ | 0 AGM, 1 Flooded, 2 Li, 3 LiFePO4, 4 User |
| `feeder_function_select` | віддача в мережу | 0 OFF, 1 INT, 2 MET |
| `feeder_power_limit_kw` | ліміт віддачі | кВт |
| `turn_off_charging` | вимкнути заряд | 0/1 |
| `energy_saving` | енергозбереження | 0/1 |
| `overload_restart` | перезапуск після перевантаження | 0/1 |
| `overheating_restart` | перезапуск після перегріву | 0/1 |
| `overload_bypass` | байпас при перевантаженні | 0/1 |
| `backlight_auto_off` | автовимкнення підсвітки | 0/1 |

## Що дописати в YAML
Згенерований кнопкою «Файл для Home Assistant (.yaml)» файл `icaura_<mac>.yaml` починається з `mqtt:`.
Нові блоки додавайте під `mqtt:` з тим самим відступом, що `sensor:` / `switch:`.
Якщо розділ `switch:` чи `number:` у файлі вже є — додавайте записи в нього, а не створюйте другий з такою ж назвою.

### Перемикач (налаштування 0/1)
```yaml
  switch:
    - name: "ICAura Енергозбереження"
      unique_id: "icaura_<mac>_energy_saving"
      state_topic: "icaura/<mac>/settings"
      value_template: "{{ value_json.energy_saving }}"
      command_topic: "icaura/<mac>/set/energy_saving"
      payload_on: "1"
      payload_off: "0"
      state_on: "1"
      state_off: "0"
      availability_topic: "icaura/<mac>/status"
      device:
        identifiers: ["icaura_<mac>"]
```

### Числове поле
```yaml
  number:
    - name: "ICAura Напруга bulk"
      unique_id: "icaura_<mac>_bat_bulk_volt"
      state_topic: "icaura/<mac>/settings"
      value_template: "{{ value_json.bat_bulk_volt }}"
      command_topic: "icaura/<mac>/set/bat_bulk_volt"
      min: 48
      max: 60
      step: 0.1
      mode: box
      unit_of_measurement: "V"
      availability_topic: "icaura/<mac>/status"
      device:
        identifiers: ["icaura_<mac>"]
```

### Список вибору
```yaml
  select:
    - name: "ICAura Пріоритет виходу"
      unique_id: "icaura_<mac>_output_priority"
      state_topic: "icaura/<mac>/settings"
      value_template: "{{ {0:'GPB',1:'PGB',2:'PBG',3:'MKS'}[value_json.output_priority_select|int] }}"
      command_topic: "icaura/<mac>/set/output_priority_select"
      command_template: "{{ {'GPB':0,'PGB':1,'PBG':2,'MKS':3}[value] }}"
      options: ["GPB", "PGB", "PBG", "MKS"]
      availability_topic: "icaura/<mac>/status"
      device:
        identifiers: ["icaura_<mac>"]
```

### Відповідь на команду як сенсор (необов'язково)
```yaml
  sensor:
    - name: "ICAura Результат команди"
      unique_id: "icaura_<mac>_set_result"
      state_topic: "icaura/<mac>/set_result"
      value_template: "{{ value_json.key }}: {{ 'OK' if value_json.ok else value_json.error }}"
      device:
        identifiers: ["icaura_<mac>"]
```

## Порядок дій
1. Замініть `<mac>` на свій (скопіюйте з `unique_id` або топіків у згенерованому файлі).
2. Додайте потрібні блоки, збережіть файл.
3. Перезавантажте Home Assistant або «Перезавантажити ручні MQTT-сутності».
4. Змініть значення в HA і перевірте відповідь у `<база>/set_result` (MQTT Explorer або сенсор вище).

## На що зважати
- **Межі `min`/`max`** у HA ставте не ширші, ніж допускає прошивка (видно на вебсторінці налаштувань). Інакше прошивка відмовить, і помилку буде видно лише в `set_result`.
- **Bulk і float:** інвертор не приймає float вищий за bulk. Піднімаєте — спершу bulk, потім float. Опускаєте — спершу float, потім bulk.
- **Затримка стану:** `settings` публікується разом зі `state` (за інтервалом публікації), тож HA покаже нове значення із затримкою до одного інтервалу.
- Струм заряду залежить від моделі: 6KU приймає лише 2, 10…120 А; 5KU (24 В) — до 160 А.
