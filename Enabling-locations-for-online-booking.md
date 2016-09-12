# Adding new Booking Locations

## Find the location

Start a console in the production location directory app:

```
heroku run console —app locator-pensionwise
```

Find the parent booking location you wish to add:

```ruby
location = Location.current.active.where(title: ‘The Title’).first
```

Replacing `The Title` above with the name of the booking location. There should be only one result, verify this doesn't have an associated `booking_location_uid` as this signals it is a booking location, not a child location. Make a note of the `uid` that is returned. We'll need this later on.

In the same console, set the booking location's online twilio number. This is an online booking specific number that is given to the customer in email confirmations that allows us to track out-of-band interaction.

```ruby
location
  .update_attribute(:online_booking_twilio_number, '+4412345678')
```

Replace `+4412345678` with the correct online booking twilio number.

## Adding the associated guiders

In the same console, create any number of associated guiders for the booking location and its children:

```ruby
location
  .guiders
  .create!(name: 'The Name', email: 'The Email')
```

Replacing `The Name` and `The Email` respectively. Repeat this for each guider you want to associate.

## List the required child location IDs

In the same console, retrieve a list of the child location IDs:

```ruby
location.locations.current.active.pluck(:uid)
```

You should see something like:

```ruby
=> ["43fcab23-b01f-4805-a34d-e7edb77b65ce", "fdf2fa41-b0b7-44ae-a992-4409490dc9fb",
"05dbf9e9-662b-4b10-ad85-70c38bd08d6d", "13e12f95-f709-4536-b6ee-8d7a735ddf9f",
"ca857ea1-e51a-442d-937d-b7c720d91ecf", "90bebb70-c4bb-4572-afb2-e4ede5ca38c9",
"b5920e4c-ac91-49c3-8923-3efd10292db2"]
```

Make a note of these and keep the `uid` of the `location`. We'll need them when to enable this location in the main pension guidance project later.

You can now close this console session.

# Create the Signon organisation and associated users

## Create the organisation
Start a production signon console:

```
heroku run console --app signon-pensionwise
```

Once this is running, you can create your new booking location:

```ruby
organisation = Organisation.find(3) # Citizens Advice

organisation.children.create!(
  slug: 'slug',
  name: 'Name',
  organisation_type: 'Delivery Partner',
  content_id: 'uid'
)
```

Replace the values for the `slug`, `name` and `content_id` options. The `content_id` should be the `uid` you stored earlier for the booking location. Pay special attention to this. It *must* be the exact same ID to control membership of this organisation for booking managers.

## Create the booking managers
Once you've created the signon organisation you are free to create as many booking managers as necessary. Be sure to assign them the `booking_manager` permission upon creation.

In some cases the users will already exist in signon, but assigned to a different organisation. Since the planner is our only organisation-dependent system you can simply change the existing user's organisation to their booking location and all is well.

# Enable the booking location on the client-facing project

Finally, you'll need to [open a PR similar to this](https://github.com/guidance-guarantee-programme/pension_guidance/pull/627). Be sure to include the booking location UID and all its associated child UIDs. The order is not significant.

# Place a test booking
Once the above PR is merged and deployed to production you should place a test booking and follow it through the fulfilment process.