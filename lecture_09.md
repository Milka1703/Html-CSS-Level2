# HTML и CSS, уровень 2: адаптивная верстка и мобильные версии

## Создание адаптивного макета с учетом версии для мобильных

Адаптивный дизайн позволяет веб-страницам корректно отображаться на различных устройствах с разными размерами экрана.

### Принципы адаптивного дизайна:

1. **Гибкие сетки** - использование относительных единиц измерения
2. **Гибкие изображения** - масштабирование изображений под контейнер
3. **Медиа-запросы** - изменение стилей в зависимости от характеристик устройства

### Гибкие сетки:

Использование относительных единиц вместо фиксированных пикселей:

```css
.container {
  width: 90%;           /* вместо 960px */
  max-width: 1200px;
  margin: 0 auto;
}

.column {
  width: 33.333%;      /* вместо 320px */
  float: left;
  padding: 0 10px;
}
```

### Гибкие изображения:

```css
img, video {
  max-width: 100%;
  height: auto;
}
```

### Медиа-запросы:

#### Базовые синтаксис:
```css
@media screen and (max-width: 768px) {
  /* Стили для планшетов */
}

@media screen and (max-width: 480px) {
  /* Стили для мобильных устройств */
}

@media screen and (min-width: 1200px) {
  /* Стили для больших экранов */
}
```

#### Общие точки останова (breakpoints):
```css
/* Мобильные устройства */
@media (max-width: 767px) { }

/* Планшеты */
@media (min-width: 768px) and (max-width: 1023px) { }

/* Настольные компьютеры */
@media (min-width: 1024px) and (max-width: 1200px) { }

/* Большие экраны */
@media (min-width: 1201px) { }
```

### Responsive design с Flexbox:
```css
.flex-container {
  display: flex;
  flex-wrap: wrap;
}

.flex-item {
  flex: 1 1 300px;    /* гибкий элемент минимум 300px */
}

@media (max-width: 768px) {
  .flex-container {
    flex-direction: column;
  }
}
```

### Responsive design с Grid:
```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}
```

### Метатег для мобильных устройств:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Пример адаптивной верстки:
```css
/* Базовые стили */
.main-container {
  display: grid;
  grid-template-columns: 1fr 300px;
  gap: 20px;
  padding: 20px;
}

@media (max-width: 768px) {
  .main-container {
    grid-template-columns: 1fr;
  }
  
  .sidebar {
    order: -1;  /* Перемещение сайдбара вверх */
  }
}

@media (max-width: 480px) {
  .main-container {
    padding: 10px;
    gap: 10px;
  }
}
```