The example presented in section [[Stochastic Dynamic Programming in Java]] leveraged high level modelling constructs (functional interfaces, lambda expressions, MapReduce, etc) available in Java 8 to implement a forward recursion algorithm to tackle two specific problems. 

jsdp builds upon these modelling constructs and provides an additional layer of abstraction to model problems of decision making under uncertainty via Stochastic Dynamic Programming. 

The library features off-the-shelf algorithms (forward recursion, backward recursion, scenario reduction, etc) to tackle generic problems of decision making under uncertainty with univariate or multivariate state descriptors.

In what follows, we will survey key modelling constructs offered by jsdp and we will demonstrate its flexibility on a well-known problem from stochastic inventory control.

## Key Library Classes

For a complete overview on the library classes please refer to the library [javadoc](http://gwr3n.github.io/jsdp/javadoc/index.html).

The key abstractions required to model a stochastic dynamic program are provided in package [jsdp.sdp](https://github.com/gwr3n/jsdp/tree/master/jsdp/src/main/java/jsdp/sdp). More specifically,

* `State`
* `Action`
* `ImmediateValueFunction`
* `TransitionProbability`
* `StateTransitionFunction` and `RandomOutcomeFunction`

The abstraction for the functional equation is provided by class `Recursion`, which generalizes `BackwardRecursion` and `ForwardRecursion`.

## A Motivating Example: Stochastic Inventory Control

Consider a _T_-period inventory control problem. At the beginning of each period the firm should decide how many units of a product should be produced. If production takes place for _x_ units, where _x_ \> 0, we incur a production cost _c_(_x_). This cost comprises both a fix and a variable component: _c_(_x_) = 0, if _x_ = 0; _c_(_x_) = _a+v*x_, otherwise.
  
Demand in each period _t_ is normally distributed with mean `meanDemand[t]` and coefficient of variation `coefficientOfVariation`. Demand is observed in each period only after production has occurred. After meeting current period's demand holding cost of $_h_ per unit is incurred for any item that is carried over from one period to the next. Unmet demand in any given period is backordered at cost $_b_ per unit per period. The initial inventory is `initialInventory` units.

## Stochastic Inventory Control as a Stochastic Dynamic Program

## Stochastic Inventory Control via jsdp

The complete code is available [here](https://github.com/gwr3n/jsdp/blob/master/jsdp/src/main/java/jsdp/app/inventory/univariate/StochasticLotSizing.java).
