# Booking Time

Welcome to the BookingTime wiki!

I am currently in the process of writing the software, so it isn't fully working yet.

## History

A friend of mine owns a dog groomers and I was once going to offer to build her a simple website to advertise her business. I got to thinking about how it would need a booking system and how I would need to find one to 'plug-in' to my website, I never got around to this. More recently a different friend was complaining to me about the booking system used for his local gym, I gave it a try and it was indeed terrible. At a similar sort of time a task at work got handed down to me to look after the bookings for local sports pitches, this is currently handled via email. My thinking at this point is a single, flexible system could work for all of these cases with little, if any, changes made in each case. This is what has has inspired me to start this project.

## The aims of Booking Time

No matter what you seem to make a booking for, there seems to be a common pattern, there is one or a number of assets linked to one or a number of locations, for instance a hotel room in a hotel, a swimming pool in a gym, a sports pitch in a town etc. There may be many locations linked to each business, a chain of hotels for example may have a pool in each of its locations. Each of these assets will have a time slot that can be booked, some may only allow one at a time (think of the dog groomer, she can only groom one dog at a time) or perhaps can hold several bookings at the same time (think of a swimming pool here). One further requirement of a booking is time availability, my friend's salon, for instance, closes on a Sunday and is only open 9am-5pm, she doesn't want a booking at 3am on a Sunday!

So Booking Time will seek to meet the above requirements. I am a bit of a purist so I want to use as much raw code as I can, I am using HTML, JavaScript, PHP and SQlite3. I have decided to play with object oriented PHP (for my sins) to try to lay out my idea, yes it would be easier to have done it differently, but I am learning and experimenting.

## Progress

For me this is both a hobby and a learning experience. I am fresh from an ICT degree from learning at home with the Open University but other than that I don't work in ICT and have no other experience than playing on my laptop for most of my life! I have a family, a full time job and several other hobbies so progress will be fairly slow, but I am motivated to work on this.

### As of today, 18th April 2021
I have the base of the system in place and have the ability to create/edit/delete a location and an asset, further more there is code ready for the next few stages. Assets can now have a selection of timeslots that can differ each day of the week, they can be in multiples of time at 1 minute intervals, for instance the timeslots can be 15 minutes long, 60 minutes long, 127 minutes long, whatever you feel! Or if you want to ditch times you can set them to be all day (a setup suited to a hotel for example). It is important to not that this hasn't yet been fully tested so it may still be possible to break the form here plus there are a few more usability tweaks to sort.

Next steps:

* Do some testing on the add/edit asset code, its a fairly complex setup so I may find a couple of errors.
* Have a little look at the layout of the forms before progressing further.
* After this I will likely start to focus on the client system and look at bringing in the JavaScript calendar that I have already written separately and implement making a simple booking.

