# Технические детали мода / Technical Details

## Русский

### Важно: Локализация указов категории campaigns в Stellaris 4.0+

При создании указов категории `campaigns` в Stellaris версии 4.0 и выше необходимо учитывать особенность работы локализации:

**Правило:**
- **Имя указа в коде:** без префикса "edict_"
  ```
  influence_boost = {
      resources = {
          category = campaigns
          ...
      }
  }
  ```

- **Ключ локализации:** с префиксом "edict_"
  ```
  l_russian:
   edict_influence_boost:0 "Название указа"
   edict_influence_boost_desc:0 "Описание указа"
  ```

**Почему так:** Игра автоматически добавляет префикс "edict_" при поиске локализации для указов категории campaigns.

**Пример из базовой игры:**
- Код: `fear_campaign = { ... }`
- Локализация: `edict_fear_campaign:0 "Fear Campaign"`

### Модификатор влияния

Для увеличения базового производства влияния используется модификатор:
```
country_base_influence_produces_add = 100
```

Этот модификатор добавляет фиксированное количество влияния в месяц. Значение 100 означает +100 влияния.

**Другие доступные модификаторы влияния:**
- `country_influence_produces_mult` - процентное увеличение (например, 0.5 = +50%)
- `country_power_projection_influence_produces_add` - влияние от проекции силы
- `country_power_projection_influence_produces_mult` - множитель влияния от проекции силы

### Структура файлов мода

```
my_influence/
├── descriptor.mod                              # Описание мода
├── common/
│   └── edicts/
│       └── 00_influence_boost_edicts.txt      # Определение указа
└── localisation/
    ├── english/
    │   └── faster_influence_l_english.yml     # Английская локализация
    ├── russian/
    │   └── faster_influence_l_russian.yml     # Русская локализация
    └── simp_chinese/
        └── faster_influence_l_simp_chinese.yml # Китайская локализация
```

### Требования к файлам локализации

**Важно:** Все файлы `.yml` должны быть в кодировке **UTF-8 с BOM** (Byte Order Mark).

Без BOM локализация не будет работать - в игре будут отображаться технические названия вместо переведенного текста.

### Параметры указа

**Категория:** `campaigns` - указы этой категории:
- Используют энергию в качестве ресурса
- Имеют бесконечную длительность (`length = -1`)
- Не требуют технологий для разблокировки

**Альтернативные категории:**
- `edicts` - обычные указы (используют единство)
- `unity_ambitions` - амбиции единства

---

## English

### Important: Campaign Edicts Localization in Stellaris 4.0+

When creating `campaigns` category edicts in Stellaris version 4.0 and above, you need to account for a specific localization behavior:

**Rule:**
- **Edict name in code:** without "edict_" prefix
  ```
  influence_boost = {
      resources = {
          category = campaigns
          ...
      }
  }
  ```

- **Localization key:** with "edict_" prefix
  ```
  l_english:
   edict_influence_boost:0 "Edict Name"
   edict_influence_boost_desc:0 "Edict Description"
  ```

**Why:** The game engine automatically adds the "edict_" prefix when looking up localization for campaigns category edicts.

**Example from base game:**
- Code: `fear_campaign = { ... }`
- Localization: `edict_fear_campaign:0 "Fear Campaign"`

### Influence Modifier

To increase base influence production, use the modifier:
```
country_base_influence_produces_add = 100
```

This modifier adds a fixed amount of influence per month. A value of 100 means +100 influence.

**Other available influence modifiers:**
- `country_influence_produces_mult` - percentage increase (e.g., 0.5 = +50%)
- `country_power_projection_influence_produces_add` - influence from power projection
- `country_power_projection_influence_produces_mult` - multiplier for influence from power projection

### Mod File Structure

```
my_influence/
├── descriptor.mod                              # Mod description
├── common/
│   └── edicts/
│       └── 00_influence_boost_edicts.txt      # Edict definition
└── localisation/
    ├── english/
    │   └── faster_influence_l_english.yml     # English localization
    ├── russian/
    │   └── faster_influence_l_russian.yml     # Russian localization
    └── simp_chinese/
        └── faster_influence_l_simp_chinese.yml # Chinese localization
```

### Localization File Requirements

**Important:** All `.yml` files must be encoded in **UTF-8 with BOM** (Byte Order Mark).

Without BOM, localization will not work - the game will display technical names instead of translated text.

### Edict Parameters

**Category:** `campaigns` - edicts in this category:
- Use energy as a resource
- Have infinite duration (`length = -1`)
- Don't require technologies to unlock

**Alternative categories:**
- `edicts` - regular edicts (use unity)
- `unity_ambitions` - unity ambitions
