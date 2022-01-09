# Broadcast Strategy

## Definition

Broadcast strategy refers to the rules and logic describing how GIMP data is broadcast between client and server. For example, the strategy for current HP would be based on when its value *changes*, and only broadcasting the data when it does.

## Client

In practice, these rules will be primarily applied on the client, which does the majority of the work.

### HP Status

HP status refers to the current and max Hitpoints of the player. These values are handled differently than the Hitpoints hiscores values. Because HP status changes rarely and is usually difficult to predict, clients will broadcast HP status updates *when they happen*.

### Prayer Status

Prayer status refers to the current and max Prayer of the player. Like HP status, prayer status updates will be broadcast *when they happen*.

### Location

Location refers to the current in-game location of the player character. Because location is constantly changing and difficult to predict, location updates will be broadcast *at a frequent interval*. If the player's location has not changed since the previous update, it does not get broadcast.

### World

World refers to the player's current world. Clients will broadcast a world change *as it happens*.

### Coming Soon...

XP gains, current activity, and much more...

## Server

The server does not do nearly as much as the client, simply relaying data broadcast by a connected client. Most of its responsibilities exist to allow for broadcast fallbacks.

### HTTP Fallback

If socket fails for whatever reason, clients need to be able to initiate HTTP requests to the server to post and get data. To support this, the server runs simple POST and GET endpoints.

### Data Fallback

Though most data can be fetched by a client via other client broadcasts and locally available data, all clients won't be online at all times. For this reason, all data broadcast to the server updates a server-side store, which can be used to fetch all last-known player data at any time. 