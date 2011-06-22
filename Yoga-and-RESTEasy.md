Yoga integrates with RESTEasy to leverage RESTEasy's POJO -> URI conversion capabilities.

## Quick Start
1. [Download Yoga](https://github.com/skyscreamer/yoga/archives/master) 
2. cd yoga-demos/yoga-demo-resteasy
3. mvn jetty:run (assuming you have maven installed)
4. view some URLs in your browser: 
[User Xml](http://localhost:8080/user.xml?selector=:%28friends:%28favoriteArtists:%28albums:%28songs%29%29%29%29),
[User Json](http://localhost:8080/user.json?selector=:%28friends:%28favoriteArtists:%28albums:%28songs%29%29%29%29),
[User Xhtml](http://localhost:8080/user.json?selector=:%28friends:%28favoriteArtists:%28albums:%28songs%29%29%29%29)

See the [[Roadmap]] to see where we're going to go from here.