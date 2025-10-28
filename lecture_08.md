# HTML и CSS, уровень 2: визуальные эффекты и градиенты

## Визуальные эффекты (градиенты, тени, фон)

CSS позволяет создавать различные визуальные эффекты без использования изображений, что улучшает производительность и адаптивность.

### Градиенты:

#### Линейные градиенты:
```css
.linear-gradient {
  background: linear-gradient(direction, color-stop1, color-stop2, ...);
}

/* Примеры */
.bg-linear {
  background: linear-gradient(to right, #ff7e5f, #feb47b);  /* горизонтальный */
  background: linear-gradient(45deg, #ff7e5f, #feb47b);     /* под углом */
  background: linear-gradient(to bottom, red, yellow, green); /* с тремя цветами */
}
```

#### Радиальные градиенты:
```css
.radial-gradient {
  background: radial-gradient(shape size at position, start-color, ..., last-color);
}

/* Пример */
.bg-radial {
  background: radial-gradient(circle, #ff7e5f, #feb47b);
}
```

#### Конические градиенты:
```css
.conic-gradient {
  background: conic-gradient(from angle at position, color-stop1, color-stop2, ...);
}

/* Пример */
.bg-conic {
  background: conic-gradient(red, yellow, green, blue, red);
}
```

### Тени:

#### Тени текста:
```css
.text-shadow {
  text-shadow: h-offset v-offset blur-radius color;
}

/* Пример */
.drop-shadow {
  text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
}
```

#### Тени элементов:
```css
.box-shadow {
  box-shadow: h-offset v-offset blur-radius spread-radius color inset;
}

/* Примеры */
.shadow-soft {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.shadow-inset {
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.1);
}
```

### Фоны:

#### Множественные фоны:
```css
.multiple-bg {
  background: 
    url(image1.jpg) top left no-repeat,
    url(image2.jpg) bottom right no-repeat,
    linear-gradient(to bottom, #fff, #000);
}
```

#### Фиксированный фон:
```css
.fixed-bg {
  background-attachment: fixed;
}
```

#### Обрезка фона:
```css
.bg-clip {
  background-clip: border-box;    /* по границе */
  background-clip: padding-box;   /* по внутреннему отступу */
  background-clip: content-box;   /* по размеру контента */
  background-clip: text;          /* текст как маска для фона */
}
```

### Дополнительные визуальные эффекты:

#### Скругление углов:
```css
.border-radius {
  border-radius: 10px;
  border-top-left-radius: 5px;
}
```

#### Прозрачность:
```css
.opacity {
  opacity: 0.8;
}
```

#### Фильтры:
```css
.filters {
  filter: blur(5px) brightness(1.1) contrast(1.2);
}
```