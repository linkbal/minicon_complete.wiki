In the previous section, we worked on an admin interface to manage event categories and events. Now, we are going to create the home page of the application, the page users will access to buy tickets.

```
$ rails generate controller user_events index
```

config/routes.rb

Remove the line added by the generator and set the new route as the root:

```
  root 'user_events#index'
```