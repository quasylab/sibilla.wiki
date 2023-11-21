Simulation classes in Sibilla follow a _multi-threading_ approach and are based on [Java Concurrency API](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html). Different _scheduling policies_ are available to execute _simulation tasks_ that can be tailored to fit with the _parallelism_ of the hosting architecture.

A mechanism based on _Factory Methods_ is used to set at the level of Runtime the appropriate [SimulationManager](https://github.com/quasylab/sibilla/blob/master/core/simulator/src/main/java/it/unicam/quasylab/sibilla/core/simulator/SimulationManager.java).

Currently two kinds of implementation are considered:

- [SequentialSimulationManager](https://github.com/quasylab/sibilla/blob/master/core/simulator/src/main/java/it/unicam/quasylab/sibilla/core/simulator/SequentialSimulationManager.java): simulation tasks are executed in the order they are submitted, a task is started only when the previous one has finished.
- [ThreadSimulationManager](https://github.com/quasylab/sibilla/blob/master/core/simulator/src/main/java/it/unicam/quasylab/sibilla/core/simulator/ThreadSimulationManager.java): simulation tasks are executed following a multi-threading approach. Different _scheduling algorithms_ can be used according to the used [ExecutorService](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ExecutorService.html).

In the following the performance of [SEIR Scenario](https://github.com/quasylab/sibilla/wiki/Population-Model) with different parameters and simulation managers are considered. 