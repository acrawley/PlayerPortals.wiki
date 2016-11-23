# PlayerPortals

A plugin that allows users to place signs near nether portals to control their behavior and destination.

[[images/player-portals.png]]

## Basic Functionality

Create a nether portal, then place a sign nearby, structured as follows:
- First line: `[portal]`
- Second line: Name of this portal
- Third line: Name of destination portal (optional - if not specified, the portal is one-way)
- Fourth line: Friendly name for destination (Will be formatted as "You warped to '\<friendly name\>'!) (optional - if not specified, the destination name will be used)

The sign in the screenshot creates a portal called `portal-2`.  When a user enters it, it sends the user to the corresponding portal `portal-1` and prints "You warped to 'Another Portal'!".