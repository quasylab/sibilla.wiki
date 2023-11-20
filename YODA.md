Sibilla provides a module that simplifies the specification of YODA models.

A [YODA model](https://ieeexplore.ieee.org/abstract/document/9935092) is an agent description language where the focus is on the intercommunication between agents and the environment. The former is defined in terms of 1) state, 2) observations, 3) set of actions, and 4) behaviour. In YODA, observations are provided by the system, which acts as a first-class citizen and allows the agents to communicate with each other.

YODA can be used to model scenarios where agents are required to interact with a supervisor and are able to decide themselves which action should be performed in order to reach the goal.

Each YODA model consists of a sequence of elements declaring:
* _Constants and model parameters_;
* _Agents declaration_;
* _Scene elements_;
* _Environment_;
* _System configurations_;
* _Measures_.

***
# Examples
In this section, we can find different examples that show how YODA models work.

The available case studies are:
* [_Robotic Scenario_](https://github.com/quasylab/sibilla/wiki/YODA#robotic-scenario): a model where robots have to reach a goal area while avoiding obstacles.

## Robotic Scenario
In our Robotic Scenario, a robot (the agent) has to reach a goal area located on the opposite side of its starting row. 

The robot moves inside a grid environment while avoiding obstacles randomly distributed in the area.

In this case, the robot has a non-deterministic behaviour and when an obstacle is met, it may equally decide to go to its right or left. Otherwise, the robot will keep moving forward.

The example is available at [the following link](https://colab.research.google.com/drive/1-mf7h9-Qps3_da_TpY_hAW9IRvbGuyef?usp=sharing).

### Model Explanation

A Robotic model can be described in Sibilla, using YODA, as follows:

```
param height = 10;
param width = 10;
param no = 10;
param na = 3;

agent Robot =
    state:
        int dirx = 0; int diry = 0;
    features:
        int x = 0; int y = 0;
    observations:
        bool north = false; bool south = false; 
        bool east = false; bool west = false; 
        bool goal = false;
    actions :
        moveNorth [ dirx <- 0; diry <- 1;]
        moveSouth [ dirx <- 0; diry <- -1;]
        moveEast [ dirx <- 1; diry <- 0;]
        moveWest [ dirx <- -1; diry <- 0;]
        stop [ dirx <- 0; diry <- 0; ]
    behaviour :
        when goal -> [ stop: 1 ]
        orwhen !north -> [ moveNorth: 1 ]
        orwhen !east -> [ moveEast: 1 ]
        orwhen !west -> [ moveWest: 1 ]
        otherwise [ stop: 1 ]
end

element Obstacle =
    int posx = 0; int posy = 0;
end

environment:
    sensing :
        Robot [
            north <- any Obstacle : (posy==it.y+1)&&(posx==it.x);
            south <- any Obstacle : (posy==it.y-1)&&(posx==it.x);
            east <- any Obstacle : (posx==it.x+1)&&(posy==it.y);
            west <- any Obstacle : (posx==it.x-1)&&(posy==it.y);
            goal <- it.y==height+1;
        ]
    dynamic :
        Robot [
           x <- x + dirx;
           y <- y + diry;
        ]
 end

 configuration Main :
    for ox sampled distinct 5 time from U[0, width] do
       Obstacle[ posx = ox; posy = 7; ]
    endfor
    Robot[ x = 9 ; y = 0 ; ]
 end
```

#### Parameters
Parameters are values that can be changed even after the model has been loaded. In the Robotic model, we have:

```
param height = 10;
param width = 10;
param no = 10;
param na = 3;
```
where `height` and `width` are respectively the height and the width of the grid (both set to 10), `no` is the number of obstacles that will be placed in the environment, and `na` is the number of agents that will operate in the environment.

#### Agents

#### Elements

#### Environment

#### Configuration