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
  * Route: `/`
  * State: `categories`
  * Components:
    * `CategoryItem`
      * State: `categories[:id]`, `ui`

## Session

*  `SessionFormContainer` + `SessionForm`
  * Route: `/#/`
  * State: `errors.login`

## EventIndex

### EventSearchBox

* `EventSearchBoxContainer` + `EventSearchBox`
  * Route: `/#/`
  * State: `ui`
  * Components:
    * EventSearchItem
    * State: none (will be made with separate ajax)

### UserEvent

* `UserEventContainer` + `UserEvent`
  * Route: `/#/`
  * State: `events`, `users`
  * Components:
    * `UserEventItem`
      * State: `events[:id]`, `users[:id]`, `ui`

**Note:** A section containing all upcoming events will appear when a user is logged in.

### EventList

* `EventListContainer` + `EventList`
  * Route: `/#/`
  * State: `events`
  * Components:
    * `EventIndexItem`
      * State: `events[:id]`, `ui`

## EventItem

* `EventItemsContainer` + `EventItems`
  * Route: `/#/:eventId`
  * State: `events`, `tickets`
  * Components:
    * `EventItemDetail`
      * State: `events[:id]`, `events.tickets[:id]`, `ui`

### Ticket

* `TicketContainer` + `Ticket`
  * State: `tickets`
  * Components:
    * `TicketItem`
      * State: `events.tickets[:id]`, `ui`

## EventSearch

* `EventSearchIndexContainer` + `EventSearchIndex`
  * Route: `/#/browse`
  * State: `ui`
  * Components:
    * EventSearchItem
    * State: none (will be made with separate ajax)

## EventForm

* `EventFormContainer` + `EventForm`
  * Route: `/#/create`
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