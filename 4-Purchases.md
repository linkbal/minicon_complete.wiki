Now that we created the consumer home page to display the events in our database, we are going to implement the possibility to purchase tickets for the events.

But, as it does not make sense to not link purchases with users, we are going to add a User model to our application by implementing user authentication.

## User Authentication

We are going to use the ```Devise``` gem to add user authentication to our application. First, add the following line to ```Gemfile```:

```
gem 'devise'
```

Then, run:

```
$ bundle install --path vendor/bundle/
```

Now, we need to run the installation generator before creating our User model:

```
$ rails generate devise:install
```

Some instructions will be shown in the output. We don't need to execute those because we have already done most of them. We won't do the ```default_url_options``` setup either because it is meant for adding links to email templates and we are not going to do it today.

Now, are going to add a User model and configure it with the default Devise modules:

$ rails generate devise User

Finally, let's run:

$ rails db:migrate

We should now be able to create a new user account and log in with the following paths:

* /users/sign_up
* /users/sign_in

## Navigation for the Users

It is nice to be able to create new accounts and log in to our application, but the need to type the URL manually is far from user friendly. So, the next step will be to add some links to allow the users to create accounts, log in and log out.

Let's use Font Awesome to make these links more appealing. Go to the link [https://fontawesome.com/how-to-use/on-the-web/setup/getting-started?using=web-fonts-with-css](https://fontawesome.com/how-to-use/on-the-web/setup/getting-started?using=web-fonts-with-css), copy the link of Font Awesome Free CDN and paste it into your ```app/views/layouts/application.html.erb```. The version may have been updated, but the head will look like below:

```
<head>
  <title>Minicon</title>
  <%= csrf_meta_tags %>

  <link href="https://use.fontawesome.com/releases/v5.0.6/css/all.css" rel="stylesheet">
  <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
  <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
</head>
```

Then, add the following lines to ```app/assets/stylesheets/consumer/main.css```:

```
#header-links {
  text-align: center;
}

.header-link {
  display: inline-block;
  margin-top: 10px;
  margin-left: 1rem;
  margin-right: 1rem;
  text-align: center;
}

.header-link a {
  color: #53758B;
  text-decoration: none;
}

.header-link-icon {
  display: block;
}

.header-link-text {
  margin-top: 0;
  font-size: 1rem;
}

@media (min-width: 550px) {
  #header-links {
    text-align: right;
  }
}
```

And edit ```app/views/layouts/application.html.erb```. Change:

```
<div class="twelve columns">
  <%= link_to root_path do %>
    <%= image_tag 'minicon_logo_56.png', id: 'minicon-logo' %>
  <% end %>
</div>
```

to:

```
<div class="four columns">
  <%= link_to root_path do %>
    <%= image_tag 'minicon_logo_56.png', id: 'minicon-logo' %>
  <% end %>
</div>
<div id="header-links" class="eight columns">
  <% if user_signed_in? %>
    <div class="header-link">
      <%= link_to edit_user_registration_path do %>
        <i class="fas fa-user fa-2x header-link-icon"></i>
        <span class="header-link-text">Profile</span>
      <% end %>
    </div>
    <div class="header-link">
      <%= link_to destroy_user_session_path, method: :delete do %>
        <i class="fas fa-sign-out-alt fa-2x header-link-icon"></i>
        <span class="header-link-text">Log Out</span>
      <% end %>
    </div>
  <% else %>
    <div class="header-link">
      <%= link_to new_user_registration_path do %>
        <i class="fas fa-user-plus fa-2x header-link-icon"></i>
        <span class="header-link-text">Sign Up</span>
      <% end %>
    </div>
    <div class="header-link">
      <%= link_to new_user_session_path do %>
        <i class="fas fa-sign-in-alt fa-2x header-link-icon"></i>
        <span class="header-link-text">Log In</span>
      <% end %>
    </div>
  <% end %>
</div>
```

This should be enough for our users to manage their account and session.

## Purchases

Now, we can proceed to the implementation of purchases in our website. Let's start by creating a model for the purchases.

### Purchase Model

