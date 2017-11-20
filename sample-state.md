# Sample State

```javascript
{
  entities: {
    events: {
      1: {
        id: 1,
        title: "The Great Dickens Christmas Fair",
        description: "Visit London - at the historic Cow Palace Exhibition Halls! Enter the winding lanes of Victorian London and immerse yourself in a world of music halls...",
        location: ["The Cow Palace", "Lower Exhibition Halls", "2600 Geneva Ave", "Daly City, CA 94014"],
        lat: 37.7758,
        lng: -122.435,
        image_url: "https://cdn.pixabay.com/photo/2017/11/25/14/56/events-204842_960_720.jpg",
        organizer_id: 11,
        event_date: ["2017-12-23 00:00:00", "2017-12-24 00:00:00"],
        // current_user_saves allows us to know whether to post or delete a user's bookmark of the event!
        current_user_saves: false
      },
      2: {
        id: 2,
        title: "Beginning Watercolor: Painting a Winter Scene",
        description: "In this energetic class, you'll learn basic watercolor techniques like layering, color mixing, blending and even the common mistakes people make in watercolor.",
        location: ["Palm House", "2032 Union Street", "San Francisco, CA 94123"],
        lat: 37.7758,
        lng: -122.435,
        image_url: "https://cdn.pixabay.com/photo/2017/11/05/23/19/events-229107_542_806.jpg",
        organizer_id: 23,
        event_date: ["2017-11-24 00:00:00", "2017-11-25 00:00:00"],
        current_user_saves: true
      }
    },
    users: {
      11: {
        id: 11,
        email: "jsmith@gmail.com",
        firstname: "John",
        lastname: "Smith"
      }
      23: {
        id: 23,
        email: "liddylaura@hotmail.com",
        firstname: "Liddy",
        lastname: "Laura"
      },
      25: {
        id: 25,
        email: "willsin89@today.io",
        firstname: "Will",
        lastname: "Smith"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Event title cannot be blank"],
  },
  session: {
    id: 57,
    email: "lcheung@abc.com",
    firstname: "Liddy"
  }
}
```