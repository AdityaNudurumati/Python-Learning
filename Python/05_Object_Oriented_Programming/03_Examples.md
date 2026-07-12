# Examples — Object-Oriented Programming

Type each; predict output first. Outputs as comments.

---

## 1. Class basics, instance vs class attributes

```python
class Dog:
    species = "Canis familiaris"       # class attribute (shared)
    def __init__(self, name, age):
        self.name = name               # instance attribute
        self.age = age
    def describe(self):
        return f"{self.name}, {self.age}, {self.species}"

rex = Dog("Rex", 3)
buddy = Dog("Buddy", 5)
print(rex.describe())                  # Rex, 3, Canis familiaris
Dog.species = "Dog"                    # change class attr → affects all
print(buddy.species)                   # Dog
rex.species = "Wolf"                   # creates an INSTANCE attr, shadows class
print(rex.species, buddy.species)      # Wolf Dog
```

## 2. The mutable class attribute trap

```python
class Basket:
    items = []                         # ❌ shared across ALL instances!
    def add(self, x): self.items.append(x)

a, b = Basket(), Basket()
a.add("apple")
print(b.items)                         # ['apple'] — leaked into b!

class BasketFixed:
    def __init__(self):
        self.items = []                # ✅ per-instance
    def add(self, x): self.items.append(x)
a, b = BasketFixed(), BasketFixed()
a.add("apple")
print(b.items)                         # []
```

## 3. Instance / class / static methods

```python
class Circle:
    pi = 3.14159
    def __init__(self, r): self.r = r
    def area(self): return Circle.pi * self.r ** 2       # instance
    @classmethod
    def from_diameter(cls, d): return cls(d / 2)         # alt constructor
    @staticmethod
    def valid(r): return r > 0                           # utility

c = Circle.from_diameter(10)
print(c.r, round(c.area(), 2))         # 5.0 78.54
print(Circle.valid(-1))                # False
```

## 4. Inheritance and super()

```python
class Animal:
    def __init__(self, name): self.name = name
    def speak(self): return "..."
    def __repr__(self): return f"{type(self).__name__}({self.name!r})"

class Cat(Animal):
    def speak(self): return "meow"

class Kitten(Cat):
    def __init__(self, name, weeks):
        super().__init__(name)         # call parent __init__
        self.weeks = weeks
    def speak(self):
        return super().speak() + " (tiny)"   # extend parent

k = Kitten("Milo", 3)
print(k, k.speak())                    # Kitten('Milo') meow (tiny)
print(isinstance(k, Animal))           # True
print(issubclass(Kitten, Animal))      # True
```

## 5. Polymorphism / duck typing

```python
class Duck:  
    def sound(self): return "quack"
class Person:
    def sound(self): return "hello"

def announce(x):
    print(x.sound())                   # works for anything with .sound()

for obj in (Duck(), Person()):
    announce(obj)                      # quack / hello  (no shared base needed)
```

## 6. Abstract base classes

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...
    def describe(self):                # concrete method allowed
        return f"{type(self).__name__} area={self.area():.2f}"

class Rect(Shape):
    def __init__(self, w, h): self.w, self.h = w, h
    def area(self): return self.w * self.h

print(Rect(3, 4).describe())           # Rect area=12.00
# Shape()                              # TypeError: can't instantiate abstract class
```

## 7. Encapsulation & name mangling

```python
class Account:
    def __init__(self, balance):
        self._balance = balance        # protected (convention)
        self.__pin = "1234"            # private → mangled

a = Account(100)
print(a._balance)                      # 100 (accessible, but "don't")
# print(a.__pin)                       # AttributeError
print(a._Account__pin)                 # 1234 (mangled name)
print(a.__dict__)                      # {'_balance': 100, '_Account__pin': '1234'}
```

## 8. Magic methods — a full Vector

```python
class Vector:
    def __init__(self, x, y): self.x, self.y = x, y
    def __repr__(self): return f"Vector({self.x}, {self.y})"
    def __eq__(self, o): return (self.x, self.y) == (o.x, o.y)
    def __hash__(self): return hash((self.x, self.y))
    def __add__(self, o): return Vector(self.x + o.x, self.y + o.y)
    def __mul__(self, k): return Vector(self.x * k, self.y * k)
    def __abs__(self): return (self.x**2 + self.y**2) ** 0.5
    def __bool__(self): return bool(self.x or self.y)

