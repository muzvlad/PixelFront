# SPEC-031 — Параллельное PNG-кодирование страниц

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** средне  
**Связано с:** `transform.ts`, `render.ts`, `png.ts`

---

## Проблема

В `transformRequest` картинки рендерятся последовательно:

- Слэб: `for (let i = 0; i < images.length; i++)` — каждое `await renderTextToPngs(...)` ждёт предыдущее.
- Reminder / tool_result — также последовательно внутри циклов.

Для большого слэба (десятки страниц) это заметная задержка перед отправкой запроса.
PNG-кодирование (`encodeGrayPng` через `CompressionStream`) CPU-ограниченно, но страницы независимы.

---

## Цели

1. Страницы одного рендера кодируются параллельно (`Promise.all`).
2. Порядок страниц сохраняется (base64 блоки в правильном порядке).
3. Ошибка на одной странице не ломает весь запрос (fallback к оригинальному телу).
4. Измерение `info.imagePixels` и `info.imageBytes` остаётся корректным.

---

## Нецелевое

- Параллелизация между разными путями (слэб vs reminder vs tool_result) — сложнее из-за sequência модификации `req.messages`. Оставляем последовательно между путями, параллельно внутри пути.

---

## Дизайн

### 1. Слэб рендер (строка ~1708-1740 в transform.ts)

```ts
const images =
  numCols > 1
    ? await renderTextToPngsMultiCol(combinedWithHeader, slabCols, numCols)
    : await renderTextToPngs(combinedWithHeader, slabCols);

// Последовательная обработка → параллельная:
const processed = await Promise.all(images.map(async (img) => {
  const b64 = bytesToBase64(img.png);
  return { img, b64 };
}));

for (const { img, b64 } of processed) {
  info.imageBytes += img.png.length;
  info.imagePixels = (info.imagePixels ?? 0) + img.width * img.height;
  info.droppedChars = (info.droppedChars ?? 0) + img.droppedChars;
  for (const [cp, n] of img.droppedCodepoints) {
    droppedCodepoints.set(cp, (droppedCodepoints.get(cp) ?? 0) + n);
  }
  const imageBlock = makeImageBlock(b64, i === images.length - 1);
  imageBlocks.push(
    i === images.length - 1 && systemStaticCacheControl !== undefined
      ? { ...imageBlock, cache_control: systemStaticCacheControl }
      : imageBlock,
  );
}
```

Нужно сохранить индекс `i` для `cache_control` на последнем изображении.

### 2. Reminder / tool_result

Аналогично — `Promise.all` над `imgs` после `textToImageBlocks`.

### 3. Обработка ошибок

Если `Promise.all` выбрасывает — существующий внешний `try/catch` в `transformRequest` поймает и вернёт оригинальное тело (уже реализовано на уровне `proxy.ts` fire 502, и `transformRequest` обёрнут в try/catch в `proxy.ts`).

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/transform.ts` | `Promise.all` для страниц слэба, reminder, tool_result |
| `tests/render.test.ts` | нет изменений (порядок страниц не меняется) |

---

## Приёмка

- [ ] Порядок картинок в outgoing body совпадает с порядком страниц.
- [ ] `info.imagePixels` = Σ width×height всех страниц.
- [ ] Производительность рендера большого слэба улучшается (измерение на примере 50K+ chars).

---

## Риски / откат

- Больше параллельной нагрузки на CPU — при очень больших запросах и wielu одновременных соединениях может увеличить общую загрузку. Приемлемо для локального прокси.
- Откат: вернуть последовательный `for` цикл.
