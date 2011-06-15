The yoga selector allows you to compound multiple queries into a single call.

For instance, let's look at the basic data model in the yoga demo, which represents a simple music-based social network application:

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector1-med.png)

Now, I want to find a list of songs by my friends' favorite artists (for instance for an application that auto-generates buddy playlists on my iPhone).  Using a traditional REST approach, I could either write a custom API (more on that later), or I would make five sets of queries to retrieve the data I'm interested in.

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector2-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector3-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector4-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector5-sm.png)
![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector6-sm.png)

Alternatively, using the yoga selector you can grab all of the data in on single query:

![Yoga Demo](https://s3.amazonaws.com/skyscreamer/yoga/i/selector7-med.png)
