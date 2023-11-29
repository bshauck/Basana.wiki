# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
   * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form.
   * So I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
   * So that I can try again without needing to refill fields I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to login to the website via a login form.
* When I'm on the /login page:
  * I would like to be able to enter my email and password on a clearly laid-out form.
  * I would like the website to log me in upon successful completion of the login form.
  * So that I can seamlessly access the site's functionality
* When I enter invalid data on the login form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill fields I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
  * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to a page displaying the application name and a way to log in again or sign up.
  * So that I can easily log out to keep my information secure.

# Workspaces

## Create Workspaces

As a freshly signed-up, I want the system to create first 'My workspace' for me, so I may immediately create a Project.
As a logged-in user, I want to be able to create additional Workspaces.
When I'm on the /workspaces page:
I should be able to click on the "create comment" button.
I can write and submit a new comment on a Workspace.
So that I can share my Workspaces with my friends about that Workspace.

## Viewing Workspaces

As a logged in or logged out user, I want to be able to view a selection of the most recent Workspaces on a Workspace.
When I'm on the /workspaces page:
I can view the ten most recently posted Workspaces.
So that I can read and interact with the thoughts and memes of my friends.

## Updating Workspaces

As a logged-in user, I want to be able to edit my Workspaces by clicking an Edit button associated with the Workspace.
When I'm on the /workspaces/:id, or /users/:id/workspaces pages:
I can click "Edit" to make permanent changes to Workspaces that I have posted.
So that I can fix any errors I make in my Workspaces.

## Deleting Workspaces

As a logged-in user, I want to be able to delete my workspaces by clicking a Delete button associated with the Workspace.
When I'm on the /workspaces/:id, or /users/:id/workspaces pages:
I can click "Delete" to permanently delete a Comment I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.


# Projects

## Create Projects

* As a logged-in user, I want to be able to create new Projects.
* When I'm on the /projects/new page:
   * I can create a new Project, give it a name, and mark it either public or private.
   * So I can create a new division of tasks to accomplish some goal.

## Viewing Projects

* As a logged-in user, I want to be able to view the Projects I am part of.
* As a logged-in user, I also want to be able to view the public Projects I am not part of.
* When I'm on the /projects page:
* I can view all Projects I have access to.
  * FUTURE: and choose how to filter what is shown: by public/private, by complete/incomplete, by public Project owner.
* So that I can read and interact with the thoughts and memes of my friends.

When I'm on the /Projects/:id page:
I can view the content of the Project, as well as the associated FauxWorkspaces and FauxLikes.
So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the FauxWorkspaces.

## Updating Projects

As a logged-in user, I want to be able to edit my Projects by clicking an Edit button associated with the Project anywhere that Project appears.
When I'm on the /Projects, /Projects/:id, or /users/:id/Projects pages:
I can click "Edit" to make permanent changes to Projects I have posted.
So that I can fix any errors I make in my Projects.

## Deleting Projects

As a logged-in user, I want to be able to delete my Projects by clicking a Delete button associated with the Project anywhere that Project appears.
When I'm on the /Projects, /Projects/:id, or /users/:id/Projects pages:
I can click "Delete" to permanently delete a Project I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.

# Project Sections

## Create Sections

## Read Sections

## Update Sections

## Delete Sections

# Tasks

## Create Tasks

## Read Tasks

## Update Tasks

## Delete Tasks
