# React Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

---

### NavBar

* `NavBar`
    * Components:
      * NavItemsContainer + NavItems
        * State: `session`

**Note:** All other components are rendered inside of `MainPage`

### Events

* `EventIndexContainer` + `EventIndex`
  * Route: `/`
  * State: `events`
  * Components:
    * `EventIndexItem`
      * State: `events[:id], events[`





