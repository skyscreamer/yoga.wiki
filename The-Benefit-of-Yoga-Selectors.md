# The Benefit of Yoga Selectors

Yoga selectors allow you to:

1. Perform simple relational queries
2. Make "expensive" data optional

## Perform simple relational queries

_The yoga selector allows you to compound multiple queries into a single call._

Let's look at the basic data model in the Yoga demo, which represents a simple music-based social network application, consisting of users, artists, albums, and songs:

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector1-med.png)

Let's say I want to write an iPhone application that auto-generates buddy playlists by intersecting songs on my devices against songs by my friends' favorite artists.

Using a traditional RESTful approach, I would make five sets of queries (actually many more individual queries) to retrieve the data I'm interested in.  (I could also write a custom method to handle this requirement, e.g. /friendSongs/1.json, but more on that later.)  The sequence of steps is diagrammed here:

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector2-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector3-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector4-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector5-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector6-sm.png)

Or in HTTP calls, it looks something like this:

    GET /user/1.json (Get user)

    GET /user/2.json (Get detailed friend entities)
    GET /user/3.json
    ...

    GET /artist/1.json (Get favorite artists)
    GET /artist/2.json
    ...

    GET /album/1.json (Get albums for artists)
    GET /album/2.json
    ...

    GET /song/1.json (Get songs for albums)
    GET /song/2.json
    ...

What Yoga allows you to do is to compact all these calls into _one single query_:

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector7-med.png)

Or:

    GET /user/1.json?selector=:(friends:(favoriteArtists:(albums:(songs))))

### What are our benefits?

1. **Faster**: In a well-designed system, typically more time is spent establishing each network connection and moving the data across the network than formulating the response on the server.  Even assuming maximum parallelization of requests by the client, this approach is a minimum of 5x faster.  If you're on a mobile device with a 2-second network latency, 8 seconds is the difference between a user enjoying an app and uninstalling it.
2. **Fewer sockets**: Each connection requires a dedicated socket from the server.  These are in finite supply.  More available sockets requires either more threads or more context switching on the server side.  Let's take an example of a user that has 10 friends that have an average of 3 favorite artists, each with an average of 5 albums containing 10 songs each.  Through standard atomic RESTful entity retrievals, this would require **1,500** requests.  (In which case, forget about effective parallelization of the requests too.)  This means opening and closing over a thousand network sockets to draw one page.  This borders on being a denial-of-service attack!  In contrast the Yoga selector requires just **one** (_uno, eins, un, odin_) socket connection and then it's done.
3. **Simpler client code**: As you can see in the javascript of our demo clients (which you can download and run on your local machine), it's a lot easier to submit one request and have one object tree to navigate than writing the code to organize multiple layers of nested requests and collate all the distinct response objects that come with them.

### Why not create a custom query?

That is the standard approach for this sort of problem if the compound request latency for doing standard entity navigation is just too much.  (Like it can be in this example.)

We discovered a few problems with this approach in practice:

1. **Development velocity hit:**  You slow down the client development by adding a dependency on the server side every time there is a change.  If the server developers don't have the bandwidth, this is an even bigger problem.
2. **Hinders iterative development:**  Requirements change.  A lot.  When developing a product, it makes sense to try out different things, add an element here, remove or modify and element there.  If you have to make a custom call for each of these variations, this only compounds the problem of #1.
3. **Backwards compatibility:**  If there are multiple versions of the client out there, you will have to support all the different custom calls that have been developed.  You can't simply change the fields for a call if an older version is relying on them, you have to create a new method with a new name.

The Yoga approach gives client developers maximum flexibility and independence when developing.  Using standard HATEOAS navigation, the client developer can inspect the relationships in an object tree and write selectors that fit their requirements.  After Yoga is wired up once, no more server development is required to handle different client requests, unless the underlying model changes.

## Make "expensive" data optional

Grabbing the nested children of an object (e.g. a user's favorite artists) is one example of an expensive query, since it typically requires a nested query for a related set of data (from a database or cache).  Selectors can also be used to better handle individual _fields_ that are expensive.

Let's say we have an application whose main selling point is giving users real-time album recommendations, based on constantly changing underlying data.  We could add a field called _recommendedAlbum_ to the user entity, which performs some sort of expensive Bayesian voodoo across a lot of real-time data to get this information.  After implementing this hypothetical field we discover that 1) the field multiplies the overhead of grabbing the user entity by 50x, and 2) this field is only needed in 2% of all client requests.

The Yoga approach is to make this field optional, which means it has to be explicitly requested by the client for it to be returned, such as:

    GET /user/1.json?selector=:(recommendedAlbum)

A standard request without the selector would not return the album.

In this hypothetical example, we've reduced the server overhead of requests for user objects by about 96%.  ((50 - (50 x 0.02 + 1 x 0.98)) / 50)
