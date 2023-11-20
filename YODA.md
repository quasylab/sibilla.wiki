Sibilla provides a module that simplifies the specification of YODA models.

A [YODA model](https://ieeexplore.ieee.org/abstract/document/9935092) is an agent description language where the focus is on the intercommunication between agents and the environment. The former is defined in terms of 1) state, 2) observations, 3) set of actions, and 4) behaviour. In YODA, observations are provided by the system, which acts as a first-class citizen and allows the agents to communicate with each other.

YODA can be used to model scenarios where agents are required to interact with a supervisor and are able to decide themselves which action should be performed in order to reach the goal.

Each YODA model consists of a sequence of elements declaring:
* _[Constants](https://github.com/quasylab/sibilla/wiki/YODA#constants) and [model parameters](https://github.com/quasylab/sibilla/wiki/YODA#parameters)_;
* _[Agents declaration](https://github.com/quasylab/sibilla/wiki/YODA#agents)_;
* _[Scene elements](https://github.com/quasylab/sibilla/wiki/YODA#elements)_;
* _[Environment](https://github.com/quasylab/sibilla/wiki/YODA#environment)_;
* _[System configurations](https://github.com/quasylab/sibilla/wiki/YODA#configuration)_;
* _Measures_.


## Parameters
Parameters are values that can be changed even after the model has been loaded. In the Robotic model, we have:

```
param no = 10;
param na = 3;
```
where `no` is the number of obstacles that will be placed in the environment, and `na` is the number of agents that will operate in the environment.

## Constants
Constants are used to associate specific values to names, and can not be changed when the model is loaded. In the Robotic model, we have:
```
const height = 10;
const width = 10;
```
where `height` and `width` are respectively the height and the width of the grid (both set to 10).

## Agents
The agent declaration is the main component of a YODA model and is declared in the following manner:
```
agent <agentName> =
    <stateDeclaration>
    <featuresDeclaration>
    <observationsDeclaration>
    <actionsDeclaration>
    <behaviourDeclaration>
end
```
Now we see in detail each declaration of the agent.

### Agent State
The state represents the inner knowledge of the agent and is declared as follows:
```
state: 
    (<nameDeclaration;>)*
```
The component is preceded by the keyword `state` and the `nameDeclaration` is used to declare a variable, its type, and the default value.

In the Robotic Scenario, the agent state can be declared as follows:
```
state:
    int dirx = 0; int diry = 0;
```
In this example we can highlight the direction of the agent on both axes.

### Agent Features
The features are used to declare the external information of an agent, meaning that are not under its control. The syntax is the same as the state declaration, but the keyword `features` is used.

A robot may consider as its features the position it has inside the environment, as follows:
```
features:
    int x = 0; int y = 0;
```

### Agent Observations
Observations refers to the capacity of the agents to sense its surroundings. The syntax is the same as the state declaration, but the keyword `observations` is used.

In the Robotic Scenario, the robot can observe its closer cells and can recognise if it has reached the goal area. The declaration can be the following:

```
observations:
    bool north = false; bool south = false; 
    bool east = false; bool west = false; 
    bool goal = false;
```

### Agent Actions

```
actions :
    moveNorth [ dirx <- 0; diry <- 1;]
    moveSouth [ dirx <- 0; diry <- -1;]
    moveEast [ dirx <- 1; diry <- 0;]
    moveWest [ dirx <- -1; diry <- 0;]
    stop [ dirx <- 0; diry <- 0; ]
```

### Agent Behaviour


```
behaviour :
    when goal -> [ stop: 1 ]
    orwhen !north -> [ moveNorth: 1 ]
    orwhen !east -> [ moveEast: 1 ]
    orwhen !west -> [ moveWest: 1 ]
    otherwise [ stop: 1 ]
```

## Elements
Elements in YODA represent those entities that are static and don't perform any operation. They can be declared as follows:
```
element <elementName> = 
    (<nameDeclaration>;)*
end
```
where `<elementName>` is the name of the element, while `<nameDeclaration>` is used to declare a field variable.

In the Robotic Scenario case, we can declare an Obstacle as an element that has both positions x and y. The initial value is set to 0.

```
element Obstacle =
    int posx = 0; int posy = 0;
end
```

## Environment
```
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
```

## Configuration

```
configuration Main :
   for ox sampled distinct 5 time from U[0, width] do
      Obstacle[ posx = ox; posy = 7; ]
   endfor
   Robot[ x = 9 ; y = 0 ; ]
end
```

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
