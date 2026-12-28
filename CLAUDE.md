# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

C# class library (.NET Framework 4.8) for building 2D serial manipulators in tree form and solving their forward kinematics.

## Build

The project is an old-style (non-SDK) csproj using `packages.config`, so build with Visual Studio's MSBuild. MSBuild is not necessarily on PATH; locate it with vswhere. From the repo root, in PowerShell:

```powershell
$msbuild = & "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -latest -find 'MSBuild\**\Bin\MSBuild.exe' | Select-Object -First 1

# Restore NuGet packages into .\packages (needed once)
& $msbuild manipulator2d\Manipulator2D.csproj -t:Restore -p:RestorePackagesConfig=true "-p:SolutionDir=$PWD/"

# Build
& $msbuild manipulator2d\Manipulator2D.csproj -p:Configuration=Debug
```

Target the csproj, not `Manipulator2D.sln`: the solution references `manipulator2d.Tests\manipulator2d.Tests.csproj`, which is not in the repository, so restoring or building the solution fails with MSB3202. There are consequently no tests to run, and no linter is configured.

New `.cs` files must be added to the csproj by hand as `<Compile Include="..." />`; there is no globbing.

`habo.geometry` (`Point2D`, `Vector2D`, `Arc2D`, `Circle2D`, `Angle`, `Intersection`) is a binary checked in at `manipulator2d/Resources/habo.geometry.dll`; its source is not here.

## Architecture

A `Manipulator` holds a root `Transfo` (`BaseTransfo`). Each `Transfo` has child transfos (`AddTransfo`) and one `ResultingNode`, a named point at the origin of the frame it produces. Transforms are 3x3 homogeneous matrices (MathNet), written column by column with `DenseOfColumns`; angles are in radians.

**`GlobalTransfoMatrix` is the incoming frame from the parent and does not include the transfo's own local matrix.** The resulting frame is `GlobalTransfoMatrix * LocalTransfoMatrix`; it is passed to the children as their `GlobalTransfoMatrix` and its origin becomes `ResultingNode.Position`.

There is no explicit solve step. Everything is event-driven and synchronous:

1. Setting `IActuator.IsValue` raises `ValueChanged`.
2. The subscribed transfo runs `UpdateTransfoMatrix(value)`, which assigns `LocalTransfoMatrix`.
3. The `LocalTransfoMatrix` / `GlobalTransfoMatrix` setters recompute the resulting node and recurse depth-first through the children.
4. `Node.PositionChanged` fires if the position changed, which can trigger node-driven transfos elsewhere in the tree.

### Kinds of transfo

- **Fixed or actuator-driven**: `RevoluteTransfo`, `PrismaticTransfo`, `PointOnCircleTransfo` (actuator only), `MatrixBasedTransfo` (fixed matrix; ignores its actuator). The `*MappingTransfo` variants linearly map the actuator range (`origin`) to a joint range (`target`), allowing one actuator to drive several joints.
- **Node-driven** (closed-loop linkages): `QuadTransfo`, `QuadTransfo2` (four-bar linkages, via circle intersection) and `LongHoleTransfo` (pin in a slot). They take no actuator; they read the positions of other `Node`s and subscribe to `PositionChanged` on only some of them (e.g. only `node3` in `QuadTransfo`). Since siblings update in list order, a node-driven transfo can read nodes that are not yet updated; `AddTransfo(transfo, atBeginning: true)` controls that order.

To add a transfo, derive from `Transfo`, assign `LocalTransfoMatrix` in `UpdateTransfoMatrix`, and call `UpdateTransfoMatrix` at the end of the constructor: the base constructor only subscribes to the actuator and does not compute the initial matrix. `AddTransfo` needs the local matrix to be set already.

### Behaviours to know

- Non-empty node names must be unique within a manipulator (`ManipulatorExceptionNodeAlreadyExists`). `TransfoAdded` events bubble up to `Manipulator` for this check, which happens after the child has already been added to its parent.
- Unnamed nodes use `""`, not `null`: lookups call `Name.Equals` directly. `Manipulator.GetNodes()` omits them.
- `ActuatorBase` limits are enforced only by `MoveBy`; setting `IsValue` directly is not clamped.
- `PrismaticTransfo` normalizes `direction` in the actuator constructor, but uses `translation` as is in the fixed constructor.
