# Loom Ecosystem Libraries & Toolchains

Central repository for official Loom runtime libraries, board support packages (BSPs), and native toolchains.

---

## Toolchains

| Toolchain | Target | Description |
| :--- | :--- | :--- |
| **`native`** | `arm64-apple-darwin` / `x86_64-linux` | Host desktop operating system development toolchain. |
| **`rp2040`** | `thumbv6m-none-eabi` | Bare-metal firmware development for Raspberry Pi Pico & RP2040 microcontrollers. |
| **`loom-lasm`** | `arm64-apple-darwin` (Mach-O / ELF) | **Low-Level Assembly Replacement Toolchain (`*.lasm`)**. Supports physical register aliasing, Volatile MMIO, and direct LLVM `-O3` machine code generation. |

---

## Installing & Activating `loom-lasm`

To activate `loom-lasm` globally:
```bash
loom use loom-lasm
```

To compile a project containing `*.lasm` files:
```bash
loom build
loom run
```
