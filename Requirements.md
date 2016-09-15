# Requirements

The following requirements and brief use cases document the requirements for midpoint milestone functionality described in the [[Project-Proposal]], in the format needed for homework assignment 3, due 9/19 (CSUMB CST438 Fall 2016).

The requirements table ([Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) Table 2-1, p.71) is a first pass at describing the required functionality (requirements gathering). Add things that were implied or between the lines in the brief description in your project proposal midpoint milestone. Don't spend a lot of time making them super precise. They are intended to be refined by your use cases (requirements analysis). The key guidelines for writing a requirement is that it’s a sentence or two in the format "The system shall ..." (or “should”), is a standalone meaningful unit of functionality (“clarifies one thing”), and can be tested in isolation. [Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) explains stakeholders and requirements on pp.68-71.

| Id   | Prio | Requirement |
| ---- | ---- | ----------- |
| REQ1 | 5    | The system shall maintain a collection of recipes, each with a title, set of ingredients and tags, and preparation instructions. |
| REQ2 | 5 | The system shall allow a new recipe to be entered into its collection. |
| REQ3 | 4 | The system shall allow search by ingredients, taking a set of ingredients as input and displaying the set of recipes whose ingredients include the input set. |
| REQ4 | 3 | The system shall allow login with a Facebook account. |
| REQ5 | 3 | The system shall allow a logged in user to mark a recipe as a favorite. |
| REQ6 | 1 | The system shall allow a logged in user to mark a favorite recipe as no longer favorite. |
| REQ7 | 2 | The system shall always show the user's favorite recipes (e.g. in search results) with some distinguishing visual markup (e.g. a star), provided the user is logged in. |
| REQ8 | 2 | The system shall be able to display the set of a user’s favorite recipes, provided the user is logged in. |
| REQ9 | 3 | The system shall display sets of recipes (e.g. search results, favorites) compactly without all details so that multiple search results are visible on the screen. Each recipe in the set shall be selectable for full-screen view with all details. |

The use cases table ([Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) Table 2-4, p.89) doesn’t need to cover all requirements. Write use cases for functionality with interactions. Use case are not very useful for data-intensive or algorithm-driven functionality, such as databases or translations between data formats. Recall how you wrote use cases in CST338 by reviewing the "Use Case Modeling examples from CST338" posted in iLearn. [Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) explains actors, use cases, and use case diagrams on pp.88-105.

| Actor | Actor's goal | Name |
| ----- | ------------ | ---- |
| Admin | To enter a new recipe. | UC-1 |
| User | To view a recipe with a set of ingredients. | UC-2 |
| User | To mark a recipe with a set of ingredients favorite. | UC-3 |
| User | To see all favorite recipes. | UC-4 |
| User | To view a favorite recipe. | UC-5 |
| User | To change a favorite recipe to no longer be favorite. | UC-6 |

Once you've filled in your requirements and use cases tables, you will find it straightforward to plot the use case diagram and elaborate one of the use cases, given the CST338 examples on iLearn and the many examples in the book.