## New Features

* add `BlackBox` system types, that represent an ODE given by a right-hand side, `x' = f(x, u)` ([#84](https://github.com/JuliaReach/MathematicalSystems.jl/pull/84))

## Enhancements

* removed redundant type argument `N` in `IdentityMultiple` constructor `I(λ, n, N)` from `UniformScaling` ([#86](https://github.com/JuliaReach/MathematicalSystems.jl/pull/86))
* added linear indexing for `IdentityMultiple` ([#88](https://github.com/JuliaReach/MathematicalSystems.jl/pull/88))
* make multiplication of `IdentityMultiple` with vectors and matrices faster ([#89](https://github.com/JuliaReach/MathematicalSystems.jl/pull/89))