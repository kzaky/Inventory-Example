# Inventory

![language: Java](https://img.shields.io/badge/language-Java-b07219) ![year: 2013](https://img.shields.io/badge/year-2013-0284c7) ![type: coursework](https://img.shields.io/badge/type-coursework-4b5563) ![status: archived](https://img.shields.io/badge/status-archived-9ca3af)

> This repository is archived. It is kept as a record of older work and is not maintained.

A small inventory module in Java, written as university coursework in 2013. Each item has a unique code, a description, a cost and a quantity. The inventory keeps its items in an `ArrayList`, so items can be added and removed freely.

## What it does

```mermaid
classDiagram
    class Item {
        code
        description
        cost
        quantity
    }
    class Inventory {
        setItemData()
        setRemoveItem()
        setAddQuantity()
        setDeleteQuantity()
        getItemCode()
        getItemDescription()
        getAllItemsSorted()
        getAllItemsInCostRange()
        readInventory()
        writeInventory()
    }
    class InventoryTest {
        ten test methods
    }
    Inventory "1" o-- "many" Item
    InventoryTest ..> Inventory
```

- Add an item, remove it, and raise or lower its quantity.
- Look an item up by code or by description.
- List every item in sorted order (insertion sort), or only those in a cost range.
- Read the inventory from a file and write it back.
- Input is checked: a code must be under 8 characters and a description under 25.

## Where the lines are

474 lines of Java. Almost half is test code.

```mermaid
pie showData title Lines of Java by file
    "Inventory.java" : 212
    "InventoryTest.java" : 138
    "InventoryTestMain.java" : 86
    "Item.java" : 38
```

## Run it

```bash
cd Inventory/src
javac *.java
java InventoryTestMain     # runs the ten tests and prints the inventory
```

It was written in Eclipse in 2013. I have not rebuilt it on a current Java release.
