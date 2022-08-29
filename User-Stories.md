# User Stories
## Users

## Sign Up
  * As an unauthorized user, I want to be able to sign up for the website via an intuitive sign-up form
    * While on the ```/signup``` page:
      * I would like to be able to enter my desired account information with ease
      * I would like the app to log me in successfully upon submitting the form
        * To access the app's features and functionality
## Log in
  * As an authorized user, I want to be able to log in to the app via an intuitive log-in form
    * While on the ```/login``` page:
      * I would like to be able to enter my account information with ease
        * So that I can access the app's features and functionality
    * When I log-in with incorrect credentials:
      * I would like the app to inform me of my errors so that I may make corrections
        * So that I may successfully log-in
## Demo User
  * As an unauthorized user, I would like to test the app with a demo login provided by the developer
    * While on the ```/login``` and ```/signup``` pages:
      * I may click a Demo-User button to log me in and give me user functionality
        * So that I may test the features and functionality of the website without providing my personal credentials
## Log Out
  * As a logged-in user, I want to be able to log out easily with an easy-to-find button
    * While on any of the app's pages:
      * I can log out of my account and be redirected to the ```/login``` page
        * So that I may protect my personal information
# Events

## Create Events
  * As a logged in user, I want to be able to create an event
    * While on the ```/new-event``` page:
      * I can fill out a form with event details and submit it
        * So that I can share my event with other users

## View Events
  * As a logged in user, I want to be able to view events created by other users
    * While on the ```/events``` page:
      * I can view the most popular events near me or in a selected area
        * So that I may attend and review events
  * As a logged in user, I want to be able to view my event details or information
    * When on the ```/events/:id``` page:
      * I can view specific information and details about that event

## Update Events 
  * As a logged in user, I want to be able to edit my Events by clicking an edit button on the events detail page.
    * While on the ```/events/:id``` page:
      * I want to be able to edit the details of my event
        * So that I can keep other users up-to-date on event information

## Delete(Cancel) Events
  * As a logged in user, I want to be able to cancel or delete my event easily
    * While on the ```/events/:id``` page:
      * I want to be able to delete or cancel an event
        * To keep other users easily updated on whether an event has a cancellation

# Likes

## Likes
  * As a logged in user, I want to be able to "like" any event that I want to
    * While on the ```/map```, ```/events/:id```, or ```/events``` pages:
      * I can hit the like icon to save an event to my likes.
        * So that I can easily keep track of events I enjoy
  * As a logged in user, I want to be able to remove my like on any event I want to
    * While on the ```/map```, ```/events/:id```, or ```/events``` pages:
      * I can hit the like icon to remove my like from an event
        * So I can easily remove likes if I change how I feel about that event

# Search

## Search
  * As a logged-in user, I want to be able to search for events on the ```/map``` and ```/events``` pages
    * So that I can easily find events near me
  * As a logged-in user, if I click an event I expect it to bring me to the detail page for that event
    * So I may easily find more information and reviews about that event

## Map
  * As a logged-in user, I want to be able to view events on a map near me, or near a location of my choosing
    * So that I may easily find events wherever I want to
      