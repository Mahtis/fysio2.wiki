In this section we describe how the system has been tested.

1. [Backend](#backend)

2. [Frontend](#frontend)

3. [Continuous integration](#continuous-integration)

4. [Acceptance criteria](#acceptance-criteria)

# Backend

Testing of the Rails backend is rather limited, as is the work it is doing. We have `rspecs` to test the database structure – i.e. associations between models. 

We initially thought that that we wouldn't really need to touch much any of the Rails controllers, however this turned out to not be the case. The result is that there is some untested Ruby code in the controllers under `/app/controllers`

# Frontend

Frontend testing has been implemented with [Jest](https://facebook.github.io/jest/) (test runner) and [Enzyme](http://airbnb.io/enzyme/) (test utility for React). 

The component structure of React allows writing quite thorough unit tests for each component. The test files for React components are under `/app/javascript/Components/__tests__`.

Here is the test coverage report for React components:

![Coverage report](https://github.com/Mahtis/fysio2/blob/master/docs/diagrams/coverage.png)

# Continuous integration

When code is pushed to master, tests are run in [Travis Continuous Ingeration](https://travis-ci.org) server. If tests pass, the new version is automatically deployed to Heroku.

# Acceptance criteria

*As a user I can view all the layers in the default view.*

User: Anyone visiting the site.

Goal: To see all the layer related to the default (science) view.

Scenario: User accesses the site and lands the front page where all the layers related to the default (science) view are visible.

*As a user I can view the categories related to a layer.*

User: Anyone visiting the site.

Goal: To see all the categories related to a layer.

Scenario: User clicks a layer and a drop down menu showing all the categories related to the layer opens up.

*As a user I can see publications in the table.*

User: Anyone visiting the site.

Goal: To see publications in the table.

Scenario: User accesses the site and lands the front page that shows all the publications in the table.

*As a user I can search the publications by title.*

User: Anyone visiting the site.

Goal: To search publications by title.

Scenario: User clicks the search box on the top left corner of the site. Typing text filters out the publications that do not have a title matching the text.

*As a user I can see categories related to the publication.*

User:  Anyone visiting the site.

Goal: User can view the categories of a publication.

Scenario: User sees a publication in the table and can view the categories attached to it.

*As a user I can browse publications by selecting a category in a layer.*

User: Anyone visiting the site.

Goal: User can select a category and the page only shows publications related to that category.

Scenario: User clicks on a category button or a line in a dropdown to select the category. The table updates showing only publications related to that category. User deselects the category by clicking it again, and the previously filtered out categories reappear to the table.

*As a user I want to be able to switch between different types of views.*

User: Anyone visiting the site.

Goal: Have different groups of layers in separate views.

Scenario: The user clicks on the name of a view to see other layers of the publications being browsed.

*As a user I can view the publication data related to selected research project.*

User: Anyone visiting the site.

Goal: User can view more detailed information about a publication.

Scenario: User clicks on a publication name to open a model showing more information.

*As a user I want additional info from categories when hovered over.*

User: Anyone visiting the site.

Goal: User can read additional information about categories.

Scenario: User hovers over a category button to view a tooltip containing a description of the category.

*As a user I can log in to my account.*

User: Anyone visiting the site.

Goal: User can log into his/her account.

Scenario: User opens the login tab, enters a username and password, and clicks submit to log in.

Exceptions: If user gives incorrect Gihub or repository credentials, s/he is shown the text “Wrong username/password or GitHub account”.

*As a user I can add new publications the repository.*

User: Registered user.

Goal: To add a new publication to the repository.

Precondition: User is logged in to the system.

Scenario: User clicks on the “Add publication” button to open a modal into which information about a publication is written and submitted.

*As a user I want to have page that details what this application is about.*

User: Anyone visiting the page

Goal: To see a page that explains what the application is about.

Scenario: User clicks the “About” button and is shown a text that describes what the application is for and how it is used.