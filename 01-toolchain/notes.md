# Assignment Notes: Shared Libraries & Cross-Compilation (`hello-shared`)

## 1. Position-Independent Code (`-fPIC`)
**Question:** *Which compiler option produces position-independent code, and why is it used for shared-library objects?*

* **Compiler Option:** `-fPIC` (Position-Independent Code)
* **Why it is used:** Shared libraries are loaded into virtual memory at unpredictable addresses that vary from process to process. `-fPIC` instructs the compiler to generate machine code using relative addressing (via the Global Offset Table / GOT and Procedure Linkage Table / PLT) rather than hardcoded absolute memory addresses. This allows the operating system to map a single physical copy of the library's code pages into multiple processes simultaneously without having to rewrite addresses at load time.

---

## 2. Cross-Compilation & Architecture Verification
**Question:** *Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?*

* **Answer:** Compilation only translates C source code into machine instructions and ELF headers targeted for the destination architecture (`AArch64` / ARM64) using the cross-toolchain's headers and libraries. Because the build host runs on an `x86_64` CPU, its hardware cannot natively decode or execute `AArch64` instructions (unless run through an emulator such as QEMU).

### `file` Verification Output
```text
\$ file hello libmessage.so
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, ...
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, ...
```
*(Replace the output above with the exact output from your terminal.)*

---

## 3. Dynamic Linkage Inspection (`readelf`)

### Questions & Answers
1. **Which `NEEDED` entry in `hello` records its dependency on your library?**
   * `Shared library: [libmessage.so]` (found in the `.dynamic` section via `${CROSS_COMPILE}readelf -d hello`).

2. **Where is `print_message` undefined, and where is it defined?**
   * **Undefined (`UND`):** In `hello`, because the executable references `print_message` externally and relies on the runtime dynamic linker to resolve its address.
   * **Defined (`.text` section):** In `libmessage.so`, which contains the compiled machine code for `print_message`.

3. **Which library supplies the C output routine used by `message.c`?**
   * **`libc.so.6`** (the GNU C Library). In `libmessage.so`, the C output routine (`puts` / `printf`) appears as an undefined symbol (`UND`) and `libc.so.6` is listed as a `NEEDED` shared library.

4. **How will the runtime dynamic loader find `libmessage.so` after the two files are copied to another machine?**
   * **Choice:** Embedded `$ORIGIN`-based runtime search path (`-Wl,-rpath,'$ORIGIN'`).
   * **Explanation:** Linking with `-lmessage` only tells the static linker to validate symbols and record `libmessage.so` as a `NEEDED` dependency at build time; at runtime, the dynamic loader (`ld-linux-aarch64.so.1`) only searches standard system directories (`/lib`, `/usr/lib`) by default. By embedding `$ORIGIN` in the executable's `RUNPATH` (or `RPATH`), the dynamic loader automatically expands `$ORIGIN` at runtime to the directory containing the `hello` binary. This allows `hello` and `libmessage.so` to be copied together into any directory on the target machine and run directly without hardcoding host paths or requiring the user to set `LD_LIBRARY_PATH`.

---

## 4. Reproducible Build & Verification Commands

### Host-Side Build & Inspection
```bash
export CROSS_COMPILE=aarch64-linux-gnu-
# Uncomment and adjust if your cross-toolchain is not already in PATH:
# export PATH=/path/to/toolchain/bin:\$PATH

make clean
make
file hello libmessage.so
\({CROSS_COMPILE}readelf -d hello\){CROSS_COMPILE}readelf -d libmessage.so
\({CROSS_COMPILE}readelf -sW hello \vert{} grep print_message\){CROSS_COMPILE}readelf -sW libmessage.so | grep print_message
```

### Optional: ARM64 Target Execution
```bash
# Run on the ARM64 target inside the directory containing both hello and libmessage.so
./hello
```
