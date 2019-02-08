## New Features

- Added `islinear` trait-like function for abstract systems and for abstract maps ([#58](https://github.com/JuliaReach/MathematicalSystems.jl/pull/58))
- Added `isaffine` trait-like function for abstract systems and for abstract maps ([#62](https://github.com/JuliaReach/MathematicalSystems.jl/pull/62))
- Added an `apply` method for maps, that implements the rule specified by the map ([#57](https://github.com/JuliaReach/MathematicalSystems.jl/pull/57))
- Added the `IdentityMap` type ([#54](https://github.com/JuliaReach/MathematicalSystems.jl/pull/54))
- Added the `ResetMap` type ([#55](https://github.com/JuliaReach/MathematicalSystems.jl/pull/55))
- Added more maps: `ConstrainedIdentityMap`, `ConstrainedLinearMap`, `ConstrainedAffineMap` and updated others to match the definitions for systems; [this table](https://github.com/JuliaReach/MathematicalSystems.jl/issues/60#issue-406114195) ([#66](https://github.com/JuliaReach/MathematicalSystems.jl/pull/66))

## Enhancements

- Merged the (analogue) definitions of discrete and continuous systems using Julia's metaprogramming functionality and the `@doc` macro ([#63](https://github.com/JuliaReach/MathematicalSystems.jl/pull/63))
