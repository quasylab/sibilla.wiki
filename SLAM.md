A system in SLAM consists of a set of interacting agents.  Each agent is equipped with a set of _attributes_. Some of these attributes are under the agent's control and are updated during its evolution. In contrast, others depend on the environment where the agent operates, and their values are updated as time passes. These are used to model the fact that an agent, like in [[YODA]], can _sense_ its environment. 

In SLAM, agents interact via explicit message passing via _attribute-based communication primitives_: an agent sends messages to other agents satisfying a given predicate. 
When a new message is received or given time is passed, due to a _timeout_, an agent can send a set of messages and change its state. 

The stochastic process associated with a SLAM specification is a _Timed Process_ where actions and activities may have a duration sampled by generic distributions. 
The behaviour of an agent consists of a set of states. Each agent state describes how the agent reacts when a message is received and how agent attributes are changed while time is passing. 

A _time-out behaviour_ can be also defined in a state to execute a sequence of actions when no message is received for the given amount of time.

