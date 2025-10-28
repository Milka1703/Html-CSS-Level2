# HTML и CSS, уровень 2: flex-блоки и позиционирование

## Способы верстки макета страницы

Существует несколько подходов к верстке макетов веб-страниц:

### Классические методы:
- Float-based layout
- Table-based layout
- Positioning (absolute, relative)

### Современные методы:
- Flexbox
- CSS Grid
- Multi-column layout

## Использование flex-блоков и другие решения

Flexbox (Flexible Box Layout) - это современный метод выравнивания и распределения пространства между элементами.

### Основные свойства контейнера:
```css
.flex-container {
  display: flex;              /* или inline-flex */
  flex-direction: row;        /* row, column, row-reverse, column-reverse */
  justify-content: flex-start; /* flex-start, flex-end, center, space-between, space-around */
  align-items: stretch;       /* stretch, flex-start, flex-end, center, baseline */
  flex-wrap: nowrap;          /* nowrap, wrap, wrap-reverse */
  align-content: flex-start;  /* когда строк несколько */
}
```

### Основные свойства элементов:
```css
.flex-item {
  flex-grow: 0;               /* насколько элемент увеличивается */
  flex-shrink: 1;             /* насколько элемент уменьшается */
  flex-basis: auto;           /* начальный размер элемента */
  /* или короткая запись: */
  flex: 0 1 auto;
  align-self: auto;           /* выравнивание конкретного элемента */
}
```

### Примеры использования:
```css
/* Центрирование элемента */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Равномерное распределение */
.distribute {
  display: flex;
}
.distribute > * {
  flex: 1;
}
```

## Позиционирование и центровка элемента

CSS предоставляет несколько способов позиционирования элементов.

### Типы позиционирования:
- `static` - по умолчанию, в потоке документа
- `relative` - относительное смещение от нормального положения
- `absolute` - абсолютное позиционирование относительно ближайшего позиционированного родителя
- `fixed` - фиксированное позиционирование относительно окна просмотра
- `sticky` - комбинация relative и fixed

### Центровка элементов:

#### Центровка по горизонтали:
```css
.center-horizontal {
  margin: 0 auto;             /* для блочных элементов с фиксированной шириной */
}
```

#### Центровка по вертикали:
```css
/* Метод 1: Transform */
.center-both {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

/* Метод 2: Flexbox */
.flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Метод 3: Grid */
.grid-center {
  display: grid;
  place-items: center;
}
```