Welcome to the cloudlus wiki!

A few quickstart guides for setting up the cloudlus remote execution
environment, running jobs, and performing optimization are provided:

* [[Setting up and using remote execution|RemoteExecutionExample]]
* [[A simple optimization example|Simple-Optimization-Example]]
* [[A disruption hedging optimization|Disruption-Example]]
* [[Using optimization with remote execution|RemoteOptimizationExample]]

Remote Execution Documentation
-------------------------------

* Overview
* Setting up a job server and workers
* Submitting and managing jobs
* REST API
* Web dashboard

Optimization Documentation
---------------------------

The optimization tools provided are an external wrapper around Cyclus.  The
optimizer will run and measure the output of several different Cyclus
simulations eventually converging toward "good" simulation input parameters as
defined by a user-selected objective.  The tooling is currently designed to
operate on deployment schedules.  That is, the optimizer searches for good
facility deployment strategies - i.e. how many of each facility type to deploy
at each time step through the entire simulation.  There are a few pre-coded
objective functions and optimization modes built into the tooling; new ones
can be added relatively easily (although it does require writing some code).

The pages listed below detail how to specify/setup an optimization scenario,
do optimization runs, understand results and modify/customize the optimization
tooling.

* [[Scenario specification|Scenario-Specification|]]
* [[Running optimizations|Running-Optimizations]]
* [[Analyzing results|Analyzing-Results]]
* [[Adding custom objectives|Custom-Objectives]]
* [[Adding custom optimization modes|Custom-Optimization-Modes]]
* [[Hacking custom variables|Hacking-Custom-Variables]]

