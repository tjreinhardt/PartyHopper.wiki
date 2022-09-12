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
    * While on the ```/events/new``` page:
      * I can fill out a form with event details and submit it
        * So that I can share my event with other users

## View Events
  * As a logged in user, I want to be able to view events created by other users
    * While on the ```/events``` page:
      * I can view all events created by other users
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

# Reviews

## Create Review
  * As a logged-in user that has successfully checked-in to an event, I want to be able to review an event that I am checked-into
    * On the ```/events/:id``` page:
      * I want to be able to click a button to check into an event
        * So that I may review that event

## View Reviews
  * As a logged-in user I want to be able to see the rating/reviews for an event
    * On the ```/map```, ```/events``` and ```/events/:id``` pages:
      * I want to be able to view ratings and reviews for an event cleanly laid-out for me
        * So that I may determine whether I want to attend that event

## Update Review
  * As a logged-in user I want to be able to update my review of an event
    * On the ```/events/:id``` page:
      * I want to be able to click a button to edit my review of the event
        * So that I may adjust my rating/review for an event

## Delete Review
  * As a logged-in user I want to be able to delete my review for an event
    * On the ```/events/:id``` page:
      * I may click a button to delete my review for an event
        * So that I may remove a review if I choose to

# RSVP (Phase 2)

## RSVP
  * As a logged in user, I want to be able to "RSVP" to any event that I want to
    * While on the ```/map```, ```/events/:id```, or ```/events``` pages:
      * I can select an RSVP option and save an event to my profile.
        * So that I can easily keep track of events I want to attend, plan to attend, or have attended
  * As a logged in user, I want to be able to change my RSVP status on an event
    * While on the ```/map```, ```/events/:id```, or ```/events``` pages:
      * I can select the RSVP option and change my RSVP status for an event
        * So I can easily change my RSVP status to fit my needs
  * As a logged in user, I want to be able to remove my RSVP status on an event
    * While on the ```/map```, ```/events/:id```, or ```/events``` pages:
      * I can select the RSVP option and remove my RSVP from an event
        * So I can easily change my mind about attending that event

# Map (Phase 2)

## Map
  * As a logged-in user, I want to be able to find and view events on a map, either near me or near a location of my choosing
    * On the ```/map``` page, I may use different filters or search queries to search for events
      * So that I may easily narrow my search to find events with my preferences
  * As a logged-in user, I want to be able to check-in to an event or RSVP to attend an event with an easy to find button
    * On the ```/map```, ```/events``` and ```/events/:id``` pages:
      * I want to be able to use a dropdown menu and change my attendance status of an event
        * So that I may change my mind about an event I am attending



      