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
```

class Rectangle:

    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

# Create an object
r = Rectangle(10, 5)

# Display values
r.display()

```
## Output
<img width="1100" height="420" alt="image" src="https://github.com/user-attachments/assets/0aa5611d-52a5-43de-b3fe-d691350b878b" />

## Result
Thus, Encapsulation in Python was implemented successfully using private member variables __length and __breadth in the Rectangle class.
