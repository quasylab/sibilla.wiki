Sibilla provides a module that simplifies the specification of YODA models.

A [YODA model](https://ieeexplore.ieee.org/abstract/document/9935092) is an agent description language where the focus is on the intercommunication between agents and environment. The former is defined in term of 1) state, 2) observations, 3) set of actions, and 4) behaviour. In YODA, observations are provided by the system, which acts a first-class citizen and allows the agents to communicate between each other.

YODA can be used to model scenarios where agents require to interact with a supervisor and are able to decide themselves which action should be performed in order to reach the goal.

***
# Examples
In this section, we can find different examples that shows how YODA models work.

The available case studies are:
* [_Robotic Scenario_](https://github.com/quasylab/sibilla/wiki/YODA#robotic-scenario): a model where robots have to reach a goal area while avoiding obstacles.

## Robotic Scenario
In our Robotic Scenario, a robot (the agent) has to reach a goal area located on the opposite side of its starting row. 

The robot moves inside a grid environment, while avoiding obstacles randomly distributed in the area.

In this case, the robot has a non-deterministic behaviour and when a obstacle is met, it may equally decide to go to its right or left. Otherwise, the robot will keep moving forward.

The example is available at [the following link](https://colab.research.google.com/drive/1-mf7h9-Qps3_da_TpY_hAW9IRvbGuyef?usp=sharing).