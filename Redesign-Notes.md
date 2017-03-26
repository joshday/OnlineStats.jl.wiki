# Abstract types
- Everything is now a subtype of `OnlineStat{<:Input, <:Output}` to help with printing and a few other things


# Updating an OnlineStat
- `fit!` updates sufficient statistics, not necessarily the parameter of interest
- `value(o, nobs)` creates the parameter of interest

However, most usage should be done through `Series`

# Series
Operations are centered around a new `Series` type, which manages the updates.
```julia
mutable struct Series{I <: Input, W <: Weight, O <: Tuple} <: AbstractSeries
    weight::W   # weight types are now immutable
    stats::O    # Tuple of OnlineStats that have the same Input
    nobs::Int
    nups::Int
    id::Symbol
end
```
Usage:
```julia
o = Series(Mean(), Variance(), Moments(); weight = EqualWeight())
o = Series(datavector, Mean(), Variance(); weight = EqualWeight())
```

# `MV` type
Rather than have `Means`, `Variances`, etc. alongside `Mean`, `Variance`, I've introduced a new type to handle this:
```julia
means = MV(5, Mean())
```

# Code Deletion:
this:
```julia
type FitNormal{W<:Weight} <: DistributionStat{NumberIn}
    value::Ds.Normal
    var::Variance{W}
end
FitNormal(wgt::Weight = EqualWeight()) = FitNormal(Ds.Normal(), Variance(wgt))
nobs(o::FitNormal) = nobs(o.var)
_fit!(o::FitNormal, y::Real, γ::Float64) = _fit!(o.var, y, γ)
function value(o::FitNormal)
    if nobs(o) > 1
        o.value = Ds.Normal(mean(o.var), std(o.var))
    end
end
updatecounter!(o::FitNormal, n2::Int = 1) = updatecounter!(o.var, n2)
weight(o::FitNormal, n2::Int = 1) = weight(o.var, n2)
```
becomes this:
```julia
struct FitNormal <: DistributionStat{NumberIn}
    var::Variance
    FitNormal() = new(Variance())
end
fit!(o::FitNormal, y::Real, γ::Float64) = fit!(o.var, y, γ)
function value(o::FitNormal, nobs::Integer)
    nobs > 1 ? Ds.Normal(mean(o.var), std(o.var)) : Ds.Normal()
end
```