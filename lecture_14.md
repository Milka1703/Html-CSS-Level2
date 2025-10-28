# HTML и CSS, уровень 2: практическая работа - формы

## Практическая работа: создание HTML-формы с идеальной доступностью

В этой практической работе вы создадите полностью доступную HTML-форму, применяя все полученные знания о семантике, валидации и доступности.

### Задание 1: Структура формы
Создайте форму регистрации с полями:
- Имя (обязательное)
- Фамилия (обязательное)
- Email (обязательное, с валидацией)
- Пароль (обязательное, не менее 8 символов)
- Подтверждение пароля
- Дата рождения
- Пол (радио-кнопки)
- Интересы (чекбоксы)
- Комментарии (textarea)
- Кнопка отправки

### Задание 2: Семантическая разметка
- Используйте теги `<form>`, `<fieldset>`, `<legend>`
- Примените правильные `<label>` для всех полей
- Используйте подходящие `type` для input'ов

### Задание 3: Валидация
- Примените HTML-атрибуты валидации (`required`, `minlength`, `pattern`)
- Используйте CSS для визуальной индикации валидных/невалидных полей

### Задание 4: Доступность
- Добавьте ARIA-атрибуты где необходимо
- Обеспечьте правильную навигацию с клавиатуры
- Создайте стили для состояния фокуса

### Пример начальной структуры:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Регистрация</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <main>
        <h1>Регистрация пользователя</h1>
        <form id="registration-form" action="#" method="post">
            <fieldset>
                <legend>Личная информация</legend>
                
                <div class="form-group">
                    <label for="first-name">Имя <span aria-label="обязательное поле">*</span></label>
                    <input type="text" 
                           id="first-name" 
                           name="first-name" 
                           required
                           aria-describedby="first-name-error">
                    <div id="first-name-error" class="error-message" role="alert" aria-live="polite"></div>
                </div>
                
                <div class="form-group">
                    <label for="last-name">Фамилия <span aria-label="обязательное поле">*</span></label>
                    <input type="text" 
                           id="last-name" 
                           name="last-name" 
                           required>
                </div>
                
                <div class="form-group">
                    <label for="email">Email <span aria-label="обязательное поле">*</span></label>
                    <input type="email" 
                           id="email" 
                           name="email" 
                           required>
                </div>
            </fieldset>
            
            <!-- Другие поля формы -->
            
            <button type="submit">Зарегистрироваться</button>
        </form>
    </main>
</body>
</html>
```

### Пример CSS для доступности:
```css
/* Базовая стилизация формы */
.form-group {
    margin-bottom: 20px;
}

.form-group label {
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 10px;
    border: 2px solid #ddd;
    border-radius: 4px;
    font-size: 16px;
}

/* Визуализация валидации */
.form-group input:valid {
    border-color: #2ecc71;
}

.form-group input:invalid:not(:placeholder-shown) {
    border-color: #e74c3c;
}

/* Стили для фокуса */
.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    outline: none;
    border-color: #3498db;
    box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
}

/* Сообщения об ошибках */
.error-message {
    color: #e74c3c;
    font-size: 14px;
    margin-top: 5px;
    display: none;
}

.error-message[aria-live="assertive"] {
    display: block;
}

/* Скрытие элементов, но доступных для скринридера */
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

/* Кнопка отправки */
button[type="submit"] {
    background-color: #3498db;
    color: white;
    padding: 12px 24px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
}

button[type="submit"]:hover {
    background-color: #2980b9;
}

button[type="submit"]:focus {
    outline: 2px solid #2c3e50;
    outline-offset: 2px;
}
```

### Рекомендации:
1. Проверьте работу формы с клавиатуры
2. Используйте инструменты доступности (axe, WAVE)
3. Тестируйте с экранной читалкой
4. Убедитесь в наличии визуальной обратной связи
5. Проверьте контрастность текста