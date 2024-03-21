In this repo, we are going to solve a riddle by creating an ontology first, and then start reasoning about it. The riddle was part of an assignment for the Knowledge Graph course at the University of Stuttgart, Germany. The riddle is as follows:

There are four houses in a row in front of the sea, namely houses **a**, **b**, **c**, and **d**, and the order of houses are relevant. Who lives in house **a** is a neighbor of who lives in house **b**, and who lives in house **b** is a neighbor of who lives in house **a** and who lives in house **c**, but who lives in house **a** is not neighbor of who lives in house **c** nor who lives in house **d**. Houses are in a line, from left to right. For example, we say that house **a** is on the left of house **b**, and house **b** is on the right of house **a**. In each house lives a single person, namely **Alice**, **Bob**, **Carol**, and **Denis**. We don’t know who lives in each house. Each person likes a single type of fruit, that is different from the fruits other people. Possible types of fruit are **apple**, **banana**, **pear**, and **kiwi**. Each house has a different color. Possible colors are **red**, **blue**, **yellow**, and **green**.

We have some assertions to limit the possible answers, these assertions include:
1. The **yellow** house is either **b** or **c**
2. Who lives in the **red** house likes **apples**.
3. Who lives in the **blue** house likes **bananas**.
4. Who lives in the **blue** house is a neighbor of who likes **kiwis**.
5. Who likes **kiwis** lives on the left of who likes **apples**.
6. Who likes **pears** lives on the left of who likes **bananas**.
7. **Alice** likes **pears**.
8. **Bob** and **Denis** do not like **kiwis**.
9. **Denis** does not like **apples**.

To solve this riddle, we first need to define our ABox (Assertions Box) and TBox (Terminological Box). The TBox describes concept hierarchies, and for our riddle, the TBox could be as follows:

![Class definitions and hierarchies](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Axioms-1.png) 

Classes have normal text styles, while individuals are in bold and object properties (relations) are in italic.

Next, we have to define the exact semantics for our newly defined object properties. This means that we have to restrict how many individuals belong in each relation. In an Ontology, this is called object characteristics. Some object properties should be **Functional** and Inverse Functional, for example, _likes_, _hasColor_ and _livesIn_. These characteristics ensures injective function property (one-to-one). We have to define two different property to model neighbourhood, namely _leftNeighbor_ and _rightNeighbor_. These new properties could be defined via Description Logic as: 

![Object Properties](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Axioms-2.png)

Now we are done with defining our TBox. Axioms in TBox usually does not change over time, and this is one way to find which axioms belong to which box. Now let's create our ABox, where assertions about the riddle fits there. Let's start with assertions regarding houses.

![Assertions on Houses](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Axioms-3.png)

Now we continue with assertions about each person:

![Assertions on Persons](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Axioms-4.png)

And also assertions about each fruit could be as:

![Assertions on Fruits](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Axioms-5.png)

And finally our assertions about colors are:

![Assertions on Colors](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Axioms-6.png)

We have to also include the fact that all these individuals are different from each other:

![Different Individuals](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Axioms-7.png)

Now we are done with our Ontology, all we need now is an Ontology editor to insert define this ontology and check that our model does not have any inconsistencies. We use [Protégé](https://protege.stanford.edu/), as a powerful Ontology editor that is developed by the Stanford University. The full ontology file could be downloaded [here](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Ontology/Riddle.rdf) in rdf format. We can upload this file onto Protégé, and select a reasoner to check for inconsistencies. Some reasoners do not support inverse roles or cardinalities, as we used in our ontology. HermiT could be our choice, and by selecting and starting it, we see that no inconsistency   found, and interestingly, some inferred axioms could be seen as the result. By exploring some individuals, we notice some inferences on them, which is indicated by yellow background. For example, for house **a** we can notice that our reasoner inferred that it should be in green color:

![Inference on House a](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-1.png)

You can see other inferences on some individuals in the following:

![Inference on Alice](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-2.png)

So we conclude that **Alice** lives in house **a**.

![Inference on House b](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-3.png)

So we conclude that house **b** has **blue** color.

![Inference on Bob](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-4.png)

So we conclude that **Bob** likes **apple** and lives in **d**.

![Inference on House c](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-5.png)

So we conclude that house **c** has **yellow** color.

![Inference on Carol](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-6.png)

So we conclude that **Carol** likes **kiwi** and lives in house **c**.

![Inference on House d](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-7.png)

So we conclude that house **d** has **red** color.

![Inference on Denis](https://github.com/M-Jafarkhani/Riddle-Ontology/blob/main/Images/Infer-8.png)

And finally, we conclude that **Denis** lives in house **b** and our riddle is solved.