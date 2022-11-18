```py

class Mixin:
    def method(self):
        context = super().method()
        print("hello from mixin")
        context["mixin"] = 1
        return context

class Base:
    def method(self):
        context = {}
        print("hello from Base")
        context["base"] = 1
        return context

class Main(Mixin, Base):
    def method(self):
        context = super().method()
        print("hello from Main")
        context["main"] = 1
        return context


a = Main()
a.method()

```

```
>>> a = Main()
>>> a.method()
hello from Base
hello from mixin
hello from Main
{'base': 1, 'mixin': 1, 'main': 1}
>>> 
```