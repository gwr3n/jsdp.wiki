We illustrate how to implement **forward recursion** in Java by relying on modelling constructs introduced in Java 8.

## Key Java 8 features

In order to implement a compact **forward recursion** algorithm we will rely on lambda calculus, functional interfaces, streams, and MapReduce.

A tutorial on Java lambda calculus and functional interfaces can be accessed [here](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html).

Tutorials on Java collections, streams, and MapReduce operations can be accessed [here](https://docs.oracle.com/javase/tutorial/collections/streams/index.html).

## Applications

We discuss two examples of how Stochastic Dynamic Programming can be implemented in Java, the relevant code can be found in this [package](https://github.com/gwr3n/jsdp/tree/master/jsdp/src/main/java/jsdp/app/standalone); please note that these examples do not rely on the jsdp library.

### Gambler's ruin

This problem is taken from W. L. Winston, Operations Research: Applications and Algorithms (7th Edition), Duxbury Press, 2003, chap. 19, example 3.
  
A gambler has `initialWealth`. She is allowed to play a game of chance over a given `betHorizon`, and her goal is to maximize her probability of ending up with a least `targetWealth`. 
  
If the gambler bets $b on a play of the game, then with probability p, she wins the game and increases her capital position by $b; with probability (1-p), she loses the game and decreases her capital by $b. 
  
On any play of the game, the gambler may not bet more money than she has available.
  
Determine a betting strategy that will maximize the gambler's probability of attaining a wealth of at least $`targetWealth` by the end of the betting horizon. 

We will rely on the following libraries

    import java.util.Arrays;
    import java.util.HashMap;
    import java.util.Map;
    import java.util.function.Function;
    import java.util.stream.DoubleStream;

In file `GamblersRuin.java` we create the following class

    public class GamblersRuin {
      int betHorizon;
      double targetWealth;
      double[][] pmf;
      ...
    }

with member variables `betHorizon`, which denotes the number of games we allow, `targetWealth`, which denotes our target wealth at the end of the `betHorizon`, and `pmf` a two dimensional array that records a given probability mass function describing the probability of winning/losing a game and the associated payoff/loss.

We define the following constructor

    public class GamblersRuin {
      ...
      public GamblersRuin(double targetWealth,
                          int betHorizon,
                          double[][] pmf) {
         this.targetWealth = targetWealth;
         this.betHorizon = betHorizon;
         this.pmf = pmf;
      }
      ...
    }

and we introduce a nested class to model the state of the system

    public class GamblersRuin {
      ...
      class State{
        int period;
        double money;

        public State(int period, double money){
           this.period = period;
           this.money = money;
        }

        public double[] getFeasibleActions(){
           return actionGenerator.apply(this);
        }
      
        @Override
        public int hashCode(){
           String hash = "";
           hash = (hash + period) + "_" + money;
           return hash.hashCode();
        }

        @Override
        public boolean equals(Object o){
           if(o instanceof State)
              return  ((State) o).period == this.period &&
                      ((State) o).money == this.money;
           else
              return false;
        }

        @Override
        public String toString(){
           return this.period + " " + this.money;
        }
        ...
     }

### Inventory control

Consider a 3-period inventory control problem. At the beginning of each period the firm should decide how many units of a product should be produced. If production takes place for x units, where x \> 0, we incur a production cost c(x). This cost comprises both a fix and a variable component: c(x) = 0, if x = 0; c(x) = 3+2x, otherwise.
  
Production in each period cannot exceed 4 units. Demand in each period takes two possible values: 1 or 2 units with equal probability (0.5). Demand is observed in each period only after production has occurred. After meeting current period's demand holding cost of $1 per unit is incurred for any item that is carried over from one period to the next. Because of limited capacity the inventory at the end of each period cannot exceed 3 units. All demand should be met on time (no backorders). If at the end of the planning horizon (i.e. period 3) the firm still has units in stock, these can be salvaged at $2 per unit. The initial inventory is 1 unit.