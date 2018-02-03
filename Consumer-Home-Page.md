In the previous section, we worked on an admin interface to manage event categories and events. Now, we are going to create the public home page of our application. Consumers will access this page to get information about events and purchase tickets.


```
$ rails generate controller user_events index
```

config/routes.rb

Remove the line added by the generator and set the new route as the root:

```
  root 'user_events#index'
```