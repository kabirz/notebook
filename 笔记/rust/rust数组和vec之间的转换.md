---
title: Rust数组和Vec之间的转换
aliases: [rust数组vec转换, array-vec转换]
tags: [rust, 学习笔记]
created: 2026-03-19
---

# Rust 数组和 Vec 之间的转换

如 code:

```rust
fn main() {
    let mut vec_16 = vec![0_u16; 10];
    let arr = vec_16.as_mut_slice();
    for i in 0..arr.len() {
        arr[i] = i as u16;
    }

    println!("{:?}\n{:?}", arr, arr.to_vec());
}
```

output:

```text
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```
