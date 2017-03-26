# Abstract types
- Everything is now a subtype of `OnlineStat{<:Input, <:Output}` to help with printing and a few other things


# Updating an OnlineStat
- `fit!` updates sufficient statistics, not necessarily the parameter of interest
- `value(o, nobs)` creates the parameter of interest