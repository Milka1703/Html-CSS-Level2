# HTML и CSS, уровень 2: списки, счетчики и преобразования

## Оформление списков и счетчики

HTML предоставует несколько типов списков: упорядоченные, неупорядоченные и списки определений. CSS позволяет кастомизировать их отображение.

### Свойства для оформления списков:

#### Тип маркера:
```css
ul {
  list-style-type: disc;    /* или circle, square, none */
}

ol {
  list-style-type: decimal; /* или upper-roman, lower-alpha, upper-alpha, и другие */
}
```

#### Свойство list-style:
```css
.my-list {
  list-style: square inside url('custom-marker.png');
  /* или */
  list-style: none;  /* убирает маркеры */
}
```

#### Позиция маркера:
```css
.list-inside {
  list-style-position: inside;  /* маркер внутри */
}

.list-outside {
  list-style-position: outside; /* маркер снаружи (по умолчанию) */
}
```

### Кастомные счетчики:

CSS позволяет создавать собственные счетчики с помощью свойств `counter-reset`, `counter-increment` и `content`.

```css
/* Сброс счетчика */
ol {
  counter-reset: item-counter;
}

/* Увеличение счетчика */
li {
  counter-increment: item-counter;
}

/* Отображение счетчика */
li::before {
  content: counter(item-counter) ". ";
}
```

### Примеры кастомных списков:
```css
.custom-counter {
  counter-reset: custom-counter;
  list-style: none;
}

.custom-counter li {
  counter-increment: custom-counter;
}

.custom-counter li::before {
  content: "[" counter(custom-counter) "] ";
  font-weight: bold;
  margin-right: 5px;
}
```

## Преобразование визуального представления элементов

CSS transform позволяет изменять форму, размер и положение элемента без изменения содержания документа.

### Основные функции transform:

#### 2D трансформации:
```css
.translate {
  transform: translate(50px, 100px);    /* перемещение */
}

.rotate {
  transform: rotate(30deg);             /* вращение */
}

.scale {
  transform: scale(1.5, 2);             /* масштабирование (x, y) */
}

.skew {
  transform: skew(30deg, 20deg);        /* наклон (x, y) */
}

.matrix {
  transform: matrix(1, 0.1, 0.2, 1, 0, 0);  /* комбинация всех трансформаций */
}
```

#### 3D трансформации:
```css
.rotate-3d {
  transform: rotateX(30deg) rotateY(20deg) rotateZ(10deg);
}

.perspective {
  transform: perspective(1000px) rotateY(40deg);
}
```

### Свойства для 3D трансформаций:
```css
.parent {
  perspective: 1000px;          /* глубина 3D пространства */
  transform-style: preserve-3d; /* сохранение 3D для потомков */
}

.child {
  transform: translateZ(50px);  /* смещение по оси Z */
}
```

### Пример использования:
```css
.menu-item {
  transition: transform 0.3s ease;
}

.menu-item:hover {
  transform: scale(1.1);
}
```