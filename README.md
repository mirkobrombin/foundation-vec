# vec

Containers for Foundation programs that reach their values by position or by name, for one thread
at a time.

- `Vec<T>` holds values of any type in order. `Push` and `Pop` work at the end, `Insert` and
  `Remove` anywhere, `Put` and `Swap` exchange values in place. `Sort` keeps the order of equal
  values. Growing never moves a value.
- `Words` holds `u64` numbers in one block of memory, for tables and buffers. `At` and `Set` panic
  past the end, as an array index does. `Floats` is the same for `f64` numbers.
- `Rows` holds rows of numbers with the same width, for what changes all the time, such as the links of a tree.
- `Map<V>` finds values by a text and keeps the order in which the keys were first set.
- `Text` is a text that grows at its end. `Add` does not copy what is there, and `Take` returns it.

A value is read where it lies: `Visit` and `Each` show it to a function, `Edit` lets one change it,
and `At` returns a copy made by the function it is given.

`Map` hashes its keys with a secret of its own, so nobody can choose keys that make it slow.

## Use

```
dependency vec ^0.1.3 registry foundation
```

```foundation
import vec

fn count(words [String]) vec.Map<usize> {
    var seen = vec.NewMap<usize>()
    for word in words {
        const known = seen.Edit(word, fn(&times usize) void {
            times += 1
        })
        if !known {
            discard seen.Set(word + "", 1)
        }
    }
    seen
}
```

## License

MIT OR Apache-2.0.
