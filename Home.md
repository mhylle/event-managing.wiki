Welcome to the Eventastic wiki!

The Eventastic system is an event managing system. The idea is to enable people to create events and allow other people to sign up for those events.

Features:

* User management:[Usermanagement](User-management)
 * Basic CRUD functionality
 * Membership of a society/club
 * Difference of payment depending on membership of a society/club
 * Active/Inactive state
 * Users can be part of different groups
 *  Send mail to users
* Event management:[Eventmanagement](Event-management)
 * There are 2 types of an event. Events that user sign up for and events that are by invitation.
 * Set a maximum amount of attendees for an event.
 * Queue system for when an event has reached the maximum attendees.
 * Only make an event available to a specific group.
 * Visibility of events
    * Public.
    * By Invitation.
    * Hidden to uninvited.
 * Location of event.
 * Activities for an event.
    * Location of activity.
    * Activity pricing.
 * Send mail to users attending an event.
 * Send mail to users not attending an event.
 * Adding events to a users calendar.
 * Customized questions for an event (are you a vegetarian, how many children, etc.).

The system is based on the MEAN (MongoDb, Express, AngularJS, NodeJS) stack.