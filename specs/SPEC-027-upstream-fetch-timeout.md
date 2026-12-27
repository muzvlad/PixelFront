# SPEC-027 — Тайм-аут upstream `fetch` и AbortController

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все тесты проходят)  
**Приоритет:** высоко  
**Связано с:** `proxy.ts`, `node.ts`

---

## Проблема

В `src/core/proxy.ts` `fetch(upstreamUrl, ...)` не имеет `AbortSignal` или тайм-аута.
Зависший апстрим держит соединение и слот сервера навечно. При масштабе (несколько клиентов)
может привести к истощению файловых дескрипторов / памяти / пула соединений.

---

## Цели

1. Каждый upstream `fetch` имеет тайм-аут, конфигурируемый через ENV.
2. При тайм-ауте возвращается 504 Gateway Timeout (не 502, не повешение).
3. Запрос к клиенту не блокируется бесконечно.
4. Тайм-аут логируется (`warn` уровень).

---

## Нецелевое

- Retry логика (отдельная работа).
- Per-route разные тайм-ауты.

---

## Дизайн

### 1. Константа и ENV

В `src/core/proxy.ts`:

```ts
const DEFAULT_UPSTREAM_TIMEOUT_MS = 60_000;
```

В `src/node.ts` `RuntimeConfig` добавить `upstreamTimeoutMs`, читаемое из `PXPIPE_UPSTREAM_TIMEOUT_MS`.

### 2. createProxy接受ет timeout

`ProxyConfig` получает опциональное `upstreamTimeoutMs?: number`.

В `handle()`:

```ts
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

try {
  upstreamRes = await fetch(upstreamUrl, {
    ...,
    signal: controller.signal,
  } as RequestInit);
} catch (e) {
  clearTimeout(timeoutId);
  if (e.name === 'AbortError') {
    fire(504, info, `upstream_timeout: ${upstreamUrl}`);
    return new Response(JSON.stringify({ error: 'pxpipe upstream timeout' }), { status: 504, ... });
  }
  fire(502, info, `upstream_error: ...`);
  ...
}
clearTimeout(timeoutId);
```

### 3. Node bridge

В `src/node.ts` `toWebRequest` — тело буферизируется, так что тайм-аут применяется к upstream ответу, а не к чтении запроса.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/proxy.ts` | `AbortController`, `setTimeout`, 504 branch |
| `src/node.ts` | `PXPIPE_UPSTREAM_TIMEOUT_MS` в конфиг, передача в `ProxyConfig` |
| `tests/proxy-usage.test.ts` | тест тайм-аута (mock fetch с задержкой) |

---

## Приёмка

- [ ] Upstream отвечает дольше тайм-аута → клиент получает 504 за разумное время.
- [ ] `PXPIPE_UPSTREAM_TIMEOUT_MS=5000` → тайм-аут через 5 сек.
- [ ] Без ENV — дефолт 60 сек.
- [ ] Лог `warn` при тайм-ауте.

---

## Риски / откат

- Слишком короткий тайм-аут прерывает долгие запросы (большие ответы, раздумывание модели). Дефолт 60 сек безопасен.
- Откат: убрать `AbortController`, вернуть бесконечный `fetch`.
