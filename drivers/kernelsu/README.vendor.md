# KernelSU source provenance

This directory vendors the `kernel/` subtree and the six top-level `uapi/` headers from `pershoot/KernelSU-Next` at commit `031972cd19a9f4a14ae47a51d5a9b1597ebb4d4a`, from the `dev-susfs` source line. The recorded upstream tag is `v3.4.2`.

The source origin is recorded below.

```text
https://github.com/pershoot/KernelSU-Next.git
```

## Local changes

- Kbuild pins the reported version to `33768` and tag to `v3.4.2`. The recorded upstream version formula gives 30000 plus the merge-base count of 3768. This avoids deriving the value from the enclosing common-kernel repository.
- The module blacklist comment uses `example_guard` as its example.
- The SELinux rules and xperm helpers include the supplied nlmsg operation patch in `selinux/rules.c`, `selinux/sepolicy.c`, and `selinux/sepolicy.h`.
- The upstream top-level UAPI headers are copied into `uapi/`. The `include/uapi` symlink points to `../uapi` to preserve header resolution after relocation.

The supplied nlmsg patch SHA-256 is `eb5a0ea93b3889b2988ce595b242c1c79c1a23643124fe995ab9c5b7795cf120`.

The source comparison on December 30, 2026 found the manager APK authentication code, manager identity checks, permission gates, existing KernelSU hook files, and all six copied UAPI headers byte-identical to the pin. The five modified regular files matched the documented transformations exactly. This statement describes the source audit and carries no claim about build success, device boot, runtime policy behavior, or an installed manager APK.

## License

The upstream `LICENSE` file is retained unchanged and contains GNU General Public License version 2. Existing license files and source notices within the vendored tree are retained. The top-level license SHA-256 is `8177f97513213526df2cf6184d8ff986c675afb514d4e68a404010521b880643`.
