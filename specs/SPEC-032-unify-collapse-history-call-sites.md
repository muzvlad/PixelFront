# SPEC-032 — Объединение точек вызова collapseHistory

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** средне  
**Связано с:** `transform.ts`, `history.ts`

---

## Проблема

`collapseHistory` вызывается в двух местах `transformRequest`:

1. В ранних выходах (`runHistoryCollapseAndFinalize`) — при `below_min_chars` и `not_profitable` для слэба.
2. В основном пути (строка ~2030) — после всех трансформаций слэба.

Логически защищено (ранний выход возвращает тело до второй точки), но код дублирует вызов с разными `protectedPrefix`.
При рефакторинге легко сломать инвариант «схема не схлопывается дважды», что привело бы к потере slab cache_control анкора и повторному рендеру.

---

## Цели

1. Единая точка вызова `collapseHistory` после всех трансформаций слэба.
2. Флаг `info.historyAlreadyCollapsed` предотвращает повторный коллапс.
3. Ранние выходы (`below_min_chars`, `not_profitable`) всё ещё могут пытаться коллапсить историю (это ценное для Codex трафика), но не конфликтуют с основным путём.

---

## Нецелевое

- Изменение логики самого `collapseHistory` (history.ts) — только точки вызова.

---

## Дизайн

### 1. В TransformInfo добавить

```ts
historyAlreadyCollapsed?: boolean;
```

### 2. Единая функция `maybeCollapseHistory`

В `transform.ts` вынести общую логику в функцию, которая проверяет `historyAlreadyCollapsed` и вызывается один раз в конце `transformRequest`.

Ранние выходы (`below_min_chars`, `not_profitable`) вызывают `runHistoryCollapseAndFinalize` как сейчас, но устанавливают `info.historyAlreadyCollapsed = true`, если коллапс произошёл.

Основной путь в конце вызывает collapse только если `!info.historyAlreadyCollapsed`.

### 3. protectedPrefix

В обоих путях `protectedPrefix` должен быть одинаковым: `slabAnchorIdx + 1` (первое user сообщение + 1),
чтобы slab message не попадал в историю. В раннем выходе `protectedPrefix: 0` — это потенциальный баг,
если слэб уже imaged и находится в первом user сообщении. Исправить на одинаковое значение.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/transform.ts` | `maybeCollapseHistory`, `historyAlreadyCollapsed`, unified call site |
| `tests/history.test.ts` | тест на отсутствие двойного коллапса |
| `tests/cache-stability-e2e.test.ts` | проверка стабильности кэша после рефакторинга |

---

## Приёмка

- [ ] `collapseHistory` вызывается не более одного раза за запрос.
- [ ] При раннем выходе с коллапсом основной путь не коллапсит повторно.
- [ ] `protectedPrefix` одинаковый во всех путях.
- [ ] `cache-stability-e2e.test.ts` проходит (кэш не бивается после рефакторинга).

---

## Риски / откат

- Изменение порядка операций может повлиять на `info.historyReason` диагностику. Добавить логирование.
- Откат: вернуть две точки вызова с комментарием о защите.
