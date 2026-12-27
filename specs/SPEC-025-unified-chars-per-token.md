# SPEC-025 — Единый charsPerToken (CPT) для всех путей сжатия

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** высоко  
**Связано с:** `transform.ts`, `baseline.ts`, `FINDINGS.md`

---

## Проблема

Разные пути сжатия используют разный `charsPerToken`:

| Путь | CPT | Комментарий |
|------|-----|-------------|
| Статический слэб (system + tools + CLAUDE.md) | `SLAB_CHARS_PER_TOKEN = 2.0` | empirically observed ~1.91 (Opus 4.7 tokenizer) |
| Reminder / tool_result / история | `CHARS_PER_TOKEN = 4.0` | English average, консервативно для кода/JSON |

Для одного и того же плотного JSON-кода разные пути получают разный порог рентабельности:
слэб проще пройти gate (текст видится дороже → выгода от картинки кажется больше),
тогда как `tool_result` с тем же содержимым может быть отклонён.
Это приводит к несогласованным решениям: похожий контент в одном запросе imaged, в другом — нет.

Кроме того, `FINDINGS.md` указывает, что реальный CPT для dense кода/JSON ~1.17–2.0, а не 4.0.

---

## Цели

1. Единый источник истины для CPT на всех путях (slab, reminder, tool_result, history).
2. CPT должен быть консервативным для кода/JSON (2.0 или ниже), а не英語средним 4.0.
3. Возможность переопределить через `TransformOptions.charsPerToken` (уже есть).
4. Отчётность (`REPORT_CHARS_PER_TOKEN = 3.7`) остаётся отдельной константой для отчётов, не для gate.

---

## Нецелевое

- Пер-букетная калибровка CPT из production-telemetry (это отдельная работа, уже заложена в `bucket_chars`).

---

## Дизайн

### 1. Константы

В `src/core/transform.ts` заменить:

```ts
// Было:
export const CHARS_PER_TOKEN = 4; // English average
export const SLAB_CHARS_PER_TOKEN = 2.0;
export const HISTORY_CHARS_PER_TOKEN = 2.0;

// Стало:
/** Единый chars-per-token для всех путей сжатия (slab, reminder, tool_result, history).
 *  Консервативное значение для dense кода/JSON: ~2 chars/token.
 *  Переопределяется через TransformOptions.charsPerToken. */
export const CHARS_PER_TOKEN = 2.0;
```

Удалить `SLAB_CHARS_PER_TOKEN` и `HISTORY_CHARS_PER_TOKEN` (или оставить как алиасы для обратной совместимости, помеченные deprecated).

### 2. Gate-функции

Все функции (`isCompressionProfitable`, `isCompressionProfitableAmortized`, `evalCompressionProfitability`) уже принимают `charsPerToken` параметром с дефолтом `CHARS_PER_TOKEN`. Изменяется только значение дефолта.

В `transformRequest`:
- Слэб gate: `slabCpt = opts.charsPerToken !== undefined ? o.charsPerToken : CHARS_PER_TOKEN` (уже так, но дефолт меняется с 2.0 на общий CHARS_PER_TOKEN).
- Reminder / tool_result: используют `o.charsPerToken` (уже так).
- История: `historyCpt` использует `o.charsPerToken` (уже так).

### 3. Документация

Обновить комментарии в `transform.ts` near констант, объясняющие, почему 2.0 (не 4.0) для кода/JSON.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/transform.ts` | единый `CHARS_PER_TOKEN = 2.0`, удалить/депрекейт `SLAB_CHARS_PER_TOKEN`, `HISTORY_CHARS_PER_TOKEN` |
| `docs/` (если есть CACHING_AND_SAVINGS.md) | обновить формулы |

---

## Приёмка

- [ ] `isCompressionProfitable` с дефолтным CPT использует 2.0.
- [ ] Слэб, reminder, tool_result, historia считаются с одним и тем же CPT.
- [ ] `TransformOptions.charsPerToken` по-прежнему переопределяет.
- [ ] Тесты `tests/gate-flap.test.ts` / `tests/compress-align.test.ts` проходят с новым дефолтом.

---

## Риски / откат

- При CPT=2.0 текст выглядит дороже, чем при 4.0 → gate чаще одобряет сжатие → потенциально больше картинок. Для dense контента это верно (текст реально дорогой). Для простой прозы может быть 약간 агрессивнее, но break-even gate всё равно проверяет реальные пиксели.
- Откат: вернуть `CHARS_PER_TOKEN = 4` для reminder/tool_result.
