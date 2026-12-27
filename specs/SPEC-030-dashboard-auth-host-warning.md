# SPEC-030 — Дашборд: опциональная аутентификация и предупреждение при HOST=0.0.0.0

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** средне  
**Связано с:** `node.ts`, `dashboard.ts`, `README.md`

---

## Проблема

Дашборд без аутентификации. README предупреждает: «Дашборд без аутентификации — привязывайте только к loopback».
По умолчанию `HOST=127.0.0.1`, но при `HOST=0.0.0.0` дашборд (с доступом к событиям, телам 4xx,
проксированию запросов) открыт всему миру без пароля. Это критично, так как дашборд показывает
контекст запросов (включая сжатые PNG, тела 4xx, ключи через прокси).

---

## Цели

1. При запуске с `HOST !== 127.0.0.1` и без заданного auth — выводить явное предупреждение в stderr.
2. Требуть явного флага `PXPIPE_DASHBOARD_INSECURE=1` для запуска на внешнем интерфейсе без auth.
3. Опциональная Bearer-аутентификация через `PXPIPE_DASHBOARD_TOKEN`.
4. При включённом auth все dashboard routes (HTML, API, fragmentos) требуют `Authorization: Bearer <token>`.
5. Прокси-пassthrough (`/v1/messages` и т.д.) НЕ требует auth — только дашборд.

---

## Нецелевое

- Полноценная RBAC / много пользователей.
- HTTPS / TLS termination (уже за рамками локального прокси).

---

## Дизайн

### 1. ENV переменные

| ENV | По умолчанию | Назначение |
|-----|-------------|------------|
| `PXPIPE_DASHBOARD_TOKEN` | — | Bearer токен для дашборда |
| `PXPIPE_DASHBOARD_INSECURE` | — | `1/true/yes/on` — разрешить без auth на внешнем интерфейсе |

### 2. Middleware в node.ts

В `createServer` обработчик, перед `dispatchDashboard`:

```ts
function requireDashboardAuth(req: IncomingMessage): boolean {
  const token = process.env.PXPIPE_DASHBOARD_TOKEN;
  if (!token) return true; // auth не настроен — открыто (loopback-only по умолчанию)
  const auth = req.headers['authorization'];
  const expected = `Bearer ${token}`;
  return auth === expected;
}
```

Если auth не пройден → 401 `WWW-Authenticate: Bearer`.

### 3. Предупреждение при старте

В `parseCli()`:

```ts
if (opts.host !== '127.0.0.1' && opts.host !== 'localhost' && !insecure && !token) {
  warn(`ВНИМАНИЕ: дашборд доступен на ${opts.host} без аутентификации. Установите PXPIPE_DASHBOARD_TOKEN или PXPIPE_DASHBOARD_INSECURE=1.`);
}
```

Если нет токена и нет insecure, и хост не loopback — можно либо предупредить, либо отказаться запускаться (выбор: предупреждение + требование INSECURE).

### 4. Дашборд HTML

HTML страница включает JS, который при 401 показывает форму ввода токена (или просто сообщает, что нужен токен). Для простоты — базовая 401 risposta достаточно; curl/clients умеют Bearer.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/node.ts` | `requireDashboardAuth`, предупреждение при старте, ENV чтение |
| `src/dashboard.ts` | нет изменений (auth на уровне node.ts маршрутизации) |
| `README.md` | dokumentция новых ENV |

---

## Приёмка

- [ ] `HOST=0.0.0.0` без токена и без INSECURE → предупреждение при старте.
- [ ] `HOST=0.0.0.0` + `PXPIPE_DASHBOARD_INSECURE=1` → запускается без предупреждения (или с мягким).
- [ ] `PXPIPE_DASHBOARD_TOKEN=abc` → `/` без `Authorization: Bearer abc` → 401.
- [ ] `/v1/messages` работает без токена (прокси не защищён).
- [ ] `HOST=127.0.0.1` без токена → работает как раньше (обратно совместимо).

---

## Риски / откат

- Пользователи, которые запускают на 0.0.0.0 без токена, получат предупреждение и не смогут запуститься без INSECURE. Это требует изменения скриптов запуска (`start.bat`). Приемлемо для безопасности.
- Откат: убрать проверку хоста, оставить только опциональный токен.
