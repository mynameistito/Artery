# Service result ownership with a local string slice

Blood 0.0.22 at `0d07ddcf89721ce27cff19f8a346029fc0f28937` rejected the following example on Windows 11 x86-64 and Ubuntu x86-64 under WSL2. Put `Package { name: "rpcprobe" }` in `package.blood` and the following code in `mini.blood` in a separate directory.

```blood
namespace rpcprobe

pub service Backend {
    fn call(op: str) -> str from {} fails { Invalid }
}

@derive(Copy)
pub struct Invalid {}

pub fn dispatch(name: str) -> str needs { Backend } fails { Invalid } {
    let local = name.clone()
    if local.len() < 3 { fail Invalid {} }
    Backend.call(local[3..local.len()])?
}
```

`blood check` exits 1 with `view_escapes` at the return expression on line 13. The diagnostic suggests declaring `from {}` on the operation, which the example already declares. We have reproduced this limitation in the checker. We have not established which underlying compiler pass causes it.

Replace the final expression with the following two lines. `blood check` then succeeds on both systems.

```blood
    let op = local[3..local.len()].clone()
    Backend.call(op)?
```

[The RPC dispatcher](../../packages/admin/rpc.blood) copies the method suffix this way. Recheck the example when changing compiler versions.
