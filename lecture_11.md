# HTML и CSS, уровень 2: меню, анимации и шрифты

## Создание выпадающего меню

Выпадающие меню - важная часть навигации на веб-сайтах. Рассмотрим несколько подходов к созданию выпадающих меню.

### Базовое горизонтальное меню:
```html
<nav>
  <ul class="main-menu">
    <li><a href="#">Главная</a></li>
    <li class="dropdown">
      <a href="#">Каталог</a>
      <ul class="submenu">
        <li><a href="#">Электроника</a></li>
        <li><a href="#">Одежда</a></li>
        <li><a href="#">Книги</a></li>
      </ul>
    </li>
    <li><a href="#">О нас</a></li>
    <li><a href="#">Контакты</a></li>
  </ul>
</nav>
```

```css
.main-menu {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
}

.main-menu > li {
  position: relative;
}

.main-menu a {
  display: block;
  padding: 15px 20px;
  text-decoration: none;
  color: #333;
}

.dropdown:hover .submenu {
  display: block;
}

.submenu {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  background: #fff;
  min-width: 200px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  list-style: none;
  padding: 0;
  margin: 0;
}

.submenu a {
  padding: 10px 15px;
}

.submenu a:hover {
  background-color: #f0f0f0;
}
```

### Альтернативные решения:
- Использование `visibility: hidden/visible` вместо `display`
- Анимация появления/исчезновения с помощью transitions
- Использование JavaScript для большей интерактивности

## Трансформации, переходы и анимация

### Transition - плавные переходы:
```css
.button {
  background-color: #3498db;
  transition: background-color 0.3s ease, transform 0.2s ease;
}

.button:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
}

/* Переход с разными длительностями для разных свойств */
.card {
  transition: 
    transform 0.3s ease,
    box-shadow 0.2s ease,
    opacity 0.5s ease;
}
```

### Animation - сложные анимации:
```css
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.fade-in {
  animation: fadeIn 1s ease-in-out;
}

/* Анимация загрузки */
@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.spinner {
  animation: spin 1s linear infinite;
}

/* Сложная анимация с задержкой */
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}

.bounce {
  animation: bounce 1s ease infinite;
}
```

### Свойства анимаций:
```css
.animated-element {
  animation-name: myAnimation;
  animation-duration: 2s;
  animation-timing-function: ease-in-out;
  animation-delay: 0.5s;
  animation-iteration-count: infinite;  /* или конкретное число */
  animation-direction: alternate;      /* или normal, reverse, alternate-reverse */
  animation-fill-mode: forwards;       /* или none, backwards, both */
  animation-play-state: running;       /* или paused */
}

/* Короткая запись */
.animated-element {
  animation: myAnimation 2s ease-in-out 0.5s infinite alternate forwards;
}
```

## Использование загружаемых шрифтов

CSS позволяет использовать шрифты, не установленные на компьютере пользователя.

### Подключение шрифтов с помощью @font-face:
```css
@font-face {
  font-family: 'CustomFont';
  src: url('fonts/custom-font.woff2') format('woff2'),
       url('fonts/custom-font.woff') format('woff');
  font-weight: normal;
  font-style: normal;
  font-display: swap;  /* улучшает производительность */
}

.custom-text {
  font-family: 'CustomFont', Arial, sans-serif;
}
```

### Подключение шрифта из внешнего источника:
```css
@import url('https://fonts.googleapis.com/css2?family=Open+Sans:wght@300;400;600;700&display=swap');

.body-text {
  font-family: 'Open Sans', sans-serif;
}
```

### Оптимизация шрифтов:
- Используйте форматы WOFF и WOFF2
- Ограничьте количество вариантов шрифта
- Используйте `font-display: swap` для улучшения производительности
- Загружайте только необходимые начертания