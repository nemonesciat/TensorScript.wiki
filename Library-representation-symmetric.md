# representation.symmetric · Symmetric square generator

x ⊗ y + y ⊗ x

## Assumptions

An invariant under swapping slots. Over the integers the diagonal doubles. This is the unnormalized symmetrizer.

## Definition

The following expansion uses V and, where needed, W as space names. Choose the corresponding declarations in your program.

```text
def symmetric(x : V, y : V) : [V V]
  xy = x[^i] y[^j] -> ^i,^j
  yx = xy[^i,^j] -> ^j,^i
  return add(xy,yx)
end
```

## Runnable example

```text
space V = 2
import representation.symmetric(V)
x : V = vector(1,2)
y : V = vector(3,4)
S = symmetric(x,y)
assert forall ^i,^j : S[^i,^j] = S[^j,^i]
```

## Computed result

Top-level values in row-major order

```text
x = [1, 2]
y = [3, 4]
S = [6, 10, 10, 16]
```

One example check passed. This evaluates the displayed inputs only.

[Library index](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Offline definition](https://github.com/nemonesciat/TensorScript/blob/main/src/language/domains.ts) · [Import rules](https://github.com/nemonesciat/TensorScript/wiki/Definitions#import)

---

[Home](https://github.com/nemonesciat/TensorScript/wiki/Home) · [Language index](https://github.com/nemonesciat/TensorScript/wiki/Index) · [Imports](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Examples](https://github.com/nemonesciat/TensorScript/wiki/Examples) · [CLI](https://github.com/nemonesciat/TensorScript/wiki/Commands)

TensorScript 0.19.0-dev.0 · [Maintain this reference](https://github.com/nemonesciat/TensorScript/blob/main/CONTRIBUTING.md)
