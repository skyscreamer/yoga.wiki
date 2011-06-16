# Selectors query across nested relationships

**The yoga selector allows you to compound multiple queries into a single call.**

For instance, let's look at the basic data model in the yoga demo, which represents a simple music-based social network application:

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector1-med.png)

Now, I want to find a list of songs by my friends' favorite artists (for instance for an application that auto-generates buddy playlists on my iPhone).  Using a traditional REST approach, I could either write a custom API (more on that later), or I would make five _sets_ of queries (it may actually be many more individual queries) to retrieve the data I'm interested in.

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector2-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector3-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector4-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector5-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector6-sm.png)

That is, something like this:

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

Alternatively, using the yoga selector you can grab all of the data in _one single query_:

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector7-med.png)

Or:

    GET /user/1.json?selector=:(friends:(favoriteArtists:(albums:(songs))))

## Why not create a custom query?

That is the standard approach for this sort of problem if (like in this example), the overhead for doing standard entity navigation is onerous.

We discovered a few problems with this approach in practice:

1. **Development velocity hit:**  You slow down the client development by adding a dependency on the server side every time there is a change.  If the server developers don't have the bandwidth, this is an even bigger problem.
2. **Hinders iterative development:**  Requirements change.  A lot.  When developing a product, it makes sense to try out different things, add an element here, remove or modify and element there.  If you have to make a custom call for each of these variations, this only compounds the problem of #1.
3. **Backwards compatibility:**  If there are multiple versions of the client out there, you will have to support all the different custom calls that have been developed.  You can't simply change the fields for a call if an older version is relying on them, you have to create a new method with a new name.

The yoga approach gives client developers maximum flexibility and independence when developing.  Using standard HATEOAS navigation, a developer can inspect the relationships in an object tree and use that information to devise selectors that fit their requirements.  There is no dependency on server development once yoga is wired up.

# Selectors allow you to make "expensive" data optional

Grabbing the nested children of an object (e.g. a user's favorite artists) is one example of an expensive query, since it typically requires a nested query for a related set of data (from a database or cache).  Selectors can also be used to better handle individual _fields_ that are expensive.

Let's say we have an application whose main selling point is real-time album recommendations for users based on constantly changing underlying data.  We could add a field called _recommendedAlbum_ (which performs some sort of expensive real-time Bayesian probability analysis across a lot of data to get this information).  After implementing this new field we realize the following:

a. This field multiplies the overhead of grabbing the user entity by 50x
b. This field is only needed in 2% of all client requests

The selector framework allows you to make this field optional, which means it has to be explicitly requested by the client for it to be returned.  For example:

    GET /user/1.json?selector=:(recommendedAlbum)

A standard request without the selector would not return the album.

Based on the data above, this would reduce the overhead of calls for the user object by about 96%.  ((50 - (50 x 0.02 + 1 x 0.98)) / 50)

