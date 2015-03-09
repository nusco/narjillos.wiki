### The Less-than-Holy Grail

Every science has a dream. Physicists want the Grand Unified Theory; computer scientists want Artificial Intelligence; and [_in silico_](http://en.wikipedia.org/wiki/In_silico) biologists want [**Open-Ended Evolution**](http://www.academia.edu/1875821/Exploring_the_Concept_of_Open-Ended_Evolution).

In Open-Ended Evolution, simulated creatures evolve indefinitely, becoming ever more interesting and complex–just like they do in the real world. Unfortunately, any creature only becomes as complex as it needs to be in its ecosystem. Nature is parsimonious: why evolve something complex when your ecosystem doesn't reward you for that? The real world is very complex, but simulated ecosystem generally aren't. That's why artificial creatures get complex up to a point, and then happily stay there.

In Narjillos, I'm not even aiming for the holy grail of Open-Ended Evolution. I'll be happy if I reach a simpler goal: the creatures become interesting enough that I go "wow". The current program falls short of my (not overly high) "wow" threshold. It can evolve good snake-like or bipedal swimmers, but they don't get any more interesting than that.

To get ever more complex creatures, I need to make the system ever more complex, which means more and more simulation code. Not good. The alternative, as ever, is to look at nature.

### Getting to Arms Races

Why do creatures in nature become increasingly complex? They do because they're living in an increasingly complex ecosystem–one made up of other creatures. This triggers something called an **Evolutionary Arms Race**: creatures become more complex and specialized by competing with other creatures, who are becoming more complex themselves.

There are two kinds of arms races. In a **Symmetrical Arms Race**, the creatures compete with other creatures of the same species, like the pines in a forest growing higher than their neighbors to catch some extra sunlight. In an [**Asymmetrical Arms Race**](http://en.wikipedia.org/wiki/Evolutionary_arms_race), two or more different species compete with each other–like cheetas and gazelles.

Narjillos already do symmetrical arms races: snake-like swimmers tend to become longer and thinner to beat their peers to the food. This fratricide arms race is the force that shapes the creatures' current bodies. The hard problem is getting an Asymmetrical Arms Race, which could result in more interesting, very specialized creatures that have that "wow" effect.

To get an inter-species arms race, I need two things.

1. I almost certainly need **Complex Interactions** between the creatures, because they can't compete in asymmetrical ways if they don't interact. Right now, all they do is steal food from each other. That doesn't cut it–you won't make me go "wow" by getting to the food one second earlier. So, Complex Interactions come early in my to-do list.
2. Oh, and I also need to have species. Doh! As it turns out, that's its own challenge.

### Getting to Speciation

"Species" are (to simplify my biology) pools of genomes where each genome is similar to others in its pool, and different from genomes in other pools. When different species evolve out of a shared ancestor, that process is called [**Speciation**](http://en.wikipedia.org/wiki/Speciation). Guess what–Speciation is a hairy problem in Artificial Life. Most systems (including the current version of Narjillos) quickly converge on a single species. This dominating species takes over the world and drives everyone else to a quick extinction. So, how do simulations get those species to diverge?

Many simulations encourage [**Allopatric Speciation**](http://en.wikipedia.org/wiki/Allopatric_speciation): essentially, you build a wall in the world, and watch different species evolve on the two sides of the wall. But remember, my ultimate goal is an Asymmetric Arms Race. For that to happen, I need Complex Interactions, so I probably need the separate species to come back together at some point and interact the hell out of each other. But here is a problem: in the current simulation, the newly reunited species probably won't stay separate. Instead, one of them will take over the other, and soon we'll be back where we started, stuck with a single species. So I need something better than Allopatric Speciation–I need species to diverge and stay distinct while sharing the same geographic environment. That's called [**Sympatric Speciation**](http://en.wikipedia.org/wiki/Sympatric_speciation).

Now, that's where it gets interesting. [It seems](https://mitpress.mit.edu/sites/default/files/titles/content/alife13/978-0-262-31050-5-ch020.pdf) that you can get long-term Sympatric Specialition _in silico_ if you have two things: [**Assortative Mating**](http://en.wikipedia.org/wiki/Sexual_reproduction) and an environment that supports [**Ecological Niches**](http://en.wikipedia.org/wiki/Ecological_niche). To get Assortative Mating, you also need [**Sexual Reproduction**](http://en.wikipedia.org/wiki/Sexual_reproduction).

Currently, Narjillos doesn't have Ecological Niches: all creatures make their living the same way, by swimming to food. To get Niches, I need to have more complex and flexible models for the creature's bodies, and once again I need Complex Interactions–for example, creatures eating each other. I might also need a [**Self-Regulating Ecosystem**](http://en.wikipedia.org/wiki/Gaia_hypothesis) of some kind, even if I don't know yet which shape that would take. Otherwise, one dominant species can still cover all the Ecological Niches by itself.

Another challenge is that Narjillos doesn't even have Sexual Reproduction yet. If I want Assortative Mating, then Sexual Reproduction is the only way through. So, I need to add both items to the Grand Plan. And here it is.

### The Grand Plan

Here are the goals of Narjillos:

1. A _Self-Regulating Ecosystem_, and then _Ecological Niches_.
2. _Sexual Reproduction_, and then _Assortative Mating_.
3. _Complex Interactions_ between the creatures.

_1_ and _2_ should result in _Speciation_. Speciation plus _3_ might get the final prize: an _Asymmetric Arms Race_.

(All that being said, this is just a plan. It will probably change as I groom, pivot, or abandon this project. The real, short-term goal of Narjillos is to have fun. It served me well so far.)