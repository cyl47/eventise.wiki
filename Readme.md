# Eventise

[Eventise Live](https://eventise.herokuapp.com/)

Eventise is a full-stack web application based on Eventbrite. It is created upon Ruby on Rails backend, PostgreSQL database, and React.js/Flux architecture frontend.

![](http://s3-us-west-1.amazonaws.com/eventise-dev/events/images/000/000/207/original/%E8%9E%A2%E5%B9%95%E6%88%AA%E5%9C%96_2017-12-01_14.28.43.png)

# Features & Implementation

## Event Creation / Update
 
Eventise allows a user to create new events, which can either be a conventional event or an online event without a physical location. In order to maximize a user’s flexibility in revenue management and marketing strategy, Eventise allows the user to create different categories of tickets for the same event, each with a specific quantity and price.

### Event Details
* Allow users to upload image from local machine
* Allow rich text editing for event's description

![](http://g.recordit.co/DFzUsxlpk1.gif)

### Multiple Ticket Option
* Allow adding/removing ticket options

![](http://g.recordit.co/ps3ok8WM5p.gif)
### Technology: `transaction`
Since the form holds all information (event, ticket, category) that has its own table in the database and model in the backend, a `transaction` block is used to ensure the event (and its relatives) will only be created when all the data on all 3 sections are validated.

```javascript
...
Event.transaction do
   @event.save!
   @event.tickets = tickets_params.to_h.values.map do |ticket|
      ticket = Ticket.new(ticket)
   end
   @event.categories = params[:event][:category_names].map do |category_name|
      category = Category.new(name: category_name)
   end
end
...
```
The implementation of _nested attributes_

```javascript
def event_params
   params.require(:event).permit(
   ...
   :organizer_id,
   :organizer,
   address: [],
   category_names: [],
   tickets_attributes: [:id, :name, :price, :quantity, :event_id, :_destroy]
   )
end
```

## Ticket Registration

