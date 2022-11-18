```py
class Mixin:
    def method(self):
        print("mixin begin")
        context = super().method()
        print("hello from Mixin")
        context["mixin"] = 1
        return context

class Base:
    def method(self):
        print("base begin")
        context = {}
        print("hello from Base")
        context["base"] = 1
        return context

class Main(Mixin, Base):
    def method(self):
        print("main begin")
        context = super().method()
        print("hello from Main")
        context["main"] = 1
        return context


a = Main()
a.method()
```

```
>>> 
>>> a = Main()
>>> a.method()
main begin
mixin begin
base begin
hello from Base
hello from Mixin
hello from Main
{'base': 1, 'mixin': 1, 'main': 1}
>>> 
```