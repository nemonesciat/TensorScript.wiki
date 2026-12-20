# algebra.commutator · Commutator

[A,B] = AB − BA

## Assumptions

Endomorphisms of one space. The example checks the trace of the bracket.

## Definition

The following expansion uses V and, where needed, W as space names. Choose the corresponding declarations in your program.

```text
def commutator(A : V -> V, B : V -> V) : V -> V
  forward = compose(A,B)
  reverse = compose(B,A)
  return sub(forward,reverse)
end
```

## Runnable example

```text
space V = 2
import algebra.commutator(V)
A : V -> V = matrix(0,1,0,0)
B : V -> V = matrix(0,0,1,0)
C = commutator(A,B)
t = trace(C)
zero = scalar(0)
assert t = zero
```

## Computed result

Top-level values in row-major order

```text
A = [0, 1, 0, 0]
B = [0, 0, 1, 0]
C = [1, 0, 0, -1]
t = [0]
zero = [0]
```

One example check passed. This evaluates the displayed inputs only.

[Library index](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Offline definition](https://github.com/nemonesciat/TensorScript/blob/main/src/language/catalog.ts) · [Import rules](https://github.com/nemonesciat/TensorScript/wiki/Definitions#import)

---

[Home](https://github.com/nemonesciat/TensorScript/wiki/Home) · [Language index](https://github.com/nemonesciat/TensorScript/wiki/Index) · [Imports](https://github.com/nemonesciat/TensorScript/wiki/Library) · [Examples](https://github.com/nemonesciat/TensorScript/wiki/Examples) · [CLI](https://github.com/nemonesciat/TensorScript/wiki/Commands)

TensorScript 0.26.0-dev.0 · [Maintain this reference](https://github.com/nemonesciat/TensorScript/blob/main/CONTRIBUTING.md)
