# HTML и CSS, уровень 2: селекторы валидации и доступность

## Селекторы валидации

CSS предоставляет псевдоклассы для указания состояния валидации полей формы, что позволяет визуально отображать статус ввода данных пользователем.

### Псевдоклассы валидации:

#### Общие псевдоклассы:
```css
/* Поле проходит проверку (валидно) */
:valid {
  border-color: #2ecc71;  /* зеленая граница */
  box-shadow: 0 0 5px rgba(46, 204, 113, 0.3);
}

/* Поле не проходит проверку (невалидно) */
:invalid {
  border-color: #e74c3c;  /* красная граница */
  box-shadow: 0 0 5px rgba(231, 76, 60, 0.3);
}

/* Поле, которое требуется заполнить */
:required {
  border-left: 4px solid #e74c3c;
}

/* Поле, которое необязательно */
:optional {
  border-left: 4px solid #3498db;
}

/* Поле, в котором пользователь уже вводил данные */
:user-valid {
  /* Поддерживается не во всех браузерах */
}

:user-invalid {
  /* Поддерживается не во всех браузерах */
}
```

### Пример использования:
```html
<form>
  <input type="email" required placeholder="Email">
  <input type="password" required minlength="8" placeholder="Пароль">
</form>
```

```css
/* Стили для валидных полей */
input:valid {
  background-color: rgba(46, 204, 113, 0.1);
}

/* Стили для невалидных полей */
input:invalid {
  background-color: rgba(231, 76, 60, 0.1);
}

/* Убираем стили при фокусе, чтобы не мешать вводу */
input:focus:invalid,
input:focus:valid {
  box-shadow: none;
}
```

### Уточнение условий:
```css
/* Только для полей, которые в фокусе */
input:focus:invalid {
  border-color: #c0392b;
}

/* Только для полей, которые потеряли фокус */
input:not(:focus):invalid {
  border-color: #e74c3c;
}

/* Поле с определенным типом */
input[type="email"]:valid {
  border-color: #2ecc71;
}

input[type="email"]:invalid {
  border-color: #e74c3c;
}
```

## Вопросы доступности, использование свойств label и aria-

### Семантические элементы и label:
```html
<!-- Правильно -->
<label for="email">Email:</label>
<input type="email" id="email" name="email">

<!-- Или -->
<label>
  Email:
  <input type="email" name="email">
</label>

<!-- Для чекбоксов и радио-кнопок -->
<label>
  <input type="checkbox" name="terms" value="agree">
  Согласен с условиями
</label>
```

### ARIA (Accessible Rich Internet Applications) атрибуты:

#### Основные ARIA атрибуты:
```html
<!-- Описание для элемента -->
<input type="text" aria-label="Поиск по сайту" placeholder="Введите запрос...">

<!-- Связь с описанием -->
<div id="search-description">Введите поисковый запрос и нажмите Enter</div>
<input type="search" aria-describedby="search-description">

<!-- Роль элемента -->
<div role="button" tabindex="0" aria-pressed="false">Переключатель</div>

<!-- Статус и свойства -->
<div role="progressbar" aria-valuenow="50" aria-valuemin="0" aria-valuemax="100">
  <span>50%</span>
</div>
```

### Распространенные ARIA атрибуты:
- `aria-label` - метка для элемента
- `aria-labelledby` - связь с элементом, который содержит метку
- `aria-describedby` - описание элемента
- `aria-hidden` - скрывает элемент от вспомогательных технологий
- `aria-required` - указывает, что поле обязательно
- `aria-invalid` - указывает, что содержимое невалидно
- `aria-live` - указывает, что содержимое может изменяться

### Пример формы с доступностью:
```html
<form>
  <fieldset>
    <legend>Контактная информация</legend>
    
    <div class="form-group">
      <label for="full-name">Полное имя</label>
      <input type="text" 
             id="full-name" 
             name="full-name" 
             required
             aria-describedby="name-help">
      <div id="name-help" class="help-text">Введите ваше полное имя</div>
    </div>
    
    <div class="form-group">
      <label for="email">Email</label>
      <input type="email" 
             id="email" 
             name="email" 
             required
             aria-invalid="false">
    </div>
    
    <button type="submit">Отправить</button>
  </fieldset>
</form>
```

### CSS для доступности:
```css
/* Визуальная индикация фокуса */
input:focus,
button:focus {
  outline: 2px solid #3498db;
  outline-offset: 2px;
}

/* Скрываем элементы, но оставляем доступными для скринридера */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* Контрастность текста */
.high-contrast {
  color: #000;
  background: #fff;
}
```