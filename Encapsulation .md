# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth
    def get_length(self):
        return self.__length
    def get_breadth(self):
        return self.__breadth
    def set_length(self, length):
        if length > 0:
            self.__length = length
        else:
            print("Length must be positive")
    def set_breadth(self, breadth):
        if breadth > 0:
            self.__breadth = breadth
        else:
            print("Breadth must be positive")
    def area(self):
        return self.__length * self.__breadth
    def perimeter(self):
        return 2 * (self.__length + self.__breadth)
    def display(self):
        print("Length    :", self.__length)
        print("Breadth   :", self.__breadth)
        print("Area      :", self.area())
        print("Perimeter :", self.perimeter())
if __name__ == "__main__":
    l = float(input("Length: "))
    b = float(input("Breadth: "))
    rect = Rectangle(l, b)
    print("\n--- Rectangle Details ---")
    rect.display()
    print("\nUpdating values...")
    rect.set_length(20)
    rect.set_breadth(8)
    rect.display()
    try:
        print(rect.__length)
    except AttributeError:
        print("\nCannot access __length directly")
## Output
<img width="496" height="600" alt="image" src="https://github.com/user-attachments/assets/6d1dce7d-c475-4721-af9a-c5519c5f88b6" />

## Result
The result was sucessfully executed
