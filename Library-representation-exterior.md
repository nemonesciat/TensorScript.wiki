# representation.exterior · Exterior square generator

x ⊗ y − y ⊗ x

## Assumptions

An alternating two-vector in tensor coordinates. The example checks the action of a shear on both slots.

## Definition

The following expansion uses V and, where needed, W as space names. Choose the corresponding declarations in your program.

```text
def exterior(x : V, y : V) : [V V]
  xy = x[^i] y[^j] -> ^i,^j
  yx = xy[^i,^j] -> ^j,^i
  return sub(xy,yx)
end
```

## Runnable example

```text
space V = 2
import representation.exterior(V)
x : V = vector(1,2)
y : V = vector(3,4)
B = exterior(x,y)
A : V -> V = matrix(1,2,0,1)
u = apply(A,x)
v = apply(A,y)
left = exterior(u,v)
right = A[^i,_k] A[^j,_l] B[^k,^l] -> ^i,^j
assert left = right
```

## Computed result

Top-level values in row-major order

```text
x = [1, 2]
y = [3, 4]
B = [0, -2, 2, 0]
A = [1, 2, 0, 1]
u = [5, 2]
v = [11, 4]
left = [0, -2, 2, 0]
right = [0, -2, 2, 0]
```

One example check passed. This evaluates the displayed inputs only.

[Library index](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Offline definition](https://github.com/nemonesciat/TensorScript/blob/main/src/language/domains.ts) · [Import rules](https://github.com/nemonesciat/TensorScript/wiki/Definitions#import)

---

[Home](https://github.com/nemonesciat/TensorScript/wiki/Home) · [Language index](https://github.com/nemonesciat/TensorScript/wiki/Index) · [Imports](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Examples](https://github.com/nemonesciat/TensorScript/wiki/Examples) · [CLI](https://github.com/nemonesciat/TensorScript/wiki/Commands)

TensorScript 0.21.0-dev.0 · [Maintain this reference](https://github.com/nemonesciat/TensorScript/blob/main/CONTRIBUTING.md)
