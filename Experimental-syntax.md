_Warning: the syntax on this page is all experimental_

***

# Basics

Assignment:
```
x = 1
```

Methods:
```
plus /= x y =/
  x y +
```

Lambdas:
```
doubled = [1 2 3] arr [n =/ n 2 *] map
```

Point-free (tacit):
```
plus-one /= 1 +
```

Comments:
```
-- Helpful comment
```

# Objects

Definition (same scope rules as assignment):
```
vec2 /= x y =/ obj:
  x = x
  y = y
```

Property setters and modifiers:
```
a = 1 3 vec2
b = 8 a.set-x
c = [2 +] a.modify-x
```

Referencing properties directly:
```
vec2 /= x y =/ obj:
  x = x
  y = y
  magnitude /=
    x x * y y * + sqrt
  magnitude2 /=
    [x y] arr [z =/ z z *] map sum
```


Referencing properties through `self` keyword:
```
vec2 /= x y =/ obj:
  x = x
  y = y
  magnitude /= self =/
    self.x self.x * self.y self.y * + sqrt
  scale /= k self =/
    self.x = k self.x *
    self.y = k self.y *
    self
```

Method overloads:
```
vec2 /= x y =/ obj:
  x = x
  y = y
  add /= other =/
    x other +  y other +  vec2
  add /= other =/
    x other.x +  y other.y +  vec2
```

## Automatic properties and methods

Automatic properties:
```
vec2 /= x y =/ obj:
  = x
  = y
```

Automatic properties through other objects:
```
vec2 /= vec2 z =/ obj:
  = vec2
  = vec2.x
  = vec2.y
```

Automatic methods:
```
my-math = obj:
  /= math.sin
  /= math.+
```

## Inheritance

_Not supported (use automatic properties and methods instead)_

## Modification syntax

Nothing beyond property assignment (wouldn't add much):

```
translated = points
  map: point =/
    point.x &= 2 +
    point.y &= 3 +
    point
```

## Property namespaces

_One global namespace, so be specific when overloading core methods_

***

# Keyboard symbols (for non-US keyboards)

Tier 1 (friendly):
```
-=;,.!%*()"_+:?
```

Tier 2 (okay):
```
'/@#$&
```

Tier 3 (unfriendly):
```
<>^`[]\~{}|
```