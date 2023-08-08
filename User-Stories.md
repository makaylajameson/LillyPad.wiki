# User Stories 

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the /signup page:
     * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
     * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.    
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials or create a new project from scratch.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the public landing page with prompts to log back in.
      * So that I can easily log out to keep my information secure.

## Boards

### Create a Board
* As a logged in user, I want to be able to post new boards to organize projects.
  * When I'm on the /new-board page:
    * I can create a new board with a descriptive title and colorful background.
    * I can add existing users to collaborate on the new board.
      * So that I can create project management tasks.

### Viewing Boards

* As a logged in user, I want to be able to view the boards I own.
  * When I'm on the /boards/current page:
    * I can see a list of projects that I have created.
      * So that I can easily navigate between various projects that I am working on.

* As a logged in user, I want to be able to view a specific project and its associated task cards.
  * When I'm on the /boards/:id page:
    * I can view the content of the project board, as well as the associated cards and lists.
      * So that I can read and interact with the cards and lists affiliated with the project.

### Updating Boards

* As a logged in user, I want to be able to edit boards that I own by clicking an Edit button associated with the board in my list of existing project boards.
  * When I'm on the /boards/current page:
    * I can click "Edit" to make permanent changes to boards I have created.
      * So that I can fix any errors I make in my boards.

### Deleting Boards

* As a logged in user, I want to be able to delete boards by clicking a Delete button associated with the board in my list of existing project boards.
  * When I'm on the /new-card page:
    * I can click "Delete" to permanently delete a board I have posted, which will also remove all of the associated lists and cards.
      * So that when I am finished with a project, its board can be removed from my list of current project boards.

## Cards

### Create a Card
* As a logged in user, I want to be able to post new cards to boards that I am working in.
  * When I'm on the /card/:id page:
    * I can create a new card with a title, description, and due date in a form that appears in a modal.
      * So that I can participate in detailing out project management tasks for my projects.

### Viewing Cards

* As a logged in user, I want to be able to view the task cards related to projects that I am working in.
  * When I'm on the /boards/:id page:
    * I can see all of the project's cards, which only include the cover image and title. The cards can be clicked to see more detail at the /cards/:id page.
  * When I'm on the /cards/:id page:
    * I can see the card's description, due date, and associated comments appear in a modal.
      * So that I can easily see what tasks are related to my project and what my coworkers have said about it.

### Updating Cards

* As a logged in user, I want to be able to edit task cards for projects I am a part of by clicking an Edit button associated with the card.
  * When I'm on the /cards/:id page:
    * I can click "Edit" in the top right corner of the card to make permanent changes to that card.
      * So that I can update cards with any errors or with new details.

### Deleting Cards
* As a logged in user, I want to be able to delete cards by clicking a Delete button associated with the card.
  * When I'm on the /cards/:id page:
    * I can click "Delete" to permanently delete a card that is in a project I own or am collaborating on and remove its associated comments.
      * So that if a task is no longer needed for the project, it can be easily removed.
