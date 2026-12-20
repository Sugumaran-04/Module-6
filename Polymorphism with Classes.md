# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
class Beans:
    def get_type(self):
        return "Vegetable"
    def get_color(self):
        return "Green"
class Mango:
    def get_type(self):
        return "Fruit"
    def get_color(self):
        return "Yellow"
def describe(item):
    print("Name  :", item.__class__.__name__)
    print("Type  :", item.get_type())
    print("Color :", item.get_color())
    print()
if __name__ == "__main__":
    beans = Beans()
    mango = Mango()
    describe(beans)
    describe(mango)
## Output
<img width="490" height="538" alt="image" src="https://github.com/user-attachments/assets/646e4883-ee43-4752-aba2-1ac6f110fb83" />

## Result
The result ws sucessfully executed
