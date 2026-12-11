# onescope

**A viewer and debugger for deterministic simulations: open a [OnePhysics](https://github.com/recursive-ai-oss/onephysics-csharp) or [OnePath](https://github.com/recursive-ai-oss/onepath-csharp) replay, or attach to a running program, scrub to any step exactly, inspect any entity, fork the world and poke it, and compare two builds of a library on the same run.** Everything the window does is also a command-line operation and an MCP tool, so scripts and AI agents can drive it the same way.

![A 3D physics replay scrubbed back and forth, with contact normals and joint limits drawn](https://raw.githubusercontent.com/recursive-ai-oss/onescope-csharp/main/docs/media/physics-scrub.gif)

```
dotnet tool install --global RecursiveAI.OneScope.Tool
onescope open run.oppr
onescope open run.oppr --headless --run 'seek {"step":40}' --run 'inspect {"entity":1}' --run 'capture_frame {"path":"frame.png"}'
```

onescope re-simulates the library itself rather than playing back logged frames, so seeking to a step lands on exactly the state that playing straight to it gives, and the world hash it reports is the library's own. Forks and pokes never change the original file or the running program.

This readme is shared by four packages:

| Package | What it is |
|---|---|
| `RecursiveAI.OneScope.Tool` | The `onescope` command and shell. Requires .NET 10. |
| `RecursiveAI.OneScope.Probe` | What a host program calls to stream its replay to the viewer. BCL only; one branch per call when nothing is connected. |
| `RecursiveAI.OneScope.Sdk` | The module contract a library implements to open its files in onescope. BCL only. |
| `RecursiveAI.OneScope.Attach` | The viewer side of a probe, and the `.oscope` session file. BCL only. |

See the [README](https://github.com/recursive-ai-oss/onescope-csharp#readme) for more recordings and the command line, [live attach](https://github.com/recursive-ai-oss/onescope-csharp/blob/main/docs/live-attach.md) for watching your own program, and [module authoring](https://github.com/recursive-ai-oss/onescope-csharp/blob/main/docs/module-authoring.md) for adding a library.

Licensed under MIT OR Apache-2.0. Copyright (c) Recursive AI, LLC.
