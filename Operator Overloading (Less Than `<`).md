# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
class Box:
    def __init__(self, length, width):
        self.length = length
        self.width = width
    def area(self):
        return self.length * self.width
    def __lt__(self, other):
        return self.area() < other.area()
if __name__ == "__main__":
    l1 = float(input("Box 1 length: "))
    w1 = float(input("Box 1 width: "))
    l2 = float(input("Box 2 length: "))
    w2 = float(input("Box 2 width: "))
    b1 = Box(l1, w1)
    b2 = Box(l2, w2)
    print("Area of Box 1:", b1.area())
    print("Area of Box 2:", b2.area())
    if b1 < b2:
        print("Box 1 is smaller than Box 2")
    else:
        print("Box 1 is not smaller than Box 2")
## Output
<img width="446" height="470" alt="image" src="https://github.com/user-attachments/assets/20c018ff-89ee-4755-b12e-882e73b0d481" />

## Result
The result was sucessfully executed