Use the generator to create the new model:

```
$ rails generate model Purchase user_id:integer event_id:integer status:integer ticket_quantity:integer total_price:integer
```

Let's edit the migration file ```db/migrate/yymmddhhmmss_create_purchases.rb``` by changing the line below:

```
 t.integer :status
```

to

```
t.integer :status, default: 0
```

This sets the default value of the ```status``` column to 0. The reason to do this will be clear in the next steps.

Good! Now, we can run the migration to create the table in the database:

```
$ rails db:migrate
```

### Associations

Now, we want to create the associations between our models. Add the lines below to each model file:

```app/models/purchase.rb```

```
belongs_to :user
belongs_to :event
```

```app/models/user.rb```

```
has_many :purchases
```

```app/models/event.rb```

```
has_many :purchases
```

### Controller and Views

Now that our model is ready, let's generate our controller and views with the command below:

```
rails generate controller Purchases index new create
```

For now, to keep things simple, we are going to implement only the ```index```, ```new``` and ```create``` actions to the controller.

### Moving the Stylesheet

Let's copy the ```purchases.scss``` file to the ```consumer``` sub-folder the same way we did with the events one.

### Removing the Not Needed View 

Remove the ```app/views/purchases/create.html.erb``` view as it was automatically created by the generator, but we don't need it.

### User authentication

Let's define that the users can only make purchases if they are logged in. If an user tries to purchase a ticket when logged out, he will be redirected to the login page. To do that, we have to edit the ```app/controllers/purchases_controller.rb``` to add the following line:

```
before_action :authenticate_user!
```

### Routing

Now, we are going to edit the ```config/routes.rb``` file. First remove the lines added by the generator:

```
get 'purchases/index'

get 'purchases/new'

get 'purchases/create'
```

Then, add the following lines:

```
resources :events, only: [:index] do
  resources :purchases, only: [:new, :create]
end
  
get '/purchases', to: 'purchases#index'
```

### Controller

Let's implement the ```new``` action in ```app/controllers/purchases_controller.rb``` as shown below:

```
def new
  @event = Event.find(params[:event_id])
  @purchase = Purchase.new
end
```

### View

At last, we are going to edit the views to use the ```new``` action. First, let's implement the "PURCHASE" button in the home page to proceed to the screen to create new purchases.

In app/views/events/index.html.erb, replace:

```
<a class="button button-primary">Purchase</a>
```

by:

```
<%= link_to 'Purchase', new_event_purchase_path(event), class: 'button button-primary' %>
```

And add the following content to ```app/views/purchases/new.html.erb```:

```
<% if @purchase.errors.any? %>
  <div id="error-explanation">
    <ul>
    <% @purchase.errors.full_messages.each do |message| %>
      <li><%= message %></li>
    <% end %>
    </ul>
  </div>
<% end %>
<h3>Purchase Details</h3>
<p>Please review the details of your purchase before clicking the confirmation button.</p>
<%= form_with(model: @purchase, url: event_purchases_path(@event), local: true) do |form| %>
  <%= form.hidden_field(:event_id, value: @event.id) %>
  <%= form.hidden_field(:ticket_quantity, value: 1) %>
  <%= form.hidden_field(:total_price, value: @event.ticket_price) %>
  <div class="row">
    <div class="eight columns">
      <card>
        <table class="u-full-width">
          <thead>
            <tr>
              <th>Event Title</th>
              <th>Ticket Price</th>
              <th>Ticket Quantity</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><%= @event.title %></td>
              <td><%= @event.ticket_price %>円</td>
              <td>1</td>
            </tr>
          </tbody>
        </table>
      </card>
    </div>
    <div id="order-confirmation" class="four columns">
      <card class="order-confirmation-card">
        <h4>Order Total</h4>
        <h5><%= @event.ticket_price %>円</h5>
        <%= form.submit 'Confirm', class: 'button button-primary', data: { confirm: 'Your order will be processed. Are you sure?' } %>
      </card>
    </div>
  </div>
<% end %>
```

This should be enough to allow the user to check the details of the purchase, but not to create an entry in the purchases database. We are going to do it next.

