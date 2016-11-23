# PlayerPortals

A plugin that allows users to place signs near nether portals to control their behavior and destination.

[[images/player-portals.png]]

## Basic Functionality

### Signs
- First line: `[portal]` (Turns green if the portal is valid, yellow if the destination is missing, or red if there is an error)
- Second line: Name of this portal
- Third line: Name of destination portal (optional - if not specified, the portal is one-way)
- Fourth line: Friendly name for destination (Will be formatted as "You warped to '\<friendly name\>'!) (optional - if not specified, the destination name will be used)

If a sign is created without a portal nearby, it is still valid as a one-way target for portals.

If no sign is within 5 blocks of the portal, it will act like a standard nether portal.

[[Commands|commands]] | [[Configuration|configuration]] | [[Permissions|permissions]]