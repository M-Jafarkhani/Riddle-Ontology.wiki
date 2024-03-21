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

