# SPEC-024 — Verbatim guard: keepSharp для хешей, ID, путей, секретов

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** критично  
**Связано с:** `transform.ts`, `node.ts`, `dashboard.ts`, `library.ts`, `FINDINGS.md`

---

## Проблема

`TransformOptions.keepSharp` по умолчанию `() => false` — никакой блок не прибивается к тексту по содержанию.
Блоки с уникальными ID, хешами, UUID, путями к файлам, секретами сжимаются в PNG на общих основаниях.
Как документировано в `FINDINGS.md`,vision-канал модели читает такие строки **не批чно** и ошибки тихие:
уверенная неверная транскрипция, а не ошибка. Вербатм-реколл на imaged контенте — 0/15 (Opus) и ~13% silent-misread (Fable).

Это единственный открытый пункт перед production readiness, описанный в самом репозитории.

---

## Цели

1. По умолчанию блоки, содержащие паттерны, требующие байт-в-байт точности (hex, UUID, SHA, токены, пути), **не сжимаются в картинку**.
2. Хост (прокси / библиотека) может переопределить `keepSharp` через `TransformOptions`.
3. Дашборд может включать/выключать verbatim-guard глобально (runtime override).
4. Все принятые решения отражаются в `TransformInfo.keptSharpBlocks` и `info.passthroughReasons.kept_sharp`.

---

## Нецелевое

- Полноценный секрес-сканер (gitleaks/trufflehog) — достаточно эвристических regex.
- Расшифровка уже сжатых в картинку секретов (это потеряно по определению).

---

## Дизайн

### 1. Реестр вербатм-паттернов

В `src/core/transform.ts` добавить экспонируемый набор regex и функцию проверки:

```ts
export interface VerbatimGuardConfig {
  /** Дополнительные пользовательские regex (флаги уже применены). */
  extraPatterns?: RegExp[];
  /** Отключить встроенные паттерны (остаются только extra). */
  disableBuiltins?: boolean;
}

/** Встроенные паттерны контента, требующего вербатм точности. */
export const VERBATIM_BUILTIN_PATTERNS: RegExp[] = [
  // SHA-1 / SHA-256 / SHA-512 hex
  /\b[0-9a-fA-F]{40}\b/,
  /\b[0-9a-fA-F]{64}\b/,
  /\b[0-9a-fA-F]{128}\b/,
  // UUID (любая версия)
  /\b[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}\b/,
  // Hex строка 12+ символов (needle-ID, ключи, короткие хеши)
  /\b[0-9a-fA-F]{12,}\b/,
  // Base64-подобный токен 20+ символов (API-ключи, JWT-сегменты)
  /\b[A-Za-z0-9+/]{20,}={0,2}\b/,
  // Пути к файлам с расширением (absolute-ish)
  /(?:^|[\s>])(?:[/\\])(?:[\w\-./]+)+\.[A-Za-z]{1,6}(?:\b|$)/,
  // Пути Windows
  /\b[A-Za-z]:\\(?:[\w\-]+\\)*[\w\-.]+\.[A-Za-z]{1,6}\b/,
];
```

### 2. keepSharp по умолчанию

`DEFAULTS.keepSharp` меняется с `() => false` на функцию, которая:

1. Если передан `opts.keepSharp` от хоста — вызывает его primero. Если хост вернул `true` — блок остаётся текстом.
2. Иначе проверяет текст блока на встроенные + дополнительные паттерны. Совпадение ≥1 → `true` (keep sharp).
3. Ошибка внутри пользовательского `keepSharp` → `false` (image as usual), уже реализовано в `callerKeepsSharp`.

### 3. Интеграция в transformRequest

Ничего не менять в местах вызова `callerKeepsSharp` (reminder, tool_result, tool_result_part) — они уже существуют. Меняется только дефолтная функция.

Добавить в `TransformInfo` (уже есть):
- `keptSharpBlocks?: number` — уже есть.
- Уже есть `passthroughReasons.kept_sharp`.

### 4. Runtime override через дашборд

В `src/dashboard.ts` добавить состояние `verbatimGuardEnabled` (по умолчанию `true`).
Эндпоинт `POST /api/verbatim-guard` (или расширить существующий `/api/compression`) для переключения.
Когда выключен — `keepSharp` возвращает `() => false` даже для встроенных паттернов.

В `node.ts` `transform: () => ...` передавать `keepSharp` в зависимости от флага дашборда.

### 5. Библиотека (library.ts)

`PxpipeTransformInput.options` уже пробрасывает `keepSharp` в `TransformOptions`. Никаких изменений не требуется — хост передаёт свою функцию.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/transform.ts` | `VERBATIM_BUILTIN_PATTERNS`, дефолтный `keepSharp`, экспорт конфига |
| `src/node.ts` | передача `keepSharp` из состояния дашборда в `transform` |
| `src/dashboard.ts` | состояние `verbatimGuardEnabled`, эндпоинт переключения |
| `src/core/types.ts` | нет изменений (KeepSharpBlock уже есть) |
| `tests/keep-sharp.test.ts` | расширение тестов (уже есть базовый файл) |

---

## Приёмка (acceptance criteria)

- [ ] Блок с 40-символьным SHA-256 в `tool_result` остаётся текстом (`keptSharpBlocks >= 1`).
- [ ] Блок с UUID в `system-reminder` остаётся текстом.
- [ ] Обычный простой текст (без паттернов) по-прежнему сжимается.
- [ ] Кастомный `keepSharp` от хоста вызывается и работает.
- [ ] Дашборд может выключить guard; после выключения SHA-блок снова imaged.
- [ ] `info.passthroughReasons.kept_sharp` увеличивается при срабатывании.
- [ ] `tests/keep-sharp.test.ts` покрывает новые паттерны.

---

## Риски / откат

- Ложные срабатывания: длинные hex-подобные идентификаторы, которые на самом деле не нужны вербатм — будут переданы как текст, немного уменьшая экономию токенов. Приемлемо (безопаснее, чем silent misread).
- Откат: вернуть `DEFAULTS.keepSharp = () => false`.
