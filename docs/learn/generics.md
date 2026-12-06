---
title: "Generics"
outline: [2, 3]
---

# Generics

Всего вопросов: **5**


---


---

<span class="priority-badge priority-medium">🟡 Средний приоритет</span>

## 1. Что такое дженерики и зачем они нужны?

Дженерики — это механизм Java, который позволяет классам, интерфейсам и методам принимать тип как параметр. Например, в `List<String>` тип `String` в угловых скобках указывает, что список содержит строки.

Дженерики позволяют написать код один раз и использовать его с разными типами. Например, один и тот же класс `ArrayList` подходит для списка имён (`List<String>`) и для списка целых чисел (`List<Integer>`).

Главная польза — **компилятор проверяет, что ты кладёшь в список и что получаешь из него**.

```java
List<String> names = new ArrayList<>();
names.add("Анна");
// names.add(42); // Ошибка компиляции: список принимает строки

String first = names.get(0); // Приведение к String не требуется
```

**Материалы:**
- **Статья:** [Пришел, увидел, обобщил: погружаемся в Java Generics](https://habr.com/ru/companies/sberbank/articles/416413/)

---

<span class="priority-badge priority-medium">🟡 Средний приоритет</span>

## 2. Что такое стирание типов и зачем оно нужно?

Стирание типов — это способ, которым Java реализует дженерики. Компилятор проверяет типы при компиляции, а в байт-коде заменяет параметры типа их границами. Например, `T extends Number` заменяется на `Number`, а `T` без явной границы — на `Object`. Где нужно, компилятор добавляет приведение типа.

**Зачем это сделали?** Чтобы сохранить совместимость со старым Java-кодом, написанным до появления дженериков. Один и тот же класс `ArrayList` работает и для старого кода с `List`, и для нового кода с `List<String>` или `List<Integer>`. Для каждого типа элементов отдельный класс не создаётся.

По самому объекту `ArrayList` во время выполнения обычно нельзя узнать, был ли он создан как `ArrayList<String>` или `ArrayList<Integer>`. Но если поле объявлено как `List<String>`, информация о `String` может сохраниться в метаданных **объявления поля** и быть доступна через рефлексию.

---

<span class="priority-badge priority-low">🟢 Низкий приоритет</span>

## 3. Что такое сырой тип (`raw type`) и почему его лучше избегать?

Сырой тип — это использование класса или интерфейса с дженериками без указания типа. Например, `List` вместо `List<String>`.

```java
List names = new ArrayList();
names.add(42); // Компилятор предупреждает, но пропускает
String name = (String) names.get(0); // ClassCastException
```

С `List<String>` компилятор остановит код уже на `add(42)`. Сырые типы остались для совместимости со старым кодом. [Сырые типы в Java](https://docs.oracle.com/javase/tutorial/java/generics/rawTypes.html)

---

<span class="priority-badge priority-low">🟢 Низкий приоритет</span>

## 4. Что означает `?` в дженериках?

`?` означает **неизвестный тип**. Например, `List<?>` подходит для списка строк, чисел или элементов другого типа. Это удобно, когда методу неважно, что именно лежит в списке.

```java
int count(List<?> items) {
    return items.size();
}

count(List.of("Анна", "Иван")); // 2
count(List.of(10, 20, 30));    // 3
```

Из `List<?>` можно прочитать элемент как `Object`. Добавить строку или число нельзя, потому что компилятор не знает, какой тип принимает этот список. [Wildcard в Java](https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html)

---

<span class="priority-badge priority-medium">🟡 Средний приоритет</span>

## 5. Что такое PECS и когда использовать `extends` и `super`?

PECS помогает выбрать тип списка по тому, что метод с ним делает:

- **Producer Extends** — если метод **берёт** элементы типа `T`, используй `? extends T`. Например, из `List<? extends Number>` можно читать элементы как `Number`.
- **Consumer Super** — если метод **добавляет** элементы типа `T`, используй `? super T`. Например, в `List<? super Integer>` можно добавлять `Integer`, даже если это список `Number` или `Object`.

```java
static void copyNumbers(List<? extends Number> source,
                        List<? super Number> target) {
    for (Number number : source) {
        target.add(number);
    }
}

List<Integer> source = List.of(1, 2);
List<Number> target = new ArrayList<>();
copyNumbers(source, target); // target содержит [1, 2]
```

`source` отдаёт числа, а `target` их принимает. Если из одного списка нужно и читать элементы как `T`, и добавлять в него `T`, обычно используют `List<T>`. [Рекомендации по использованию wildcard](https://docs.oracle.com/javase/tutorial/java/generics/wildcardGuidelines.html)

---
