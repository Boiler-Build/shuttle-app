# Shuttle App

**Bus reservation app for Purdue students traveling between West Lafayette and Indianapolis**. The goal is to improve the booking experience while continuing to use Rides2U’s existing transportation system. Our main improvements are easier trip selection, clearer reservation status, and automatic weekly bookings for regular commuters.

[Campus Connect page](https://www.purdue.edu/operations/campus-mobility/home/campus-connect-shuttle/).

Students should be able to:

* Join an invite-only pilot and sign into their own account.
* Connect their personal Rides2U account.
* Search departures in either direction and select pickup/drop-off stops.
* Review availability and price, book a seat, and view upcoming reservations.
* Create weekly commute plans with separate outbound and return trips.
* Skip specific dates, pause a plan, and see booking confirmations or problems.

The initial pilot supports **one passenger, no bags, and reservations confirmed to cost $0**. Cancellation currently happens through the official Rides2U app.

**Our architecture has three main parts:** the student interface, our backend, and Rides2U’s APIs.

```
Student app → Campus Loop backend → Rides2U APIs
```

We are **not directly accessing or replacing Rides2U’s database**. Rides2U remains responsible for its trips and reservations. Our own database stores Campus Loop accounts, weekly preferences, encrypted account connections, booking attempts, and activity.

<img width="461" height="694" alt="image" src="https://github.com/user-attachments/assets/68c56def-6498-4e98-83d4-da10de46d1e0" />

* Departure and individual-trip lookups.
* Pricing through /ride-price.
* Rider creation through /obj/rider.
* Booking notification through /rides/notify-booked.
* Upcoming reservations through /rides-future.

### Meeting with Prof. Moser

* No storing OAuth on databases (prefer switching to frontend/static website)
* Teach users to find their token rather than a network tracking tool on the website
* Prompt users to download/install Proxyman on their phone/mac
* Cross platform support?
* Test CORS with requests to API from browser

**Next steps:**
* Test proxyman and alternatives, assess ease of use
* Test API requests from browser
* Start working on web page

## Contributions (Progress Update)

* Installed R2U app and Proxyman on my mac and set up initial certificate settings
* R2U uses Flutter
* Found API references in the bundle
* Proxyman did not capture the corresponding schedule requests (bypassed Mac system proxy; to capture this requires a Pro account)
