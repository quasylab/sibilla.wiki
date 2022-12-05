This is a formalism introduced in "[A Generic Mean Field Convergence Result for Systems of Interacting Objects](https://ieeexplore.ieee.org/abstract/document/4338232)" where a _system_ consists of a population of N identical interacting objects. 
At any step of computation, each object can be in any of its finitely many states. Objects evolve following a _clock-synchronous_ computation.

Each member of the population must either execute one of the transitions that are enabled in its current state (by executing an _action_), or remain in such a state. This choice is performed according to a probability distribution that depends on the whole system state. 

The stochastic process associated with a LIO specification is a _Discrete Time Markov Chain_ (DTMC) whose states consist of a vector of counting variables associating each state with the number of agents in this state. LIO models have been used to describe a number of case studies in different application domains.

***
# Examples

TBD