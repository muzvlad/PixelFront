# SPEC-026 — Анти-флаппинг burn: активация priorWarm* по умолчанию

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** высоко  
**Связано с:** `transform.ts`, `node.ts`, `baseline.ts`, `FINDINGS.md`

---

## Проблема

Анти-флаппинг механизм (symmetric burn penalty) реализован в `isCompressionProfitable` / `isCompressionProfitableAmortized`, но по умолчанию неактивен:
`priorWarmTokens = 0` и `priorWarmImageTokens = 0` (см. `DEFAULTS` в `transform.ts` и `transform: () => {}` в `node.ts`).

Комментарий в `node.ts` признаёт: «жесткой обратной связи с дашборда нет».
Без burn при пограничной рентабельности прокси может переключаться туда-обратно запрос-запрос,
каждый раз сбрасывая промпт-кэш (cache_create 1.25× вместо cache_read 0.1×),
что нивелирует экономию от сжатия.

---

## Цели

1. По умолчанию burn-члены активны с разумными значениями, выведенными из телеметрии сессий.
2. Значения конфигурируются через ENV (`PXPIPE_FLAP_BURN_TOKENS`, `PXPIPE_FLAP_WINDOW_SEC`).
3. Дашборд может отключить burn (экстренный выключатель).
4. `info.gateEval` отражает burn-члены для отладки flap-превенции (уже есть).

---

## Нецелевое

- Автоматическая калибровка burn из live-telemetry (closed-loop) — это требует отдельного исследования, отмеченного в `node.ts` комментарии (2026-06: 5 флапов за 897 сессий).

---

## Дизайн

### 1. Дефолтные burn-значения

В `src/core/transform.ts` `DEFAULTS`:

```ts
priorWarmTokens: 5000,      // ≈ теплый префикс, который теряется при переключении на картинку
priorWarmImageTokens: 5000, // symmetrically
```

Burn формула: `priorWarmTokens × (CACHE_CREATE_RATE − CACHE_READ_RATE)` = `5000 × 1.15 = 5750` эффективных токенов штрафа на сторону, которая флапает.
Это достаточно, чтобы закрепить сессию в текущем режиме, пока накопленная экономия за несколько turns не превысит burn.

### 2. ENV конфигурация

В `src/node.ts` `parseCli()` / `RuntimeConfig` добавить:

| ENV | По умолчанию | Назначение |
|-----|-------------|------------|
| `PXPIPE_FLAP_BURN_TOKENS` | `5000` | priorWarmTokens / priorWarmImageTokens |
| `PXPIPE_FLAP_BURN` | `1` | `0/false/off` — выключить burn (вернуть 0) |

В `transform: () => ...` 전달ть `priorWarmTokens` и `priorWarmImageTokens` из ENV.

### 3. Дашборд runtime override

В `src/dashboard.ts` состояние `flapBurnEnabled` (по умолчанию `true`).
Когда выключен — `transform` возвращает `priorWarmTokens: 0, priorWarmImageTokens: 0`.

### 4. gateEval отчёт

`info.gateEval` уже включает `burnImageSide` и `burnTextSide`. Никаких изменений не требуется — они будут заполнены при активном burn.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/transform.ts` | `DEFAULTS.priorWarmTokens = 5000`, `DEFAULTS.priorWarmImageTokens = 5000` |
| `src/node.ts` | чтение ENV, передача в `transform`, флаг `PXPIPE_FLAP_BURN` |
| `src/dashboard.ts` | состояние `flapBurnEnabled`, эндпоинт переключения |
| `tests/gate-flap.test.ts` | тесты burn-членов |

---

## Приёмка

- [ ] По умолчанию `info.gateEval.burnImageSide > 0` при `priorWarmTokens > 0`.
- [ ] `PXPIPE_FLAP_BURN=0` → burn = 0.
- [ ] Дашборд переключает burn runtime.
- [ ] При пограничной рентабельности режим не флапает запрос-запрос (mode sticky).

---

## Риски / откат

- Завышенный burn может удержать сессию в невыгодном режиме дольше необходимого. Значение 5000 подобрано консервативно; можно тюнить по `PXPIPE_FLAP_BURN_TOKENS`.
- Откат: `DEFAULTS.priorWarmTokens = 0`.
