## New Features

- Added `islinear` trait-like function for abstract systems and for abstract maps ([#49](https://github.com/JuliaReach/MathematicalSystems.jl/pull/58))
- Added `isaffine` trait-like function for abstract systems and for abstract maps ([#49](https://github.com/JuliaReach/MathematicalSystems.jl/pull/62))

## Enhancements

- Merged the (analogue) definitions of discrete and continuous systems using Julia's metaprogramming functionality and the `@doc` macro ([#63](https://github.com/JuliaReach/MathematicalSystems.jl/pull/63))
- Added an `apply` method for maps, that implements the rule specified by the map ([#57](https://github.com/JuliaReach/MathematicalSystems.jl/pull/57))