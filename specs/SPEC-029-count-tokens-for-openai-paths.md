# SPEC-029 — count_tokens baseline для OpenAI-совместимых путей

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** средне  
**Связано с:** `proxy.ts`, `measurement.ts`, `stats.ts`, `sessions.ts`

---

## Проблема

`baselineStatusApplies = true` ставится только внутри `if (isMessages)` (Anthropic `/v1/messages`).
Для OpenAI Chat Completions / Responses (DeepSeek, MiMo, MiniMax и т.д.) нет базового замера
`baseline_tokens`. На дашборде для этих путей не будет считаться экономия;
события будут без `baseline_tokens` (baselineProbeStatus undefined).

---

## Цели

1. Расширить `baselineStatusApplies` и count_tokens-пробы на OpenAI-совместимые пути
   (`/v1/chat/completions`, `/v1/responses`) там, где апстрим поддерживает `count_tokens`.
2. Для провайдеров без `count_tokens` помечать `baselineProbeStatus: 'estimate'` (как уже сделано для Anthropic fallback).
3. Дашборд и `stats.ts` корректно агрегируют économii для всех путей.

---

## Нецелевое

- Реализовать `count_tokens` там, где апстрим его не поддерживает (остаётся `estimate`).
- Разная логика проб для разных провайдеров (единый путь).

---

## Дизайн

### 1. Расширение `baselineStatusApplies`

В `src/core/proxy.ts` `handle()`:

```ts
if (isMessages || isOpenAIChat || isOpenAIResponses) {
  baselineStatusApplies = true;
  // ... пробы
}
```

### 2. URL для пробы

count_tokens живет по тому же пути, что и основной эндпоинт, плюс `/count_tokens`.
Для OpenAI: `/v1/chat/completions/count_tokens` (если апстрим поддерживает).
Если апстрим не поддерживает — `countTokensUpstream` вернёт `null` (res.ok false),
и сработает existing fallback на `estimate`.

### 3. Тело пробы

`buildBaselineCountTokensBody` и `buildCacheablePrefixCountTokensBody` из `measurement.ts`
работают с Anthropic Messages телом. Для OpenAI тела структура отличается (`messages` вместо
Anthropic формата, но похоже). Нужно либо адаптироватьビルдеры, либо использовать исходное тело
как есть (если апстрим принимает).

Минимум: передавать исходное `bodyIn` как тело пробы для OpenAI путей (многие OpenAI-совместимые
апстримы принимают count_tokens с тем же телом, что и чат).

### 4. Отслеживание провайдера

Добавить в `ProxyEvent` или `TransformInfo` поле `baselineProbeProvider` (`anthropic` / `openai` / `estimate` / `unsupported`),
чтобы дашборд мог показывать, откуда взялся baseline.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/proxy.ts` | `baselineStatusApplies` для OpenAI путей, URL пробы |
| `src/core/measurement.ts` | адаптация билдеров тел под OpenAI (опционально) |
| `src/core/tracker.ts` | `baseline_probe_status` уже есть; добавить провайдер при 필요 |
| `tests/proxy-usage.test.ts` | тест пробы для OpenAI пути |

---

## Приёмка

- [ ] OpenAI Chat Completions путь пытается сделать count_tokens-пробу.
- [ ] При отсутствии поддержки апстримом → `baselineProbeStatus: 'estimate'` или `'failed'`.
- [ ] Дашборд отображает экономию для OpenAI-провайдеров (когда baseline доступен).

---

## Риски / откат

- Некоторые OpenAI-совместимые апстримы не支持 `count_tokens` с тем же телом — проба вернёт 404/400, fallback на estimate сработает.
- Откат: оставить `baselineStatusApplies` только для `isMessages`.
