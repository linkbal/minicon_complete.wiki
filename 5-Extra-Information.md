### Some Preparation - Hirb

Next, we will be adding hirb. Let's just execute the steps to install it, as its benefits will become evident in the next step.

Add to Gemfile:

```
gem 'hirb'
```

Run:

```
bundle install --path vendor/bundle
```

## Rails Console

The Rails console allows us to type Ruby code into a command line interface and get its output immediately. One obvious use is to test small pieces of code. Because it loads all the models in our application, we are going to use it to create a couple of events using the table/model we just created.

In the previous step, we created the events table in the database without writing any SQL code. This time, we won't need to use any SQL code to interact with the database either. We are going to do that through Active Record.

Active Record is the M in the MVC model. It is the layer that allows us to communicate with the database by using Ruby code.

To activate it, type:

```
rails console
```

or

```
rails c
```

In the prompt that appears, we can write any sort of Ruby code. Remember the timezone configuration we did previously? Let's see if it is working as expected.

Type:

```
> Time.current
```

It should output the correct date and time in Tokyo. If we hadn't configured the timezone, it would output the current GMT (Greenwich Mean Time).

Nice! Now, let's query all the events in the database. Type:

```
> Event.all
```

It should return something like below:

```
=> #<ActiveRecord::Relation []>
```

Obviously, it returned an empty list as we've just created the events database and have no entries in it. We are going to create a page to add new events to our database. But for now, let's play with the console a little bit.

First, let's create new events in the console using Active Record. Let's type the line below in the console:

```
> Event.create(event_category_id: 1, title: 'Nice Konkatsu Event', location: '銀座', start_at: Time.current + 30.days, ticket_price: 5000, ticket_quantity: 50)
```

Now, ```Event.all``` should return a different result. If it does, let's add two more events and go on:

```
> Event.create(event_category_id: 2, title: 'Fun Koikatsu Event', location: '池袋', start_at: Time.current + 30.days, ticket_price: 4000, ticket_quantity: 20)

> Event.create(event_category_id: 3, title: 'Gourmet Themed Event', location: '新宿', start_at: Time.current + 30.days, ticket_price: 6000, ticket_quantity: 3)
```

Let's try again. Type:

```
> Event.all
```

Great! The events we created are appearing. But it's not particularly easy to read, is it? We can make things a bit better by using the Hirb gem we installed previously. Type:

```
Hirb.enable
```

And try listing all the events again. Much better, isn't it?

Good! We can now exit the console by typing:

```
> exit
```

**Note: **You should already have noticed, but every time we use Active Record, Rails logs the query that is used to interact with the database.

## Rails DB Console

This is not our focus, but just to let you know that you can execute SQL statements directly if you want by using the Rails DB Console:

```
$ rails dbconsole
```

Type to exit:

```
sqlite> .exit
```
