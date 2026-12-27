# BlaBlaCar but better

A Claude skill that creates your BlaBlaCar rides as a driver, with stops that don't ruin your trip.

BlaBlaCar suggests stops for you. Some are good, others add a long detour or land on a motorway ramp. This skill picks the stops from Claude's knowledge of the route, then measures each one in Google Maps and drops any that exceed your limit.

## What it does

1. Asks up to six questions in one message: start, end, date and time, number of stops, maximum detour per stop, return trip. It skips what you already said.
2. Picks stops passengers can reach (carpool parkings, tram stops, park-and-rides) and measures the detour of each.
3. Compares prices with the other rides that day and converts what passengers pay into what you receive.
4. Fills in the ride on BlaBlaCar.
5. Shows a recap with Google Maps links and every decision it made for you.
6. Publishes only after you say yes.

## Install

- **Claude Code:** copy or symlink `blablacar-but-better/` into `~/.claude/skills/`.
- **Claude app:** zip the `blablacar-but-better/` folder and upload it as a skill.

Claude needs a browser it can control, and you need a BlaBlaCar account. You enter your password and any email code yourself.

## Use

"Create a BlaBlaCar from Nantes to Paris tomorrow at 9, 2 stops, 10 minutes of detour max, no return."

## Good to know

- BlaBlaCar's return trip steps don't offer stops. If you want some on the way back, the skill creates the return as a second ride.
- It declines BlaBlaCar's paid insurance unless you ask for it.
- The service fee used to compare prices is an estimate (about 16 to 20% of what the passenger pays).

## Status

New. The steps come from one Nantes to Paris ride filled in on blablacar.fr in December 2026, up to the publish button. Publishing itself has not been tested, and BlaBlaCar can change its pages at any time.

This project is not affiliated with BlaBlaCar.
