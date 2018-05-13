# Statecharts

Statecharts consists of:

* States
* Transitions

## States

State is the base building block of statecharts. There are 3 types of states:

* Atomic state
* Compound state (XOR)
* Parallel state (AND)
* History

Compound and Parallel states are building blocks for creating hierarchies in statecharts.

### State callbacks 

Each state can have 2 callbacks:

* enter
* exit

These are called when state is entered or left.

![Callbacks](statecharts/enter_exit.png)

### Atomic state

Atomic states are the leafs of statechart tree. Leafs are starting points in event processing, see 
[Transitions](#transitions).

### Compound state (XOR)

Compound state builds hierarchies of states. In compound state, only 1 of children states is active at a time.

Compound state also defines 1 initial state which is activated if no child is target of the transition.

![Compund state](statecharts/compound_state.png)

In this example, if `Compound state` is active, then also 1 of it's children is active. In this case `S1` is 
activated as initial state.

### Parallel state (AND)

Parallel state is another hierarchical state. Like compound state it consists of children states but this
time it's all children states are active at the same time.

![Parallel state](statecharts/parallel_state.png)

In this example if `Compund state` is active, both `Child state 1` and `Child state 2` are active. 

As child states are compound states, also `S1.1` and `S2.1` are activated (marked with initial state arrow). 

### History state

History state is a memory of the statechart. Each compound/parallel state can be marked as history. If state is 
exited, then snapshot of the statechart subtree is made. Uppon re-enter to this particular state subtree 
is initialized from the snapshot from the history instead of usual initialization. 

## Transitions

State can also define events which can be triggered and captured when state is active. These 
events can transition statechart configuration from current state into another state. This triple
(event, start state, end state) is called transition. 

There is a special eventless transition which is processed automatically after state activation.
This can be useful for transient transitions or for special other occasions.

State inherits it's parents transitions. If event is triggered, at first all leaf state transitions
are considered. If leaf state can't process the event, then it's parent is visited and so on until root
state is reached or transition with current event is found.

### Condition

Each transition can have condition associated. If transition is selected for processing, condition 
predicated is evaluated and only if falsy, transition is not processed.

### Internal transition

If transition starts in compound state and points into it's descendant, then it can be marked as inernal. 
Internal transition will not exit and re-enter it's source state. 