### Model

Before, proceeding to the ```creat```e action implementation, we are going to add a couple of validations to our model and also an ```enum``` to hold the possible ```status``` a purchase can have by adding the following lines to ```app/models/purchase.rb```:

```
enum status: [:complete, :cancelled]

validates :user, :event, :status, :ticket_quantity, :total_price, presence: true
validates :ticket_quantity, :total_price, numericality: { only_integer: true, greater_than: 0 }
validate :ticket_quantity_enough

def ticket_quantity_enough
  active_purchases = Purchase.complete.joins(:event).where(events: { id: event.id })
  errors.add(:base, 'This event is sold out.') if active_purchases.count + ticket_quantity > event.ticket_quantity
end
```

### Create

We now have to edit the controller to implement the ```create``` action. Let's use this opportunity to also implement the ```index``` action and add some auxiliary ```private``` methods. After the changes, the file should look like below:

```
class PurchasesController < ApplicationController
  before_action :authenticate_user!
  before_action :set_event, only: [:new, :create]
  
  def index
    @purchases = current_user.purchases.order(created_at: :desc)
  end

  def new
    @purchase = Purchase.new
  end
  
  def create
    @purchase = Purchase.new(purchase_params)
    @purchase.user_id = current_user.id
    
    if @purchase.save
      redirect_to purchases_path, notice: 'Your order was successfully placed.'
    else
      flash.now[:alert] = 'Error placing your order.'
      render :new
    end
  end
  
  private
  
    def set_event
      @event = Event.find(params[:event_id])
    end
  
    def purchase_params
      params.require(:purchase).permit(:event_id, :ticket_quantity, :total_price)
    end
end
``` 

### Purchases List

After the purchase is created, the user will be redirected to the index page. This page will show a history of purchases made by the user and will have the following content:

```
<div class="row">
  <div class="twelve rows">
    <card class="purchases-card">
      <h4>Purchases History</h4>
      <table class="u-full-width">
        <thead>
          <tr>
            <th>Order Date</th>
            <th>Event Name</th>
            <th>Event Location</th>
            <th>Event Start</th>
            <th>Tickets</th>
            <th>Order Total</th>
            <th>Status</th>
          </tr>
        </thead>
        <tbody>
          <% @purchases.each do |purchase| %>
            <tr>
              <td><%= purchase.created_at.strftime('%Y/%m/%d') %></td>
              <td><%= purchase.event.title %></td>
              <td><%= purchase.event.location %></td>
              <td><%= purchase.event.start_at.strftime('%Y/%m/%d %H:%M') %></td>
              <td><%= purchase.ticket_quantity %></td>
              <td><%= purchase.total_price %></td>
              <td><%= purchase.status %></td>
            </tr>
          <% end %>
        </tbody>
      </table>
    </card>
  </div>
</div>
```

### Stylesheet

Add the content below to ```app/assets/stylesheets/consumer/purchases.scss```:

```
.purchases-card {
  margin-top: 3em;
}

.purchases-card h4 {
  background-color: #DEE79A;
}

.order-confirmation-card h4 {
  background-color: #DEE79A;
}

.order-confirmation-card h5 {
  margin-top: 1rem;
}
```

At this point, the user is already able to make purchases at our EC website.

### Header Navigation

Finally, to make the page a bit more user friendly, we are going to add some more navigation links in the header by editing the ```app/views/layouts/application.html.erb```.

Add this header link before every others:

```
<div class="header-link">
  <%= link_to root_path do %>
    <i class="fas fa-home fa-2x header-link-icon"></i>
    <span class="header-link-text">Home</span>
  <% end %>
</div>
```

And the following header link when the user is logged in, before every others:

```
<div class="header-link">
  <%= link_to purchases_path do %>
    <i class="fas fa-history fa-2x header-link-icon"></i>
    <span class="header-link-text">Purchases</span>
  <% end %>
</div>
```

Great! Now, it should be better for the user to navigate through our website.

With this change, let's consider the base website complete. Sure, there are a lot improvements that can be made, but we are going to hand this goal to you!
