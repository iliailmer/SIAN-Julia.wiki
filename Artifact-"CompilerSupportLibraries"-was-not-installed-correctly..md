Issue at running `using SIAN` after installation:
```
LoadError: LoadError: InitError: Artifact "CompilerSupportLibraries" was not installed correctly. Try `using Pkg; Pkg.instantiate()` to re-install all missing resources.
```
## Fix

From [here](https://discourse.julialang.org/t/unable-to-automatically-install-compilersupportlibraries/36669/3):

 * Run the following commands
```
] add https://github.com/giordano/DebugArtifacts.jl
using DebugArtifacts
debug_artifact("CompilerSupportLibraries")
```
This adds missing artifacts. On M1 macOS this resolves the issue entirely, though the author of the fix warns that this may not be the case for all.