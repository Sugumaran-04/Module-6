# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
class Fish:
    def type(self):
        print("This is a Fish")
class Shark(Fish):
    def type(self):
        print("This is a Shark, a type of Fish")
if __name__ == "__main__":
    fish = Fish()
    shark = Shark()
    fish.type()
    shark.type()
## OUTPUT
<img width="420" height="307" alt="image" src="https://github.com/user-attachments/assets/6e9fa600-2ec1-4c9b-a962-52d60068b8e0" />


## RESULT
The result was sucessfully executed
