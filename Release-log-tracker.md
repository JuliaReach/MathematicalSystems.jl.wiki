## RELEASE LOG FOR V0.11.0

## Breaking changes

*

## New features

* Overload more arithmetic operations for `IdentityMultiple` ([#150](https://github.com/JuliaReach/MathematicalSystems.jl/pull/150))
* Add negation operator for identity multiple ([#170](https://github.com/JuliaReach/MathematicalSystems.jl/pull/170))
* The `@system` macro now handles initial-value problems ([#147](https://github.com/JuliaReach/MathematicalSystems.jl/pull/147))
* Added constructors for systems receiving scalar arguments ([#167](https://github.com/JuliaReach/MathematicalSystems.jl/pull/167))

## Enhancements

* Add getter function `initial_state` for an initial-value problem ([#151](https://github.com/JuliaReach/MathematicalSystems.jl/pull/151))
* Add getter functions for field names of systems ([#152](https://github.com/JuliaReach/MathematicalSystems.jl/pull/152))
* In @system: add template `f_(x_, u_)` to allow for arbitrary input ([#154](https://github.com/JuliaReach/MathematicalSystems.jl/pull/154))
* Update docs of some discretization algorithms ([#153](https://github.com/JuliaReach/MathematicalSystems.jl/pull/153))
* Traits are extended for systems types as well ([#158](https://github.com/JuliaReach/MathematicalSystems.jl/pull/158))
* Fix numeric types in parsing scalar equation ([#169](https://github.com/JuliaReach/MathematicalSystems.jl/pull/169))
* Fix some scalar corner cases in `@system` ([#168](https://github.com/JuliaReach/MathematicalSystems.jl/pull/168))

## Bug fixes

* 

## Internal changes

* Add a test for the behavior of `@system` call without parentheses, ie. like `@system x' = Ax` ([#156](https://github.com/JuliaReach/MathematicalSystems.jl/pull/156))
