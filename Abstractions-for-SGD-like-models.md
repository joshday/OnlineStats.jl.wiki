# How OnlineStats uses abstraction for SGD-like algorithms

- Models are a function of a linear predictor `eta = X * B`.
- Models of form `f(B) + g(B)` implemented as `f(eta) + g(B)`.
  - updates occur element-wise as `B[j] -= f'(eta) * x[j]`
  - Ex: For derivative of `LinearRegression`, I want `-(y - eta)`, not `-(y - dot(x, B)) * x`
- When I get a gradient, I only want it for `f(B)`, as I use prox operators for `g(B)`


Possible abstraction (should live outside of OnlineStats).  Don't enforce anything on user.  I'm not too attached to the names.
```julia
abstract OnlineAlgorithm
type SGD <: OnlineAlgorithm end
type AdaGrad <: OnlineAlgorithm end
...

abstract Penalty
type NoPenalty <: Penalty end
type ElasticNetPenalty <: Penalty 
    a::Float64
end
...

abstract LearnableTransformation
abstract LinearPredictor <: LearnableTransformation
type LinearRegression <: LinearPredictor end
type LogisticRegression <: LinearPredictor end
...
```

