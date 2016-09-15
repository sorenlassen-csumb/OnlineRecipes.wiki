# Requirements

The following requirements and brief use cases document the requirements for midpoint milestone functionality described in the [[Project-Proposal]].

Requirements table in the format of Table 2-1 in [Marsic's book](http://www.ece.rutgers.edu/~marsic/books/SE/):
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

Use cases table in the format of Table 2-4 in [Marsic's book](http://www.ece.rutgers.edu/~marsic/books/SE/):
<table>
<tr><th>Actor</th><th>Actor's goal</th><th>Name</th></tr>
<tr><td>Admin</td><td>To enter a new recipe.</td><td>UC-1</td></tr>
<tr><td>User</td><td>To view a recipe with a set of ingredients.</td><td>UC-2</td></tr>
<tr><td>User</td><td>To mark a recipe with a set of ingredients favorite.</td><td>UC-3</td></tr>
<tr><td>User</td><td>To see all favorite recipes.</td><td>UC-4</td></tr>
<tr><td>User</td><td>To view a favorite recipe.</td><td>UC-5</td></tr>
<tr><td>User</td><td>To change a favorite recipe to no longer be favorite.</td><td>UC-6</td></tr>
</table>
