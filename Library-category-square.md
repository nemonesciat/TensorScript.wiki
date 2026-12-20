# category.square · Commuting square

B F − F A

## Assumptions

F is a morphism of endomorphism pairs precisely when this difference vanishes. Try changing one row of F.

## Definition

The following expansion uses V and, where needed, W as space names. Choose the corresponding declarations in your program.

```text
def square(A : V -> V, B : W -> W, F : V -> W) : V -> W
  left = compose(B,F)
  right = compose(F,A)
  return sub(left,right)
end
```

## Runnable example

```text
space V = 2
space W = 3
import category.square(V,W)
A : V -> V = matrix(0,1,1,0)
B : W -> W = matrix(0,1,0,1,0,0,0,0,1)
F : V -> W = matrix(1,0,0,1,1,1)
defect = square(A,B,F)
zero : V -> W = matrix(0,0,0,0,0,0)
assert defect = zero
```

## Computed result

Top-level values in row-major order

```text
A = [0, 1, 1, 0]
B = [0, 1, 0, 1, 0, 0, 0, 0, 1]
F = [1, 0, 0, 1, 1, 1]
defect = [0, 0, 0, 0, 0, 0]
zero = [0, 0, 0, 0, 0, 0]
```

One example check passed. This evaluates the displayed inputs only.

[Library index](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Offline definition](https://github.com/nemonesciat/TensorScript/blob/main/src/language/domains.ts) · [Import rules](https://github.com/nemonesciat/TensorScript/wiki/Definitions#import)

---

[Home](https://github.com/nemonesciat/TensorScript/wiki/Home) · [Language index](https://github.com/nemonesciat/TensorScript/wiki/Index) · [Imports](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Examples](https://github.com/nemonesciat/TensorScript/wiki/Examples) · [CLI](https://github.com/nemonesciat/TensorScript/wiki/Commands)

TensorScript 0.24.0-dev.0 · [Maintain this reference](https://github.com/nemonesciat/TensorScript/blob/main/CONTRIBUTING.md)