v = Vector(1, 2) + Vector(3, 4)
print(v)                               # Vector(4, 6)
print(v * 2)                           # Vector(8, 12)
print(abs(Vector(3, 4)))               # 5.0
print(Vector(1, 2) == Vector(1, 2))    # True
print({Vector(1, 2), Vector(1, 2)})    # {Vector(1, 2)} — hashable, deduped
print(bool(Vector(0, 0)))              # False
```

## 9. Container protocol

```python
class Deck:
    def __init__(self): self.cards = list(range(1, 6))
    def __len__(self): return len(self.cards)
    def __getitem__(self, i): return self.cards[i]     # enables index, slice, iter, in
    def __contains__(self, x): return x in self.cards

d = Deck()
print(len(d), d[0], d[-1])             # 5 1 5
print(list(d))                         # [1,2,3,4,5] — iterable via __getitem__
print(3 in d)                          # True
```

## 10. __call__ (callable instances)

```python
class Multiplier:
    def __init__(self, factor): self.factor = factor
    def __call__(self, x): return x * self.factor       # instance acts like a function

double = Multiplier(2)
print(double(10))                      # 20
print(callable(double))                # True
```

## 11. @property with validation

```python
class Temperature:
    def __init__(self, c=0): self.celsius = c   # goes through the setter
    @property
    def celsius(self): return self._celsius
    @celsius.setter
    def celsius(self, v):
        if v < -273.15: raise ValueError("below absolute zero")
        self._celsius = v
    @property
    def fahrenheit(self): return self._celsius * 9/5 + 32

t = Temperature(25)
print(t.fahrenheit)                    # 77.0
t.celsius = 100; print(t.fahrenheit)   # 212.0
# t.celsius = -300                     # ValueError
```

## 12. MRO and cooperative super()

```python
class A:
    def __init__(self): print("A"); 
class B(A):
    def __init__(self): print("B"); super().__init__()
class C(A):
    def __init__(self): print("C"); super().__init__()
class D(B, C):
    def __init__(self): print("D"); super().__init__()

print([c.__name__ for c in D.__mro__])  # ['D', 'B', 'C', 'A', 'object']
D()                                     # prints D, B, C, A  (each once, via MRO)
```

## 13. A descriptor

```python
class Positive:
    def __set_name__(self, owner, name): self.name = f"_{name}"
    def __get__(self, obj, t=None):
        return self if obj is None else getattr(obj, self.name)
    def __set__(self, obj, value):
        if value <= 0: raise ValueError("must be positive")
        setattr(obj, self.name, value)

class Product:
    price = Positive()
    qty = Positive()
    def __init__(self, price, qty):
        self.price, self.qty = price, qty

p = Product(9.99, 3)
print(p.price, p.qty)                  # 9.99 3
# Product(-1, 5)                       # ValueError: must be positive
```

## 14. __new__ singleton and classmethod factory

```python
class Config:
    _instance = None
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

print(Config() is Config())            # True — one instance

class User:
    def __init__(self, name): self.name = name
    @classmethod
    def from_dict(cls, d): return cls(d["name"])    # factory
u = User.from_dict({"name": "Ada"})
print(u.name)                          # Ada
```

## 15. Design pattern — Strategy (functions as strategies)

```python
def by_price(item): return item["price"]
def by_name(item): return item["name"]

items = [{"name": "b", "price": 2}, {"name": "a", "price": 1}]
def show(items, strategy):             # Strategy = pass the algorithm in
    return sorted(items, key=strategy)

print(show(items, by_price))           # sorted by price
print(show(items, by_name))            # sorted by name
# In Python, "Strategy pattern" is often just a function argument.
```

---

## Predict-then-run challenge

```python
class A:
    x = 1
class B(A):
    pass
b = B()
print(b.x)             # 1 (found on A via MRO)
B.x = 2
print(b.x, A.x)        # 2 1 (B.x shadows A.x)

class P:
    def __init__(self): self.data = []
p1, p2 = P(), P()
p1.data.append(1)
print(p2.data)         # []  (instance attr — not shared)

class Q:
    def __eq__(self, o): return True
q = Q()
# print({q})           # TypeError: unhashable — defining __eq__ removed __hash__!

print(type(type))      # <class 'type'>  (type is its own metaclass)
```
The `Q` case is a top interview trap: **defining `__eq__` without `__hash__` makes instances unhashable.**
