[Stochastic programming](https://en.wikipedia.org/wiki/Stochastic_programming) is a framework for modeling and solving problems of decision making under uncertainty. [Stochastic dynamic programming](https://en.wikipedia.org/wiki/Stochastic_dynamic_programming), originally introduced by [Richard Bellman](https://en.wikipedia.org/wiki/Richard_E._Bellman) in his seminal book [Dynamic Programming](https://www.amazon.co.uk/Dynamic-Programming-Dover-Computer-Science/dp/0486428095), is a branch of Stochastic programming that deals with multistage decision processes and takes a "functional equation" approach to the discovery of optimum policies. 

For a comprehensive discussion on Stochastic dynamic programming please refer to Bellman's [Dynamic Programming](https://www.amazon.co.uk/Dynamic-Programming-Dover-Computer-Science/dp/0486428095) book.

## General structure of a stochastic dynamic program
To model problems via stochastic dynamic programming one has to specify 
* A **planning horizon** comprising _T_ periods
* The finite set _S_[_t_] of possible **states** in which the system may be found in period _t=1,...,T_
* The finite set _A_[_s_] of possible **actions** that may be taken in state _s_ belonging to _S_[_t_]
* The **transition probability** _p_[_i,j,a_] from state _i_ to state _j_ when action _a_ is taken in state _i_
* The **immediate cost** (resp. profit) incurred if action _a_ belonging to _A_[_s_] is taken in state _s_
* The **functional equation** _f_[_t,s_] denoting the minimum expected total cost (resp. maximum expected total profit) incurred over periods _t,t+1,...,T_ when the system is in state _s_ belonging to _S_[_t_] at the beginning of period _t_.

Let the initial state of the system at the beginning of period 1 be _i_, the goal in stochastic dynamic programming is to determine _f_[1,_i_].
 
## A motivating example: stochastic inventory control

Consider a 3-period inventory control problem. At the beginning of each period the firm should decide how many units of a product should be produced. If production takes place for x units, where x \> 0, we incur a production cost c(x). This cost comprises both a fix and a variable component: c(x) = 0, if x = 0; c(x) = 3+2x, otherwise.
  
Production in each period cannot exceed 4 units. Demand in each period takes two possible values: 1 or 2 units with equal probability (0.5). Demand is observed in each period only after production has occurred. After meeting current period's demand holding cost _h_=$1 per unit is incurred for any item that is carried over from one period to the next. Because of limited capacity the inventory at the end of each period cannot exceed 3 units. All demand should be met on time (no backorders). If at the end of the planning horizon (i.e. period 3) the firm still has units in stock, these can be salvaged at b=$2 per unit. The initial inventory is 1 unit.

Our modelling strategy neatly follows the steps presented for the previous example. Once more, we introduce a class to capture system states, as well as functional interfaces to capture actions, state transitions, and costs associated with a given state.

### Stochastic inventory control as a stochastic dynamic program

We formulate the stochastic inventory control problem as a stochastic dynamic program.

* There are 4 periods in the **planning horizon**
* The **state** _s_ in period _t_ represents the initial inventory level at the beginning of period _t_, which takes values in 1,...,3
* The **action** given state _s_ in period _t_ is the order quantity _Q_, which takes values in 0,...,4-s
* The **transition probability** _p_[_i,j,a_] from state _i_ to state _j_ when action _a_ is taken in state _i_ is derived from the probability distribution of the demand _d_ in period _t_
* The **immediate cost** c(_t,s,Q_) incurred if action _Q_ is taken in state _s_ at the beginning of period _t_=1,..,3 is 3+2 _Q_ +E[_h_ max(_s+Q-d_,0)] if Q \> 0, E[_h_ max(_s+Q-d_,0)] otherwise; finally, in period 4 c(4,_s,Q_)=E[_b_ max(_s+Q-d_,0)].

The **functional equation** is 

f(t,s)=min c(t,s,Q) + E[f(t+1,s+Q-d)]

with boundary condition f(T,s)=min c(4,s,Q); the aim is to determine f(1,1).

Given the functional equation, an optimal betting policy can be obtained via **forward recursion** or **backward recursion**.

## A motivating example: Gambler's ruin

This problem is adapted from W. L. Winston, Operations Research: Applications and Algorithms (7th Edition), Duxbury Press, 2003, chap. 19, example 3.
  
A gambler has $2, she is allowed to play a game of chance 4 times and her goal is to maximize her probability of ending up with a least $6. 
  
If the gambler bets $_b_ on a play of the game, then with probability 0.4 she wins the game, recoup the initial bet, and she increases her capital position by $_b_; with probability 0.6, she loses the bet amount $_b_. 
  
On any play of the game, the gambler may not bet more money than she has available.
  
Determine a betting strategy that will maximize the gambler's probability of attaining a wealth of at least $6 by the end of the betting horizon. 

### Gambler's ruin as a stochastic dynamic program

We formulate Gambler's ruin as a stochastic dynamic program.

* There are T=4 games in the **planning horizon**
* The **state** _s_ in period _t_ represents the initial wealth at the beginning of period _t_
* The **action** given state _s_ in period _t_ is the bet amount _b_
* The **transition probability** _p_[_i,j,a_] from state _i_ to state _j_ when action _a_ is taken in state _i_ is easily derived from the probability of winning a game (0.4)
* Let _f_[_t,s_] be the probability that, by the end of game 4, the gambler has at least $6, given that she has $_s_ at the beginning of game _t_. The **immediate profit** incurred if action _a_ is taken in state _s_ is given by the expected value 0.4 _f_[_t_+1,_s+b_]+0.6 _f_[_t_+1,_s-b_]

To derive the **functional equation** define _b_[_t,s_] a bet that attains _f_[_t,s_]. At the beginning of game 4 
* if _s_<3 it is impossible to attain the goal, i.e. _f_[4,_s_]=0 for _s_<3
* if _s_>5 the goal is attained, i.e _f_[4,_s_]=1 for _s_>5
* if 2<_s_<6 the gambler should bet enough to attain the goal, i.e. _f_[4,_s_]=0.4 for 2<_s_<6.

For _t_<4 the functional equation is

_f_[_t,s_]=max 0.4 _f_[_t_+1,_s+b_]+0.6 _f_[_t_+1,_s-b_]

where _b_ ranges in 0,...,_s_; the aim is to find f[1,2].

Given the functional equation, an optimal betting policy can be obtained via **forward recursion** or **backward recursion**.