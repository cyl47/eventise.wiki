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
        current_user_saves: false,
        tickets: [2, 3, 4]
        categories: [1]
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
        current_user_saves: true,
        tickets: [5],
        categories: [2, 3]
      }
    },
    tickets: {
      2: {
        id: 2,
        name: "12/24 Fri Gen Adult (13+)",
        description: "Adult General Admission",
        price: 30,
        quantity: 100,
        event_id: 1
      },
      3: {
        id: 3,
        name: "12/24 Fri Gen Adult (5-12)",
        description: "Child General Admission",
        price: 15,
        quantity: 100,
        event_id: 1
      },
      4: {
        id: 4,
        name: "12/24 Fri Gen Elderly (13+)",
        description: "Elderly General Admission",
        price: 20,
        quantity: 100,
        event_id: 1
      },
    categories: {
      1: {
        id: 1,
        name: "Music"
      },
      2: {
        id: 2,
        name: "Art"
      },
      3: {
        id: 3,
        name: "Classes"
      },
    users: {
      11: {
        id: 11,
        email: "jsmith@gmail.com",
        firstname: "John",
        lastname: "Smith",
        saved_events: [1, 2],
        orders: [100, 102]
      }
      23: {
        id: 23,
        email: "liddylaura@hotmail.com",
        firstname: "Liddy",
        lastname: "Laura",
        saved_events: [2],
        orders: []
      },
      25: {
        id: 25,
        email: "willsin89@today.io",
        firstname: "Will",
        lastname: "Smith",
        saved_events: [],
        orders: [201, 392, 458]
      }
    }
    orders: {
      1: {
        id: 102,
        purchaser_id: 11,
        ticket_id: 2,
        quantity: 3,
        event_id: 1
      },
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
    currentUser: {
       id: 57,
       email: "lche@abc.com",
       firstname: "Lily"
    }
  }
}
```