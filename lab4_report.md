# Лабораторная работа №4
## Продвинутые объекты в JavaScript: классы, наследование и функции-конструкторы

---

## Цель работы

Изучить механизмы объектно-ориентированного программирования в JavaScript: создание классов, реализацию наследования через `extends` и `super`, а также альтернативный подход с использованием функций-конструкторов и цепочки прототипов. Дополнительно — освоить синтаксис опциональной цепочки (`?.`).

---

## Теоретическая часть

### Классы в JavaScript

Классы в JS — это синтаксический сахар над прототипным наследованием. Объявляются через ключевое слово `class`, конструктор определяется методом `constructor()`.

**Наследование** реализуется через `extends`. Дочерний класс обязан вызвать `super()` перед обращением к `this`.

**Переопределение методов (overriding)** — дочерний класс может переопределить метод родителя, при необходимости вызвав родительскую версию через `super.метод()`.

### Функции-конструкторы

До появления классов (ES6) объекты создавались через функции-конструкторы и `new`. Наследование строилось вручную через `Object.create()` и `call()`:

```js
ChildFunc.prototype = Object.create(ParentFunc.prototype);
ChildFunc.prototype.constructor = ChildFunc;
```

### Опциональная цепочка (`?.`)

Позволяет безопасно обращаться к свойствам и методам потенциально `null`/`undefined` значений без ошибок:

```js
obj?.property       // undefined вместо TypeError
obj?.method?.()     // безопасный вызов метода
```

---

## Практическая часть

### Задание 1 — Базовый класс `Item`

Создан класс `Item`, представляющий инвентарный предмет с тремя свойствами и двумя методами.

```js
class Item {
    constructor(name, weight, rarity) {
        this.name = name;
        this.weight = weight;
        this.rarity = rarity;
    }

    getInfo() {
        return `[Item] ${this.name} | Вес: ${this.weight} | Редкость: ${this.rarity}`;
    }

    setWeight(newWeight) {
        this.weight = newWeight;
    }
}
```

| Метод | Описание |
|---|---|
| `getInfo()` | Возвращает строку с описанием предмета |
| `setWeight(newWeight)` | Обновляет вес предмета |

---

### Задание 2 — Дочерний класс `Weapon`

Класс `Weapon` расширяет `Item`, добавляя свойства `damage` и `durability`, а также методы управления состоянием оружия.

```js
class Weapon extends Item {
    constructor(name, weight, rarity, damage, durability) {
        super(name, weight, rarity);
        this.damage = damage;
        this.durability = durability;
    }

    use() {
        if (this.durability > 0) {
            this.durability = Math.max(0, this.durability - 10);
            console.log(`Вы использовали ${this.name}. Прочность: ${this.durability}%`);
        } else {
            console.log(`${this.name} сломано! Требуется ремонт.`);
        }
    }

    repair() {
        this.durability = 100;
        console.log(`${this.name} отремонтировано.`);
    }

    getInfo() {
        return `${super.getInfo()} | Урон: ${this.damage} | Прочность: ${this.durability}%`;
    }
}
```

| Метод | Описание |
|---|---|
| `use()` | Уменьшает прочность на 10 за использование; блокирует использование при 0 |
| `repair()` | Восстанавливает прочность до 100% |
| `getInfo()` | Переопределяет родительский метод, добавляя урон и прочность |

---

### Задание 3 — Тестирование классов

```js
const mySword = new Weapon("Excalibur", 5.2, "legendary", 100, 100);
console.log(mySword.getInfo());
mySword.use();
console.log(`Прочность после боя: ${mySword.durability}`);
mySword.repair();
```

**Вывод в консоль:**

```
=== Тестирование классов ===
[Item] Excalibur | Вес: 5.2 | Редкость: legendary | Урон: 100 | Прочность: 100%
Вы использовали Excalibur. Прочность: 90%
Прочность после боя: 90
Excalibur отремонтировано.
```

---

### Задание 4 — Опциональная цепочка

```js
const inventory = {
    activeSlot: mySword,
    backupSlot: null
};

console.log(inventory.activeSlot?.damage);         // 100
console.log(inventory.backupSlot?.damage);         // undefined
console.log(inventory.backupSlot?.getInfo?.());    // undefined
```

**Вывод в консоль:**

```
=== Тестирование опциональной цепочки ===
Урон активного оружия: 100
Урон запасного оружия: undefined
Инфо запасного оружия: undefined
```

Оператор `?.` позволил обратиться к свойствам `null`-значения без выброса исключения `TypeError`.

---

### Задание 5 — Функции-конструкторы

Реализована аналогичная иерархия через функции-конструкторы — подход, применявшийся до ES6.

```js
function ItemFunc(name, weight, rarity) {
    this.name = name;
    this.weight = weight;
    this.rarity = rarity;
}
ItemFunc.prototype.getInfo = function() {
    return `[ItemFunc] ${this.name} (${this.rarity})`;
};

function WeaponFunc(name, weight, rarity, damage, durability) {
    ItemFunc.call(this, name, weight, rarity); // вызов родительского конструктора
    this.damage = damage;
    this.durability = durability;
}
WeaponFunc.prototype = Object.create(ItemFunc.prototype);
WeaponFunc.prototype.constructor = WeaponFunc;

WeaponFunc.prototype.use = function() {
    if (this.durability > 0) this.durability -= 10;
};
```

**Тестирование:**

```js
const oldBow = new WeaponFunc("Старый лук", 1.5, "common", 10, 50);
console.log(oldBow.getInfo());
```

**Вывод:**

```
=== Тестирование функций-конструкторов ===
[ItemFunc] Старый лук (common)
```

---

## Сравнение подходов

| Критерий | Классы (`class`) | Функции-конструкторы |
|---|---|---|
| Синтаксис | Чистый, декларативный | Многословный, ручной |
| Наследование | `extends` + `super()` | `Object.create()` + `.call()` |
| Читаемость | Высокая | Средняя |
| Совместимость | ES6+ | ES5 и выше |
| Внутренний механизм | Прототипы (тот же) | Прототипы |

Оба подхода используют одну и ту же прототипную модель JavaScript «под капотом». Синтаксис классов является лишь более удобной и читаемой её записью.

---

## Вывод

В ходе лабораторной работы были изучены и применены на практике:

- создание классов и объектов через `class` и `constructor`;
- реализация наследования с помощью `extends` и вызовом `super()`;
- переопределение методов родительского класса;
- создание иерархии объектов через функции-конструкторы и прототипы;
- безопасное обращение к свойствам через оператор опциональной цепочки `?.`.

Класс-синтаксис предпочтителен для современных проектов ввиду лаконичности и читаемости. Знание функций-конструкторов необходимо для понимания устаревшего кода и глубинных механизмов языка.
