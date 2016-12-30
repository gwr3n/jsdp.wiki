[Stochastic Programming](https://en.wikipedia.org/wiki/Stochastic_programming) is a framework for modeling and solving problems of decision making under uncertainty. Stochastic Dynamic Programming, originally introduced by [Richard Bellman](https://en.wikipedia.org/wiki/Richard_E._Bellman) in his seminal book [Dynamic Programming](https://www.amazon.co.uk/Dynamic-Programming-Dover-Computer-Science/dp/0486428095), is a branch of Stochastic Programming that deals with multistage decision processes and takes a "functional equation" approach to the discovery of optimum policies. 

For a comprehensive discussion on Stochastic Dynamic Programming please refer to Bellman's [Dynamic Programming](https://www.amazon.co.uk/Dynamic-Programming-Dover-Computer-Science/dp/0486428095) book.

##A motivating example: Gambler's ruin

This problem is taken from W. L. Winston, Operations Research: Applications and Algorithms (7th Edition), Duxbury Press, 2003, chap. 19, example 3.
  
A gambler has `initialWealth`. She is allowed to play a game of chance over a given `betHorizon`, and her goal is to maximize her probability of ending up with a least `targetWealth`. 
  
If the gambler bets $_b_ on a play of the game, then with probability _p_, she wins the game and increases her capital position by $_b_; with probability (1-_p_), she loses the game and decreases her capital by $_b_. 
  
On any play of the game, the gambler may not bet more money than she has available.
  
Determine a betting strategy that will maximize the gambler's probability of attaining a wealth of at least $`targetWealth` by the end of the betting horizon. 

##General structure of a Stochastic Dynamic Program
To model a problem such as the one just presented as a Stochastic Dynamic Program one has to specify 
* A planning horizon comprising _T_ periods
* The finite set _S_[t] of possible **states** in which the system may be found in period _t_ belonging to _T_
* The finite set _A_[_s_] of possible **actions** that may be taken in state _s_ belonging to _S_[_t_]
* The **immediate cost** (resp. profit) incurred if action _a_ belonging to _A_[_s_] is taken in state _s_
* The **transition probability** _p_[_i,j,a_] from state _i_ to state _j_ when action _a_ is taken in state _s_
* The **functional equation** _f_[_s_] denoting the minimum expected total cost (resp. maximum expected total profit) incurred over periods _t,t+1,...,T_ when the system is in state _s_ belonging to _S_[_t_] at the beginning of period _t_.

Let the initial state of the system at the beginning of period 1 be _i_, the goal in Stochastic Dynamic Programming is to determine _f_[_i_].