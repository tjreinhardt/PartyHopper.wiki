# Sign-up/Log-in
  * POST ```/sign-up``` to register a new user
  * POST ```/log-in``` to log-in a user

# Events
  * GET ```/api/events``` to get all events
  * POST ```/api/events/new``` to create a new event
  * PUT/PATCH ```/api/events/:id``` to edit an event's details
  * DELETE ```/api/events/:id``` to delete an event

# RSVP
  * GET ```/api/events/rsvps``` to view all active RSVP's
  * PUT/PATCH ```/api/events/:id``` to change RSVP status for an event
  * DELETE ```/api/events/rsvps``` to delete an RSVP

# Reviews
  * GET ```/api/events/:id/reviews``` to get all reviews for an event
  * POST ```/api/events/:id/reviews/new``` to create a review for an event
  * PUT ```/api/events/:id/reviews/:id``` to edit a review for an event
  * DELETE ```/api/events/:id/reviews/:id``` to delete a review for an event  