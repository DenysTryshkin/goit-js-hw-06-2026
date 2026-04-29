# Homework

## Topic 10: OOP (Object-Oriented Programming). Classes

---

## Task 1: User Account

Work on this task in the file `task-1.js`.

Before being fired, a developer broke the source code for managing user accounts in our food delivery service. Your task is to refactor the methods of the `customer` object by adding missing `this` references when accessing object properties.

Use the starter code below. After defining the object, we added method calls. The results are printed to the console. Do NOT change them.

```js
const customer = {
  username: "Mango",
  balance: 24000,
  discount: 0.1,
  orders: ["Burger", "Pizza", "Salad"],

  getBalance() {
    return balance;
  },
  getDiscount() {
    return discount;
  },
  setDiscount(value) {
    discount = value;
  },
  getOrders() {
    return orders;
  },
  addOrder(cost, order) {
    balance -= cost - cost * discount;
    orders.push(order);
  },
};
```

### Expected behavior:

```js
customer.setDiscount(0.15);
console.log(customer.getDiscount()); // 0.15
customer.addOrder(5000, "Steak");
console.log(customer.getBalance()); // 19750
console.log(customer.getOrders()); // ["Burger", "Pizza", "Salad", "Steak"]
```

### Mentor checklist:

* `customer` object is declared correctly
* Methods use `this` correctly
* `getDiscount()` returns current discount
* `setDiscount()` updates discount
* `getBalance()` returns current balance
* `getOrders()` returns orders array
* `addOrder()` updates balance and orders

---

## Task 2: Storage

Work on this task in the file `task-2.js`.

Create a class `Storage` for managing a warehouse inventory. The class takes one argument — an initial array of items, stored in a **private property** `items`.

### Methods:

* `getItems()` — returns the current items
* `addItem(newItem)` — adds a new item
* `removeItem(itemToRemove)` — removes an item

### Example:

```js
const storage = new Storage(["Nanitoids", "Prolonger", "Antigravitator"]);
console.log(storage.getItems());
storage.addItem("Droid");
console.log(storage.getItems());
storage.removeItem("Prolonger");
console.log(storage.getItems());
```

### Mentor checklist:

* Class `Storage` is declared
* Methods: `getItems`, `addItem`, `removeItem`
* `items` is a private property
* Methods correctly modify and return private data
* No public `items` property exists

---

## Task 3: String Builder

Work on this task in the file `task-3.js`.

Create a class `StringBuilder` that takes one argument `initialValue` and stores it in a private property `value`.

### Methods:

* `getValue()` — returns current value
* `padEnd(str)` — adds string to the end
* `padStart(str)` — adds string to the beginning
* `padBoth(str)` — adds string to both sides

### Example:

```js
const builder = new StringBuilder(".");
console.log(builder.getValue()); // "."
builder.padStart("^");
console.log(builder.getValue()); // "^."
builder.padEnd("^");
console.log(builder.getValue()); // "^.^"
builder.padBoth("=");
console.log(builder.getValue()); // "=^.^="
```

### Mentor checklist:

* Class `StringBuilder` is declared
* `value` is a private property
* `getValue()` returns current value
* `padStart`, `padEnd`, `padBoth` modify private value
* Object has no public `value` property
* All string operations work correctly


