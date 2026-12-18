# RattleSnake demos

Two standalone Rattle games use the same engine modules. Neither game
is required to build or test the engine. Place this directory beside
RattleSnake-Engine and complete the engine setup first.

| Demo | Controls | Feature check |
| --- | --- | --- |
| Prism | Space launches. Move with A/D or arrows. R resets. | Swept collisions, reflected velocities, particles, lighting and UI |
| Spire | Space drops the moving slab. R resets. | Scene hierarchy, camera tracking, transform composition and precise overlap |

Escape exits. Add --aa for four samples. Use --gpu for strict hardware
selection, --gl to permit any OpenGL driver, or --software for CPU rendering.

From the Windows engine root run

```powershell
./build.ps1 -Source (@(Get-Content engine/sources.txt) + '../RattleSnake-Demos/Prism.rt') -Name Prism
./build.ps1 -Source (@(Get-Content engine/sources.txt) + '../RattleSnake-Demos/Spire.rt') -Name Spire
./out/Prism.exe --aa
./out/Spire.exe --aa
```

For Linux follow the engine README, substituting ../RattleSnake-Demos/Prism.rt
or ../RattleSnake-Demos/Spire.rt for tests/renderer.rt and choosing a matching
output filename. Run the result without arguments to play.

--test advances 240 deterministic frames with six simulation ticks per
frame, saves a BMP in the working directory and exits. Prism checks for
at least three block hits. Spire checks completion of all 24 levels.
Exit status zero means the scripted run passed.

[Apache License 2.0](LICENSE).
