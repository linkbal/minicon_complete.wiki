Now that we created the consumer home page to display the events in our database, we are going to implement the possibility to purchase tickets for the events.

But, as it does not make sense to not link purchases with users, we are going to add user authentication to our application.

## User Authentication

We are going to use the Devise gem to add user authentication to our application. First, add the following line to Gemfile:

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

Some instructions will be shown in the output. We don't need to execute those because we have already done most of them. We won't do the "default_url_options" setup either because it is meant for adding links to email templates and we are not going to do it today.

Now, are going to a User model and configure it with the default Devise modules:

$ rails generate devise User

Finally, let's run:

$ rails db:migrate

We should now be able to create a new user account and log in with the following paths:

* /users/sign_up
* /users/sign_in

## Navigation for the Users

It is nice to be able to create new accounts and log in to our application, but the need to type the URL manually is far from user friendly. So, the next step will be to add some links to allow the users to create accounts, log in and log out.

Let's use Font Awesome to make these links more appealing. Go to the link [https://fontawesome.com/get-started/web-fonts-with-css](https://fontawesome.com/get-started/web-fonts-with-css), copy the link of Font Awesome Free CDN and paste it into your app/views/layouts/application.html.erb. The version may have been updated, but the head will look like below:

```
<head>
  <title>Minicon</title>
  <%= csrf_meta_tags %>

  <link href="https://use.fontawesome.com/releases/v5.0.6/css/all.css" rel="stylesheet">
  <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
  <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
</head>
```

Then, add the following lines to app/assets/stylesheets/consumer/main.css:

```
#header-links {
  text-align: right;
}

.header-link {
  display: inline-block;
  margin-top: 10px;
  margin-right: 2rem;
  text-align: center;
}

.header-link a {
  color: #000000;
  text-decoration: none;
}

.header-link-icon {
  display: block;
}

.header-link-text {
  margin-top: 0;
  font-size: 1rem;
}
```

And edit app/views/layouts/application.html.erb. Change:

```
<div class="twelve columns">
  <%= link_to root_path do %>
    <%= image_tag 'minicon_logo_56.png', id: 'minicon-logo' %>
  <% end %>
</div>
```

to:

```
<div class="nine columns">
  <%= link_to root_path do %>
    <%= image_tag 'minicon_logo_56.png', id: 'minicon-logo' %>
  <% end %>
</div>
<div id="header-links" class="three columns">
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



## Responsive Header Links