# Welcome to the go-emas wiki!
This project aims in delivering an optimization system that takes benefits from parallelism.

The project was inspired by:
https://github.com/ParaPhraseAGH/erlang-emas. There can be found a general description of the algorithm.

Our implementation is written in Go. To make the system flexible, we divided it into components that can be  easily replaced. This wiki briefly describes each component.

# Main components

## Environment

This component models an environment that agents can communicate with. `Environment` component initializes the population, calling method from `PopulationFactory`. Next, a loop is started. Each iteration can be divided into three phases:
* Agents tag themselves
* Agents execute their actions
* Stop condition is checked

The environment manages only a general flow and decides, which phase of algorithm should currently be performed. This allows agents to be autonomous and independent. They only communicate with environment to inform about agent's death or birth. They can do this using callbacks (`DeleteFromPopulation`, `AddToPopulation`) they receive from the environment. They can also obtain a random agent from environment, calling `GetAgentByTag`. This callback returns a random agent which is going to perform specified action.

## PopulationFactory

It publishes a method `CreatePopulation` which returns agents in number given as argument.

## Stopper

Its method `Stop` returns boolean that indicates whether the algorithm should already stop. Different implementations of `Stopper` can model different stop conditions.

## Agent

Agent models behaviour of a single, independent actor from the evolutionary algorithm. Each agent has its own `ID`. `Solution` models a genotype of an agent and remains constant during whole agent's life. `Energy` shows vital forces of agent. It is passed to `TagCalculator` which returns, which action should agent perform, depending on the value of `Energy`.
Agent can perform 3 types of actions:
* `Death`
* `Reproduction`
* `Fight`

Each action (except `Death`, which only removes agent from the population) can change the value of agent's energy. When agent reproduces, it looses some energy, which is given to its child. When agents fight, one of them looses a portion of energy, which is transferred to its rival. Operations like `Death` or obtaining rival are possible thank to callbacks from the `Environment` described above.

## Comparator

It publishes a method `Compare` which takes two agents and returns boolean indicating which agent has a better solution. The solution is better, when it corresponds to higher fitness. Computing fitness is a job of `FitnessCalculator`.

## FitnessCalculator

It calculates fitness corresponding to a particular solution. Worth mentioning is that the type of solution can vary between implementations - typically it is an array. To achieve flexibility in choosing solution's type, it is defined as custom type. 

## TagCalculator

`TagCalculator` is a tool that returns an action tag corresponding to agent's energy. It is fully deterministic, which action should agent perform. Agents with high energy should reproduce, because it means that their solution fits well to the problem. Other agents should fight to decide, which of them is better. Agents without energy should die, because their solution is worse than this of competitors.

## Randomizer

This is a general component that publishes a method `RandInt()` that returns a random integer from the range passed as argument. This component is used in many other components like `Envionment` (to obtain random agent with a given tag) or `Agent` (to obtain solution delta between parent and child). Depending on implementations of another components, this component can be used practically everywhere. It is implemented as a singleton.


# Results

First attempt was performed using _IntSolution_ and _LinearFitnessCalculator_ components. As stopper component used _IterationBasedStopper_ and set to 100 iterations.


