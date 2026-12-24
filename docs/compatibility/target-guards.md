# Windows imports in a Blood service layer

Blood 0.0.22 (Linux x86-64 compiler `#22a8a91f`, store `#97d9c993`) refused five completion tests on Ubuntu under WSL2. Reducing the failure to a service containing one Windows-only call reproduced it. The [pinned OS helpers](https://github.com/anomalyco/blood/blob/0d07ddcf89721ce27cff19f8a346029fc0f28937/std/os.blood) implement `std.os.windows()` using the target enum.

In a fresh directory, use this `package.blood`.

```blood
Package {
    name: "guard"
    ffi: Ffi { symbols: ["GetDriveTypeW"] }
}
```

Use this `main.blood` and run `blood build guard.main --dev -o probe`.

```blood
namespace guard

priv extern service Native {
    @target(os = "windows") fn drive(@ptr path: [u16]) -> u32 = "GetDriveTypeW";
}

priv service Probe { fn fixed(path: str) -> bool }

priv layer Probe.Local: Probe needs { Native } {
    fn fixed(path: str) -> bool {
        if !std.os.windows() { return false }
        let name = std.sys.utf8_to_utf16_nul(path)
        Native.drive(name.view_of()) == 3
    }
}

pub fn main() -> u8 {
    provide { Native, Probe.Local } {
        if Probe.fixed("C:\\") { 1 } else { 0 }
    }
}
```

The compiler refused to lower `GetDriveTypeW` because a Windows symbol was reachable on Linux. In a separate copy, replace `if !std.os.windows()` with `if !(std.os.target() is .Windows)`. The build and `./probe` then succeeded with exit code 0. A positive branch around the native code also built and ran. Artery uses the target enum directly where the service layer chooses Windows system calls. After this change, the Linux completion tests, independent export recovery and private queue checks passed. Windows 11 x64 also passed the focused completion and storage tests.
