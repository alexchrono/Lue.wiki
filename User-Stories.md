# User Stories

## Landing Page
* As an unregistered and unauthorized user when I navigate to the homepage I see a simple signup form as well as a button to login on the top right.
*The navigation menu will display.  we will see the profile dropdown on the right side of this and logo on the left side but no health bar.

## Users

### Sign Up


* as ANY user that is not currently signed in, my first view of the webpage should be the landing page.
 * When I'm on the landing/signup page:
  * I should see both a signup form, and the menu in the top right which upon click gives me ability to login.
  * I would like to be able to signup by entering my desired username, email, and password TWICE for confirmation.
  * I would like the website to log me in upon successful completion of the sign-up form.
  * I would like there to be an easily viewable option to login as demo user beneath the signup form.
  * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). So that I can try again without needing to refill forms I entered valid data into.
   



### Log in
 * As a registered and unauthorized user I would like to be able to enter either my choice of email or username as well as matching password on a clearly laid out form.
  * When I'm on the /login page:
   * I would like for the password to be entered in as asterisks for my privacy, but I would like the option to display it as characters.
   * I would like the website to log me in upon successful completion of the log in form.
   * I would also like there to be an option to log in as demo  user, which will automatically log me in and take me to the homepage and allow me to access the site as a normal user.

  * When I enter invalid data on the login form:
   *I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.


### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
* I can click on a Demo User button to log me in and allow me access as a normal user.So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar's dropdown menu.
* While on any page of the site:
* I can log out of my account and be redirected to the landing page. So that I can easily log out to keep my information secure.

## 1-Habits
### Adding Habits:
* As a logged-in user I want to be able to easily add new habits So that I can track my habits, both good and bad.
* I want to be able to enter a title for the habit on a readily available input field on the home page.   
* If the habit does not meet form validations I want to receive validation errors immediately.
* if the habit meets form validations I should simply be able to hit enter OR a plus sign to the right and add the habit.
* After adding a habit, I want to see just the title of the habit in the HABITS list below.

### Editing Habits:
* as  a logged in user I want to interact with the habits in my list and be able to position them where I like.
* When I mouse over a habit, an ellipsis should appear, and clicking on it should open a dropdown menu with options to edit, move the habit to the top or bottom of the list, or delete it.
* clicking edit habits should open a modal which allows me to update details or delete them as needed.
* The edit habits modal should contain fields for the habit title, notes, positivity/negativity, difficulty, tags, and reset frequency, with appropriate validation and default values as described in my Kanban cards.  there should also be an option to delete the habit.

* Upon closing the edit habits modal, the card itself should show updates and should provide immediate visual feedback on the positivity/negativity of the habit by displaying green or red.  Different icons will display for positive or negative habits.

### Deleting Habits:
* inside of the edit modal there should be an option to delete the habit.
* should I click the delete function inside of the edit modal, a separate modal will open and require verification so I don't accidentally delete a habit.  I should have the option to delete, or cancel.  
* Should I click delete the main page should automatically update to reflect the change and the card is removed from the habit list. 


## 2-daily tasks.
* I want to be able to categorize my daily tasks into three tabs: "Due Today," "Completed for the Day," and "Upcoming."
* When I complete a task I want the option to simply click a checkbox, and I want the task to change color to a dull gray, and I want to receive gold and experience based on the task’s difficulty level.

### Adding Daily tasks:
* As a logged-in user I want to add new daily tasks So that I can keep track of regular activities and habits.
* I want to be able to quickly add a daily task by typing just the title in a designated field and hitting enter OR by clicking a plus sign to the right.  if my input doesn’t meet criteria I should receive validation errors immediately.
* Upon adding a daily task, I want to see it immediately rendered at the top of my list, highlighted in yellow, and pre-filled with the text "Setup a schedule!".

### Editing daily tasks:
* I want to be able to organize my tasks and be able to mark them as complete.

* I want to interact with each daily task using an ellipsis dropdown menu which appears on hover, and provides options to edit, move the task to the top or bottom of the list, or delete it.

* when I click the edit option from the dropdown menu a modal should open.  
* The edit modal should contain fields for title, notes, checklist, difficulty, start date, repeat every schedule, and tags, with appropriate validation.
* any edits should immediately show up in the main page. 
* The modal should also provide an option to delete the daily task, requiring confirmation through another modal.

### Deleting daily tasks:
* I want to be able to delete my tasks easily.  there should be two options to do this.  both from the ellipsis dropdown modal and within the edit modal component itself.
* if I click delete in either place, a confirmation modal pops up inquiring whether I'm sure I want to delete the daily task.  
* If I confirm deletion, the modal should close and my daily task list should update immediately, with the deleted task being gone. 


