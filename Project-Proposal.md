# Project Proposal

Summary: Online recipe repository where users can search for recipes of interest.

## Functionality

* There is an online repository of recipes that users can access through search:
    * Ingredient and tag search by up to 3 ingredients that the recipe should contain, e.g. "Tomato", "Garlic", "Butter", and up to 3 tags, e.g. "Indian", "vegetarian". The search results would contain those recipes which have all specified ingredients in their Ingredients section and are tagged by all the specified tags.
    * Keyword search, e.g. "chocolate cake" will yield recipes containing the words chocolate and cake.
* User based features and customization
    * The user will be able to login to the website with their Facebook account.
    * Once logged in, the user can access new features 
        * Users can mark recipes as favorites
        * Users will be shown a custom notes section next to a recipe, e.g. the user may add a note for future reference such as "turned out too sweet, reduce sugar to 1/3 cup". 
    * Once logged in, user specific data is shown
        * Favorite tag marked by the specific user is shown
        * Custom note if any is displayed (and can be modified)
        * Search results will bubble up favorites and custom note recipes to the top

Risks: Unless we find an online source of recipes we can ingest, it will be difficult to enter a sufficient number of recipes for a compelling demonstration of the system.

## Technical scope

* Java REST server
    * The server will be written in Java and will have a REST API implemented with JAX-RS.
* AWS Elastic Beanstalk 
    * The server will be hosted through Amazon Web Services, using Elastic Beanstalk Tomcat for ease of deployment and management.
* Database
    * Data storage will be in the NoSQL DynamoDB that plays well within the AWS cloud. Tables for recipes and user data (exact schema TBD) will be stored here.
* Search
    * DynamoDB queries for simple search by ingredient and tags,
    * [Amazon CloudSearch](https://aws.amazon.com/cloudsearch/) for keyword search.
* Web client
    * A web client will be implemented with jQuery/HTML/CSS.
* (Stretch) Android client
* User Login
    * [Facebook Login API](https://developers.facebook.com/products/login) will be used for user login and user level information will be stored in DynamoDB keyed by Facebook user id.

Risks: Integration with Amazon CloudSearch may be too difficult or time consuming to complete within the project timeline.

## Midpoint milestone goals (10/27)

1. End to end system and interactions are built and the application is deployed using AWS Elastic Beanstalk
2. DynamoDB tables for recipes and users are set up.
    1. The recipe table is populated with at least 10 different recipes.
    2. The user table is populated with at least 2 users.
    3. The user table records favorite recipes for the users and user notes.
    4. Information stored in the user table is demonstrated by raw DynamoDB queries.
3. User interaction is implemented with a focus on functionality (missing style/polish etc).
4. Search by ingredients and tags is implemented: query ingredients and tags can be entered, search retrieves correct results from all recipes in the DynamoDB table, and search results are diplayed in the UI.
5. Login implemented using Facebook Login API and is demonstrated by displaying the user's name when logged in.

If project runs behind schedule, per-user storage will only include favorite recipes.

If project runs ahead of schedule, logged-in use page customization will be moved forward from the final project goals below.

## Final project goals (12/5)

On top of the midpoint milestone goals:

1. Keyword search is implemented and retrieves correct results from all recipes in the database.
2. Logged-in user page customization is fully implemented
    1. Favorite tag marked by the specific user is shown.
    2. Custom notes can be entered, are displayed, and can be modified.
    3. (Stretch) Personalized search ranking: favorite recipes and recipes with custom notes will appear at the top of the search results
3. Look and feel of the UI is improved and polished to make it demo-ready 
4. More recipes are ingested into the database (manually or through a script) so that a richer set of interactions can be demonstrated.
5. (Stretch) Android Mobile client is implemented.

If project runs behind schedule, custom notes and keyword search will be cut.

If project runs ahead of schedule, personalized search ranking and Android client will be implemented.
