Welcome to the expertino-rcll wiki!


# New Agent Design

## Goal Level
Needs to at provide a PDDL specification (PDDL goal) so plans can be formed


Open question: What is an Objective?
 - Is it a specific order
 - a set of orders
 - a set of desired product traits (that might be matched by an order or not) 
 - or something else?
 - how to deal with the old "support goals" e.g., buffering cap station, pay at ring station

## Domain Level
 - Some form of PDDL
 - Workpiece centric
 - no direct notion of a robot
 - actions are more of the sense “workpiece o from a to b"
 - results in some states not being fully modeled
   e.g., a robot fails with some action
   -> push down this responsibility to the execution framework
 - Assignment of robots to actions that are "selected" by the planner

Open Questions:
 - What kind of PDDL is needed
 - How to deal with partial effects mid-execution
 - What are properties of plans (e.g., have explicit partial order? How to measure progress of a plan and determine the set of required robots for it)
 - Are robots (indirectly) part of the domain (e.g., resource counting)

## Execution Framework
execution framework also models the sub tasks of the
actions directly, takes care of most of the error
recovery (at least until definite failure)

 - State Machines / Behaviour Trees as base of execution one planning-level action maps to a skill that might have some sub skills
 - execution level takes care of determining control sequence, low-level error handling, etc.
   -> get good feedback, but not make it part of higher-level logic
 - Requires pre-defined cancellation behaviour with defined states and encapsulation (likely through ROS action semantics)


# Task List
1. Come up with an example PDDL domain
2. Build the execution level for the simulation
3. Work on PDDL processing in CLIPS (currently has issues with temporal actions, does not support quantifiers etc)
4. 