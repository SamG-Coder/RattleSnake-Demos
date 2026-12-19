# RattleSnake demos

Two playable games and a programmable shader example for
[RattleSnake](https://github.com/SamG-Coder/RattleSnake). All three use
the same graphics interface. The screenshots below came from Vulkan
on an NVIDIA GeForce RTX 5080.

[Run on Windows](#run-on-windows) · [Run on Linux](#run-on-linux) · [Edit a shader](#edit-a-shader) · [Run the tests](#run-the-tests)

![Aurora with a curtain of light above a mountain lake](screenshots/aurora.png)

**[Aurora](Aurora.rt)** loads a [compute kernel](shaders/phase.rt),
[vertex shader](shaders/position.rt) and [fragment shader](shaders/aurora.rt)
from editable Rattle source files. The kernel generates 1,024 phases for
the moving curtain of light. The fragment shader draws the entire scene.

| [Prism](Prism.rt) | [Spire](Spire.rt) |
| --- | --- |
| ![Prism with the ball hitting a block](screenshots/prism.png) | ![Spire at level 12](screenshots/spire.png) |
| **Space** launches the ball. **A/D** or the arrows move the paddle. | **Space** drops each moving slab. Align 24 levels to finish. |
| Swept collision, bounce, lighting, particles and UI | Scene hierarchy, camera tracking, overlap and transform composition |

**R** restarts either game. **Escape** closes any demo.

## Run on Windows

Install Git, Windows LLVM-MinGW with clang.exe on PATH, the Vulkan SDK
with VULKAN_SDK set, and WSL with Ubuntu-24.04. The WSL distribution
needs Git, Bash, Python 3, Cargo, Rust and a working native build toolchain.
Start in an empty parent directory in PowerShell. Use plain clones on
Windows because the full compiler tree contains reserved filenames.

```powershell
git clone https://github.com/SamG-Coder/RattleSnake.git RattleSnake-Engine
git clone https://github.com/SamG-Coder/RattleSnake-Demos.git
Set-Location RattleSnake-Engine
./setup.ps1
./verify.ps1
$modules = @(Get-Content engine/sources.txt)
foreach ($name in @('Aurora','Prism','Spire')) {
    ./build.ps1 -Source ($modules + "../RattleSnake-Demos/$name.rt") -Name $name
}
Set-Location ../RattleSnake-Demos
../RattleSnake-Engine/out/Aurora.exe
```

Keep the demo root as the working directory so Aurora can find shaders.
Launch the other games individually.

```powershell
../RattleSnake-Engine/out/Prism.exe --vulkan
../RattleSnake-Engine/out/Spire.exe --gl --aa
```

If you already cloned both projects, start at the Set-Location command
from the parent directory. Run setup after the engine's compiler pin changes.

## Run on Linux

The Linux x86-64 target is experimental. Follow the
[engine build instructions](https://github.com/SamG-Coder/RattleSnake#build-on-linux-x86-64-experimental)
for prerequisites and the pinned compiler's Windows prelude. Clone the
repositories side by side using the names above. Run this in Bash from
RattleSnake-Engine on Linux. WSL users who ran Windows setup can omit the
submodule update.

```bash
set -euo pipefail
git submodule update --init compiler
test "$(uname -m)" = x86_64
test "$(getconf LONG_BIT)" = 64
mkdir -p out
mapfile -t modules < <(tr -d '\r' < engine/sources.txt | sed '/graphics\/dx12\//d; s@platform/windows/@platform/linux/@')
for name in Aurora Prism Spire; do
  bash compiler/rattle/compiler/backend/windows/build.sh "${modules[@]}" "../RattleSnake-Demos/$name.rt"
  sed -n '7p' out/windows.i | grep -q 'Win64 required'
  { head -n6 out/windows.i; tail -n+8 out/windows.i; } |
    gcc -x c -std=gnu17 -O3 -fvisibility=hidden -fwrapv -fno-strict-aliasing -fno-builtin -Werror=implicit-function-declaration - -o "out/$name" -lGL -lX11 -lm -l:libvulkan.so.1
done
cd ../RattleSnake-Demos
../RattleSnake-Engine/out/Aurora --test
```

Omit --test to open the window. Linux tests ran under WSL with Mesa
llvmpipe. Physical GPU acceleration was verified on Windows.

## Edit a shader

1. Open [shaders/aurora.rt](shaders/aurora.rt).
2. Change `let t = phase * 6.283185;` to `let t = phase * 12.56637;`
   to double the number of cycles in one animation period.
3. Save and relaunch Aurora. The host compiles the shader at startup.
   No host rebuild is needed for shader changes.

Aurora asks for programmable graphics and compute. Use --vulkan on Windows
or Linux, or --dx12 on Windows. Prism and Spire also accept --gl or --software.
Keep the Vulkan SDK Bin folder on PATH for spirv-cross-c-shared.dll on Windows.
Add --gpu to reject software drivers, or --aa with OpenGL for four samples.
See the [GPU guide](https://github.com/SamG-Coder/RattleSnake/blob/main/GPU.md)
for capabilities and limitations.

## Run the tests

From the demo root in PowerShell, run the three scripted checks. Each
produces a BMP. Aurora uses out if present and otherwise the working
directory. The games write their captures in the working directory.

```powershell
foreach ($name in @('Aurora','Prism','Spire')) {
    $run = Start-Process -FilePath "../RattleSnake-Engine/out/$name.exe" -ArgumentList '--vulkan','--test' -Wait -PassThru
    if ($run.ExitCode) { throw "$name failed with exit code $($run.ExitCode)" }
}
```

Aurora renders 18 frames. Prism and Spire advance 240 frames at six fixed
ticks per frame. Prism checks at least three block hits. Spire checks all
24 floors. Exit 23 indicates a missing or incompatible driver, 70 a shader
load or graphics pipeline failure, and 71 a compute failure.

[Apache License 2.0](LICENSE)
