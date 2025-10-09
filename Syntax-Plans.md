u8, u16, u32, u64
i8, i16, i32, i64
f32, f64, bool, nil

### Comments
```
# comment
#* multiline
comment *#
```

### Variables
```
dec x: u8 = 32
dec x = 32 # implicit typing
```

### Type Qualifiers
```
x: const u8 = 32

(pre) @ = pointer to
(pos) & = lvalue ref
(pos) && = rvalue ref
(pre) const
```

### Functions
```
dec print(x: string): void {
    io..write(x)
}

dec print(x: string) {
    io..write(x)
}
```

### While
```
while x > 3 {
    break
    continue
}
else {
    io..write("The while condition failed on its first attempt, so this block is running.")
}
```

### For
#### Stop being lazy. Just do this.
```
dec i = 0
while i < 3 {
    i++
}
```

### If
```
if x < 6 {

}
```

### Ternary Expressions
```
dec category = age < 18 ? "minor" : "adult"
```