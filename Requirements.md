# Requirements

The following requirements and brief use cases document the requirements for midpoint milestone functionality described in the [[Project-Proposal]], in the format needed for homework assignment 3, due 9/19 (CSUMB CST438 Fall 2016).

The requirements table ([Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) Table 2-1, p.71) is a first pass at describing the required functionality (requirements gathering). Add things that were implied or between the lines in the brief description in your project proposal midpoint milestone. Don't spend a lot of time making them super precise. They are intended to be refined by your use cases (requirements analysis). The key guidelines for writing a requirement is that it’s a sentence or two in the format "The system shall ..." (or “should”), is a standalone meaningful unit of functionality (“clarifies one thing”), and can be tested in isolation. [Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) explains stakeholders and requirements on pp.68-71.
<table>
<tr><th>Id</th><th>Prio</th><th>Requirement</th></tr>
<tr><td>REQ1</td><td>5</td><td>The system shall maintain a collection of recipes, each with a title, set of ingredients and tags, and preparation instructions.</td></tr>
<tr><td>REQ2</td><td>5</td><td>The system shall allow a new recipe to be entered into its collection.</td></tr>
<tr><td>REQ3</td><td>4</td><td>The system shall allow search by ingredients, taking a set of ingredients as input and displaying the set of recipes whose ingredients include the input set.</td></tr>
<tr><td>REQ4</td><td>3</td><td>The system shall allow login with a Facebook account.</td></tr>
<tr><td>REQ5</td><td>3</td><td>The system shall allow a logged in user to mark a recipe as a favorite.</td></tr>
<tr><td>REQ6</td><td>1</td><td>The system shall allow a logged in user to mark a favorite recipe as no longer favorite.</td></tr>
<tr><td>REQ7</td><td>2</td><td>The system shall always show the user's favorite recipes (e.g. in search results) with some distinguishing visual markup (e.g. a star), provided the user is logged in.</td></tr>
<tr><td>REQ8</td><td>2</td><td>The system shall be able to display the set of a user’s favorite recipes, provided the user is logged in.</td></tr>
<tr><td>REQ9</td><td>3</td><td>The system shall display sets of recipes (e.g. search results, favorites) compactly without all details so that multiple search results are visible on the screen. Each recipe in the set shall be selectable for full-screen view with all details.</td></tr>
</table>

The use cases table ([Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) Table 2-4, p.89) doesn’t need to cover all requirements. Write use cases for functionality with interactions. Use case are not very useful for data-intensive or algorithm-driven functionality, such as databases or translations between data formats. Recall how you wrote use cases in CST338 by reviewing the "Use Case Modeling examples from CST338" posted in iLearn. [Marsic](http://www.ece.rutgers.edu/~marsic/books/SE/) explains actors, use cases, and use case diagrams on pp.88-105.
<table>
<tr><th>Actor</th><th>Actor's goal</th><th>Name</th></tr>
<tr><td>Admin</td><td>To enter a new recipe.</td><td>UC-1</td></tr>
<tr><td>User</td><td>To view a recipe with a set of ingredients.</td><td>UC-2</td></tr>
<tr><td>User</td><td>To mark a recipe with a set of ingredients favorite.</td><td>UC-3</td></tr>
<tr><td>User</td><td>To see all favorite recipes.</td><td>UC-4</td></tr>
<tr><td>User</td><td>To view a favorite recipe.</td><td>UC-5</td></tr>
<tr><td>User</td><td>To change a favorite recipe to no longer be favorite.</td><td>UC-6</td></tr>
</table>

Once you've filled in your requirements and use cases tables, you will find it straightforward to plot the use case diagram and elaborate one of the use cases, given the CST338 examples on iLearn and the many examples in the book.