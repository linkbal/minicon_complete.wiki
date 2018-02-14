In the previous section, we worked on an admin interface to manage event categories and events. Now, we are going to create the public home page of our application. Consumers will access this page to get information about events and purchase tickets.

## Events Controller

Let's first generate the controller for our public home page with an ```index``` action:

```
$ rails generate controller Events index
```

Edit the routes file ```config/routes.rb```:

Remove the line added by the generator and set the new action as the root:

```
  root 'events#index'
```

## Preparation

First, copy the images below to the folder ```app/assets/images```:

* https://goo.gl/7TEUUo
* https://goo.gl/gSY73U

Next, we are going to update some stylesheets.

app/assets/stylesheets/consumer/main.css

```
card {
  background: #fff;
  display: block;
  padding: 2rem;
  box-shadow: 0 1px 4px 0 rgba(0, 0, 0, .2);
  border-radius: 2px;
  margin-bottom: 2rem;
}

card hr:not([class]), card hr[xx] {
  margin: 1rem 0;
}

card:last-child {
  margin-bottom: 0;
}

card > img:not([class]), card > img[xx] {
  width: calc(100% + 4rem);
  max-width: none;
  margin: 0 0 2rem -2rem;
  display: block;
}

card > img:not([class]):first-child, card > img[xx]:first-child {
  margin: -2rem 0 2rem -2rem;
  border-top-left-radius: 2px;
  border-top-right-radius: 2px;
}

card > img:not([class]):last-child, card > img[xx]:last-child {
  margin: 0 0 -2rem -2rem;
  border-bottom-left-radius: 2px;
  border-bottom-right-radius: 2px;
}

card > h4:not([class]):first-child, card > h4[xx]:first-child {
  margin: -2rem -2rem 0 -2rem;
  padding: 2rem;
  border-top-left-radius: 2px;
  border-top-right-radius: 2px;
}

#page-header {
  background-color: #CCE6EB;  
}

#page-footer {
  margin-top: 3em;
  padding: 2rem;
  background-color: #396887;
  color: #FFFFFF;
  text-align: center;
}

#minicon-logo {
  margin-top: 8px;
}

#minicon-icon {
  display: block;
  margin: 1rem auto;
}

.message {
  display: inline-block;
  margin-top: 1rem;
  padding: 1rem;
  border-radius: 5px;
}

.message-notice {
  background-color: #DEE79A;
}

.message-alert {
  background-color: #FFAAAA;
}
```

> The card was got from the BareCSS framework ([http://barecss.com/](http://barecss.com/)).

Then, let's move the ```events.scss``` file from ```app/assets/stylesheets``` to ```app/assets/stylesheets/consumer```, then add the following content:

```
.event-card, .categories-sb {
  margin-top: 3em;
}

.event-card h4 {
  background-color: #FFE486;
}

.categories-sb ul {
  margin-top: 2rem;
  list-style: none;
}

.categories-sb a {
  display: block;
  margin-bottom: 1em;
}

.categories-card h4 {
  background-color: #C5E2E8;
}

.major-info {
  font-size: 24px;
}

.ticket-price {
  font-size: 20px;
}

.search-card {
  margin-top: 4rem;
}

.search-card h4 {
  background-color: #C5E2E8;
}

.search-card input {
  margin-top: 2rem;
  height: 36px;
}
```

Now, replace the content of the ```app/views/layouts/application.html.erb```:

```
<body>
  <%= yield %>
</body>
```

by

```
<body>
  <header id="page-header">
    <div class="container">
      <div class="row">
        <div class="twelve columns">
          <%= link_to root_path do %>
            <%= image_tag 'minicon_logo_56.png', id: 'minicon-logo' %>
          <% end %>
        </div>
      </div>
    </div>
  </header>
  <div class="container">
    <div class="row">
      <div class="twelve columns">
        <% flash.each do |type, message| %>
          <%= content_tag :div, message, class: "message message-#{type}" %>
        <% end %>
        <%= yield %>
      </div>
    </div>
  </div>
</body>
<footer id="page-footer">
  <div class="container">
    <div class="row">
      <div class="twelve columns">
        <%= image_tag 'minicon_icon_96.png', id: 'minicon-icon' %>
        Copyright (c) minicon All Rights Reserved.
      </div>
    </div>
  </div>
</footer>
```

And replace the content of the ```app/views/events/index.html.erb``` file by:

```
<div class="row ">
  <div class="eight columns">
    <card class="event-card">
      <h4>Nice Konkatsu Event</h4>
      <img src="http://via.placeholder.com/540x300">
      <div class="row">
        <div class="six columns">
          <p class="major-info">銀座</p>
          <p class="major-info">2018/02/03 18:00</p>
        </div>
        <div class="six columns">
          <p class="ticket-price">5000円</p>
          <a class="button button-primary">Purchase</a>
        </div>
      </div>
    </card>
    <card class="event-card">
      <h4>Nice Konkatsu Event</h4>
      <img src="http://via.placeholder.com/540x300">
      <div class="row">
        <div class="six columns">
          <p class="major-info">銀座</p>
          <p class="major-info">2018/02/03 18:00</p>
        </div>
        <div class="six columns">
          <p class="ticket-price">5000円</p>
          <a class="button button-primary">Purchase</a>
        </div>
      </div>
    </card>
    <card class="event-card">
      <h4>Nice Konkatsu Event</h4>
      <img src="http://via.placeholder.com/540x300">
      <div class="row">
        <div class="six columns">
          <p class="major-info">銀座</p>
          <p class="major-info">2018/02/03 18:00</p>
        </div>
        <div class="six columns">
          <p class="ticket-price">5000円</p>
          <a class="button button-primary">Purchase</a>
        </div>
      </div>
    </card>
  </div>
  <sidebar class="four columns categories-sb">
    <card class="categories-card">
      <h4>Categories</h4>
      <ul>
        <li><a>KONKATSU</a></li>
        <li><a>KOIKATSU</a></li>  
        <li><a>GOURMET</a></li>
      </ul>
    </card>
    <card class="search-card">
      <h4>Search</h4>
      <input class="u-full-width" type="text">
      <a class='button button-primary u-full-width'>Search</a>
    </card>
  </sidebar>
</div>
```

Now, let's make the home page to dynamically display the events from the database.

## Dynamic Home Page

First, edit the controller to get the events from the database:

```
@events = Event.all
```

Then, edit the app/views/events/index.html.erb file, resulting in the following content:

```
<div class="row ">
  <div class="eight columns">
    <% @events.each do |event| %>
      <card class="event-card">
        <h4><%= event.title %></h4>
        <img src="http://via.placeholder.com/540x300">
        <div class="row">
          <div class="six columns">
            <p class="major-info"><%= event.location %></p>
            <p class="major-info"><%= event.start_at.strftime('%Y/%m/%d %H:%M') %></p>
          </div>
          <div class="six columns">
            <p class="ticket-price"><%= event.ticket_price %>円</p>
            <a class="button button-primary">Purchase</a>
          </div>
        </div>
      </card>
    <% end %>
  </div>
  <sidebar class="four columns categories-sb">
    <card class="categories-card">
      <h4>Categories</h4>
      <ul>
        <li><a>KONKATSU</a></li>
        <li><a>KOIKATSU</a></li>  
        <li><a>GOURMET</a></li>
      </ul>
    </card>
    <card class="search-card">
      <h4>Search</h4>
      <input class="u-full-width" type="text">
      <a class='button button-primary u-full-width'>Search</a>
    </card>
  </sidebar>
</div>
```

We are going to come back to the home page later. For now, it should be enough to display the information about the events in our database.