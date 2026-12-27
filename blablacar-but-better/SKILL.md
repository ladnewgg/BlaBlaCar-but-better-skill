---
name: blablacar-but-better
description: "Create a BlaBlaCar ride as a driver: choose stops with short detours, check them in Google Maps, compare prices, publish after a yes. Use to offer, post or plan a ride or trajet on BlaBlaCar."
---

# BlaBlaCar but better

Create a ride for a driver with as few questions as possible. The main job is choosing good stops: BlaBlaCar's own suggestions are sometimes good, but often mean a long detour or a point where nobody can wait. Choose the stops yourself, then prove the detour in Google Maps.

Reply in the user's language.

## 1. Ask once

Read what the user already said, in this message and earlier in the chat. Ask for everything that is missing, in one message:

1. Start point
2. End point
3. Date and departure time
4. Number of stops (or the cities they want)
5. Maximum detour per stop, in minutes
6. Return trip? If yes, date and time

Questions 4 and 5 have no default: always ask them unless the user already gave the answer in this chat. Never guess them. If all six answers are known, ask nothing and start.

Do not ask about anything in the table below: decide, log it, and show it in the recap.

| Topic | Default |
|---|---|
| Detour limit | Driving time only, waiting not counted |
| Route | Fastest, tolls allowed |
| Car | The only one on the account |
| Seats | The number BlaBlaCar prefills |
| Booking | Manual approval of each passenger |
| Max. 2 in the back | Leave as BlaBlaCar shows it |
| Price goal | Just below similar open rides |
| BlaBlaCar insurance | No. Mention the price shown, so the user can change it |
| Message to passengers | Empty |

Ask later only when a choice is really open. Example: the account has several cars and the user named none. Carry on with everything else first, then ask.

## 2. Keep an assumption log

From the start, note each decision the user did not make: what was chosen, and why in a few words. Include rejected stops with their measured detour. Never present a guess as a fact.

## 3. Choose the stops

1. Get the direct route and its time in Google Maps.
2. From your own knowledge of the route, list 2 or 3 candidate points for each useful city. Look for:
   - carpool parking lots by a motorway exit
   - tram or bus stops near an exit, especially the end of a line
   - park-and-ride lots and large store parking lots close to the exit
   - a train station only if it is close to the route
3. Treat BlaBlaCar's suggestions as extra candidates, never as the answer.
4. Measure each candidate alone in Google Maps: time through that point minus the direct time.
5. Drop any candidate over the limit. Among those left, prefer the one passengers can reach most easily, then the shortest detour.
6. If a city has no point within the limit, replace it with another city on the route, or use fewer stops than requested and say why. Never go over the limit without the user's agreement.
7. Measure the whole trip with all the stops. Check that the total added time is not above the limit multiplied by the number of stops.
8. Look at each point on the map. Reject motorway ramps, private roads and places where a car cannot stop.

Use Google Maps times. Routing tools without traffic data underestimate detours. For a departure on another day, say that traffic may differ.

Google Maps link format (separate stops with %7C, 3 at most so that the link works on a phone):

`https://www.google.com/maps/dir/?api=1&origin=START&destination=END&waypoints=STOP1%7CSTOP2&travelmode=driving`

## 4. Compare prices

On BlaBlaCar, search the same route and date, carpool only. Load all the results if possible. Note:

- price, departure time, start and end points of each ride
- which rides are full
- which rides really compare: close start and end points, departure within about 2 hours

The search shows what the passenger pays, service fee included. The ride form asks for what the driver receives. Convert before comparing. The fee varies: about 16 to 20% of the passenger's total is a working estimate, so driver price is roughly passenger price x 0.8 to 0.84. Say that it is an estimate, and use the real figure if BlaBlaCar shows one.

Choose a price:

- **Many full rides:** just below similar open rides.
- **Few full rides, or cheaper open rides at a similar time:** inside BlaBlaCar's recommended range.
- Never above BlaBlaCar's maximum.

Record the recommended range, the chosen price, and the estimated passenger price. If the price is above the recommendation, say that the seats may not sell and give a safer price.

## 5. Fill in the ride

Use the browser available. First open `/rides` on blablacar.fr. If the user already has a ride that day, as driver or passenger, that duplicates or clashes with the new one, tell them before going further.

Then start at `/offer-seats/departure`. Order of the pages:

1. Departure, arrival, route
2. Cities, then meeting points
3. Date, time
4. Car, seats, booking type
5. Price, with prices per leg
6. Return trip: yes or no
7. If yes: return route, date, time, price
8. Insurance: a paid option, or "Non, merci"
9. Last page, `/offer-seats/comment`, "Prêt à publier": message to passengers and the publish button ("Publier", or "Publier 2 trajets" with a return)

Every button before page 9 only moves to the next step. **The publish button on page 9 is the one that puts the ride online: never press it before the yes in step 6.** Pages can change, so read each one before pressing anything, and stop at any other button that says it publishes.

- **Sign-in:** use the browser's secure sign-in form. Never ask for a password or code in chat, and never type one into the page. If the form cannot enter the code, ask the user to take control of the browser, enter it, and hand back.
- **Cities:** tick the chosen cities, or add them if they are not listed.
- **Meeting points:** replace each default with the chosen point, then check its position on the map.
- **Price per leg:** check these after setting the main price.
- **Return trip:** BlaBlaCar's return steps have no page for stops. If the user wants stops on the way back, answer no to the return question and create the return as a second ride, with its own stop measurements and price comparison. If they want no stops on the return, use the built-in return steps.
- **Insurance:** press "Non, merci" unless the user asked for the insurance.
- **Starting over:** opening `/offer-seats/departure` again starts a new ride. An unfinished ride may be lost, so do not leave the form halfway without a reason.

## 6. Recap and approval

Go as far as page 9, then stop and show the recap. Keep it short:

1. **Ride:** date, time, start, end, car, seats, booking type, return trip
2. **Stops:** meeting point and measured detour for each, then the total
3. **Price:** driver price, estimated passenger price, price per leg, the rides it was compared with
4. **Maps:** link with the stops, link without
5. **Decisions I made:** the assumption log, including the insurance and its price
6. **Declaration:** publishing states that the driver is not a professional, as written on page 9
7. One question: publish this ride?

Publish only after a clear yes to this recap in the chat. A yes given before the recap does not count. Before pressing, check that the number of rides on the button matches the recap. If the user changes something, update the ride, show what changed, and ask again. If BlaBlaCar shows different details, an unexpected fee, or new terms after the yes, stop and ask.

With a separate return ride, publish each one only if the yes covers it.

## 7. After publishing

Open `/rides` and check that the ride is there with the right details. Do not press publish twice: if the result is unclear, check the list first.

Tell the user it is live, that they must answer booking requests before they expire (with manual approval), and which price to try if nobody has booked by the evening before: 3 to 5 euros less. Change the price only if they ask.
