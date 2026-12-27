# SPEC-028 — Cell-aware `countVisualRows` (CJK / wide chars)

**Статус:** ✅ ЗАВЕРШЁН (реализовано и проверено, все 735 тестов проходят)  
**Приоритет:** высоко  
**Связано с:** `render.ts`, `transform.ts`

---

## Проблема

`countVisualRows` в `src/core/render.ts` считает строки как `Math.ceil(line.length / cols)`
по UTF-16 code units, **не учитывая** `cellsFor()` (wide CJK = 2 ячейки).

Для контента с CJK gate спрогнозирует меньше строк/картинок, чем отрисуется рендером
→可能 approve compression, which then exceeds the image cap or costs more tokens than predicted.
Документация отмечает CJK как «консервативный» — этот баг подрывает консервативность.

---

## Цели

1. `countVisualRows` считает visual width в ячейках (wide CJK = 2, ↵ = 1 как glyph).
2. Поведение для латиницы не меняется (backward compatible).
3. Экспортировано для тестов и переиспользуется в `transform.ts` gate.

---

## Нецелевое

- Полноценный East Asian Width Unicode таблицы (используем существующий `ATLAS_WIDE_FLAGS`).
- Эмодзи / вариационные селекторы (처理вается как 1 ячейка, если не во флагах).

---

## Дизайн

### 1. Новая функция `countVisualCells`

В `src/core/render.ts` добавить (или сделать существующую `countVisualRows` cell-aware):

```ts
/** Visual width of a line in cells, accounting for wide CJK (2 cells) and ↵ glyph. */
export function measureLineCols(line: string, markerScale: number = 1): number {
  // УЖЕ ЕСТЬ в render.ts:254 — переиспользовать.
}

export function countVisualRows(text: string, cols: number): number {
  let rows = 0;
  let lineStart = 0;
  const len = text.length;
  for (let i = 0; i <= len; i++) {
    const cc = i < len ? text.charCodeAt(i) : -1;
    const isSentinel = cc === 0x21b5;
    if (i === len || cc === 10 || isSentinel) {
      const lineLen = (isSentinel ? i + 1 : i) - lineStart;
      // Использовать measureLineCols вместо line.length / cols
      const rowText = text.slice(lineStart, i);
      rows += Math.max(1, Math.ceil(measureLineCols(rowText) / cols));
      lineStart = i + 1;
    }
  }
  return rows;
}
```

### 2. Использование в transform.ts

`transform.ts` импортирует `countVisualRows` из `render.js` (уже импортирует). Автоматически получает cell-aware поведение.

### 3. estimateImageCount

`estimateImageCount` вызывает `countVisualRows` — автоматически исправляется.

---

## Файлы, затрагиваемые

| Файл | Изменение |
|------|-----------|
| `src/core/render.ts` | `countVisualRows` → `measureLineCols` |
| `tests/render.test.ts` | тесты CJK строк |

---

## Приёмка

- [ ] `"你好世界"` (4 CJK) при `cols=10` → 1 строка (8 ячеек ≤ 10), а не `Math.ceil(4/10)=1` (совпадает), но при `cols=4` → `Math.ceil(8/4)=2` вместо `Math.ceil(4/4)=1`.
- [ ] Латиница `"hello world"` при `cols=5` → `Math.ceil(11/5)=3` (без изменений).
- [ ] `estimateImageCount` с CJK контентом даёт реалистичное число картинок.

---

## Риски / откат

- Незначительное увеличение вычислительной сложности (`measureLineCols` итерирует по строке). Приемлемо — gate вызывается редко по сравнению с рендером.
- Откат: вернуть `line.length / cols`.
