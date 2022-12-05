Sibilla provides a module that simplifies the specification of population models. 

A [Population Model](https://www.sciencedirect.com/science/article/pii/S0166531613000023?via%3Dihub) consists of a set of agents belonging to a given set of _species_. A system evolves by means of _reaction rules_ describing how the number of elements of the different species changes. Rules are applied with a _rate_, which is a positive _real value_, that depends on the number of agents in the different species. The stochastic process associated with a PM specification is a _Continuous Time Markov Chain_. Those models have been widely used to model different kinds of systems in different application domains ranging from ecology and epidemics to cyber-physical systems.

***

# Examples

In this section, we can find different examples that shows how Population Model specifications works.

The available case studies are:
* _[SEIR](https://github.com/quasylab/sibilla/wiki/Population-Model#seir)_: a model based on infections and transmission.
* _[Repressilator](https://github.com/quasylab/sibilla/wiki/Population-Model#repressilator)_: a network of three genes that repress between each other.
* _[Predator-Prey](https://github.com/quasylab/sibilla/wiki/Population-Model#predator-prey)_: a scenario where prey have to run away from predators.

## SEIR 

We consider a classical epidemic example: the _SEIR Model_. The goal of the model is to represent the spread of an infection disease. The model consists of four species (or compartments).

The species _S_ stands for susceptible, _E_ for exposed, _I_ for infected and finally _R_ for recovered.

In this model, a susceptible individual, when it meets an infected one, becomes exposed. Then it will become infected and at the end, after a certain rate, will recover from the illness.

The example is available at [the following link](https://colab.research.google.com/drive/12dahL97HbtxPltdEqw1Fu2yRjQcYHqZa?usp=sharing)

## Repressilator

A _Repressilator_ is a structure, artificial or natural, that regulates itself through a feedback loop with at least three genes. Each gene is tasked to repress one of the others, in a "rock-paper-scissors" mechanism.

The model has been initially described in ["A synthetic oscillatory network of transcriptional regulators"](https://www.nature.com/articles/35002125).

In our specification, six species are declared: three are different _mRNA_ segments, while the other three are the protein produced by each segment. To better represent transitions, a specific species, named "VOID", is used to define the rules related to degradation, translations and transcription of mRNA segments and proteins.

The example is available at [the following link](https://colab.research.google.com/drive/1duZfl6Cbyw0a_laZKMMspdgrWRTGYivh?usp=sharing).

## Predator-Prey

Typical _predator-prey_ behaviour considers death and birth of both of the species, like [Lotka-Volterra one](https://www.jstor.org/stable/2096748#metadata_info_tab_contents). In our model, we focus on the movement inside a grid of both.

In the considered model we have two kinds of populations: wolves (_W_) and sheep (_S_). Each of this element is indexed with its position in the grid.

In the model we have two kinds of rules. The first modelling agent movements, the latter describing their interaction (a wolf eats a sheep).

The rules for the movement describe the fact that sheep will try to go in less dangerous cells, that are the ones with a smaller number of wolves, while wolves will tend to move to cells with a larger number of sheep. 

The example is available at [the following link](https://colab.research.google.com/drive/1i29BB4IOX1S2rTu2R8ov-_Cb4RSC2mHt?usp=sharing).