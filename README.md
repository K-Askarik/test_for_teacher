```python
try:
    # Ввод данных
    weight = float(input("Введите ваш вес (кг): "))
    height = float(input("Введите ваш рост (см): "))

    # Проверка значений
    if weight <= 0 or height <= 0:
        print("Ошибка! Вес и рост должны быть больше нуля.")

    else:
        # Перевод роста в метры
        height = height / 100

        # Расчёт ИМТ
        bmi = weight / (height ** 2)

        print(f"Ваш индекс массы тела: {bmi:.2f}")

        # Определение категории
        if bmi < 18.5:
            print("Категория: Недостаточный вес")
        elif bmi < 25:
            print("Категория: Нормальный вес")
        elif bmi < 30:
            print("Категория: Избыточный вес")
        else:
            print("Категория: Ожирение")

except ValueError:
    print("Ошибка! Введите числовые значения.")
```
