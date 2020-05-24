# Welcome to the go-emas wiki!
This project aims in delivering an optimization system that takes benefits from parallelism.

The project was inspired by:
https://github.com/ParaPhraseAGH/erlang-emas. There can be found a general description of the algorithm.

Our implementation is written in Go. To make the system flexible, we divided it into components that can be  easily replaced. This wiki briefly describes each component.

# Environment

This component models an environment that agents can communicate with. `Environment` component initializes the population, calling method from `PopulationFactory`. Next, a loop is started. Each iteration can be divided into three phases:
* Agents tag themselves
* Agents execute their actions
* Stop condition is checked
The environment manages only a general flow and decides, which phase of algorithm should currently be performed. This allows agents to be autonomous and independent. They only communicate with environment to inform about agent's death or birth. They can do this using callbacks (`DeleteFromPopulation`, `AddToPopulation`) they receive from the environment. They can also obtain a random agent from environment, calling `GetAgentByTag`. This callback returns a random agent which is going to perform specified action.