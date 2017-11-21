# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

---

## NavBar

* `NavBar`
    * Components:
      * NavItemsContainer + NavItems
        * State: `session`

## Categories

* `CategoriesContainer` + `Categories`
  * State: `categories`
  * Components:
    * `CategoryItem`
      * State: `categories[:id]`, `ui`

## Session

*  `SessionFormContainer` + `SessionForm`
  * State: `errors.login`

## EventIndex

* Route: `/#/`

### EventSearchForm

* `EventSearchFormContainer` + `EventSearchForm`
  * State: `ui`
  * Components:
    * EventSearchItem
    * State: none (will be made with separate ajax)

### UserEvent

* `UserEventContainer` + `UserEvent`
  * State: `events`, `users`
  * Components:
    * `UserEventItem`
      * State: `events[:id]`, `users[:id]`, `ui`

**Note:** A section containing all upcoming events will appear when a user is logged in.

### EventList

* `EventListContainer` + `EventList`
  * State: `events`
  * Components:
    * `EventIndexItem`
      * State: `events[:id]`, `ui`

## EventItem

* `EventItemsContainer` + `EventItems`
  * Route: `/#/events/:eventId/`
  * State: `events`, `tickets`

## Ticket

### TicketList

* `TicketListContainer` + `TicketList`
  * State: `tickets`
  * Components:
    * `TicketItem`
      * State: `events.tickets[:id]`, `ui`

### TicketPurchaseForm

* `TicketFormContainer` + `TicketForm`
  * State: `errors.ticketForm`
  * Routes: `events/:eventId/tickets/:ticketId/`

## EventSearch

* `EventSearchIndexContainer` + `EventSearchIndex`
  * Route: `/#/search/`
  * State: `ui`
  * Components:
    * EventSearchItem
    * State: none (will be made with separate ajax)

## EventForm

* `EventFormContainer` + `EventForm`
  * Route: `/#/events/new/`
  * State: `errors.eventForm`

## UserDashboard

* `UserDashboardContainer` + `UserDashboard`
  * Route: `/#/dashboard/`
  * State: `users`, `events`
  * Components:
    * `UserEventItem`
      * State: `user.events[:id]`, `ui`

* `UserProfileContainer` + `UserProfile`
  * Route: `/#/users/:userId`
  * State: `users`
  * Components:
      * State: `users[:id]`, `ui`