# HTML и CSS, уровень 2: оформление элементов форм

## Использование CSS для оформления элементов форм

HTML-формы - важная часть взаимодействия с пользователем. Правильное оформление форм улучшает UX и делает сайт более привлекательным.

### Основные элементы форм:
- `<input>` - поля ввода
- `<textarea>` - многострочное поле
- `<select>` - выпадающий список
- `<button>` - кнопки
- `<label>` - метки
- `<fieldset>` и `<legend>` - группировка элементов

### Стилизация полей ввода:
```css
.form-input {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

.form-input:focus {
  outline: none;  /* Убираем стандартную обводку */
  border-color: #3498db;
  box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
}

.form-input::placeholder {
  color: #999;
}

/* Различные типы input */
.input-email {
  border-left: 4px solid #3498db;
}

.input-password {
  border-left: 4px solid #e74c3c;
}
```

### Стилизация кнопок:
```css
.btn {
  display: inline-block;
  padding: 12px 24px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  text-align: center;
  transition: background-color 0.3s ease;
}

.btn:hover {
  background-color: #2980b9;
}

.btn:active {
  transform: translateY(1px);
}

.btn-primary {
  background-color: #2ecc71;
}

.btn-secondary {
  background-color: #95a5a6;
}

.btn:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}
```

### Стилизация выпадающего списка:
```css
.custom-select {
  position: relative;
  display: inline-block;
}

.custom-select select {
  width: 100%;
  padding: 12px 40px 12px 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: white;
  appearance: none;  /* Убираем стандартный внешний вид */
  background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%236b7280' stroke-linecap='round' stroke-linejoin='round' stroke-width='1.5' d='M6 8l4 4 4-4'/%3e%3c/svg%3e");
  background-position: right 12px center;
  background-repeat: no-repeat;
  background-size: 16px 12px;
}

/* Стилизация textarea */
.form-textarea {
  width: 100%;
  min-height: 120px;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  resize: vertical;  /* Разрешаем изменение только по вертикали */
}
```

### Организация формы:
```css
.form-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
}

.form-row {
  display: flex;
  gap: 15px;
}

.form-row .form-group {
  flex: 1;
}
```

### Стилизация специфичных элементов:
```css
/* Чекбоксы и радио-кнопки */
.custom-checkbox,
.custom-radio {
  position: relative;
  padding-left: 30px;
  cursor: pointer;
}

.custom-checkbox input,
.custom-radio input {
  opacity: 0;
  position: absolute;
}

.custom-checkbox::before,
.custom-radio::before {
  content: '';
  position: absolute;
  left: 0;
  top: 4px;
  width: 20px;
  height: 20px;
  border: 2px solid #ddd;
  background-color: white;
}

.custom-checkbox input:checked + label::before {
  background-color: #3498db;
  border-color: #3498db;
}

.custom-checkbox input:checked + label::after {
  content: '✓';
  position: absolute;
  left: 6px;
  top: 2px;
  color: white;
  font-size: 14px;
}
```