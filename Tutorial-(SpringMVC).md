# Tutorial for SpringMVC

Suppose you have an existing User domain object, that you would like to expose as a REST resource:

    public class User
    {
        private long _id;
        private String _name;
        private Set<Artist> _favoriteArtists;
    
        public long getId()
        {
            return _id;
        }
    
        public String getName()
        {
            return _name
        }
    
        public Set<Artist> getFavoriteArtists()
        {
            return _favoriteArtists;
        }
    }


### 1. Maven

Import the relevant Yoga projects.

Add the following to your pom.xml, and define yoga.version to the current number (0.2.0 as of this writing):

    <dependency>
        <groupId>org.skyscreamer</groupId>
        <artifactId>yoga-core</artifactId>
        <version>${yoga.version}</version>
    </dependency>
    <dependency>
        <groupId>org.skyscreamer</groupId>
        <artifactId>yoga-springmvc</artifactId>
        <version>${yoga.version}</version>
    </dependency>

### 2. Controllers

Make sure your SpringMVC controller supports RESTful URLs. In this example, we are supporting GET requests to `/user` (to retrieve all users) and `/user/{id}` (to retrieve a single user by id number)

    @Controller
    @RequestMapping("/user")
    public class UserController extends AbstractController<User>
    {
        @RequestMapping
        public List<User> getUsers()
        {
            return _userService.findAllUsers();
        }

        @RequestMapping("/{id}")
        public User getUser( @PathVariable long id )
        {
            return _userService.findUser( id );
        }
    }

### 3. Configuration

Next, register our supplied custom ModelAndViewResolver with your Spring MVC configuration. This is easy if you are using annotation configuration for your SpringMVC controllers (Spring 3.0 required):

    <bean name="handlerAdapter" class="org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter">
        <property name="customModelAndViewResolvers">
            <list>
                <bean class="org.skyscreamer.yoga.springmvc.view.YogaModelAndViewResolver" p:viewResolver-ref="viewResolver"/>
            </list>
        </property>
    </bean>

    <bean name="viewResolver" class="org.springframework.web.servlet.view.ContentNegotiatingViewResolver"
        p:order="1" p:ignoreAcceptHeader="true">
        <property name="mediaTypes">
            <map>
                <entry key="json"  value="application/json"/>
                <entry key="xml"   value="application/xml"/>
                <entry key="xhtml" value="text/html"/>
            </map>
        </property>
        <property name="defaultViews">
            <list>
                <bean class="org.skyscreamer.yoga.springmvc.view.JsonSelectorView"/>
                <bean class="org.skyscreamer.yoga.springmvc.view.XmlSelectorView"/>
                <bean class="org.skyscreamer.yoga.springmvc.view.XhtmlSelectorView"/>
            </list>
        </property>
    </bean>

You can see that we have elected to support rendering your REST resources in JSON, XML, or XHTML response format. Of course, you can remove any formats that you don't wish to support from the viewResolver configuration.

Finally, in your application context register the ResultTraverser, which will navigate your nested object graph to return results that match what is requested by the Selector:

    <bean id="resultTraverser" class="org.skyscreamer.yoga.mapper.ResultTraverser" />

### 4. Deploy and Run

Start your server. You can now issue a browser request to your controller, passing in `selector` as a request parameter to determine what fields of the User object will be rendered in the response:

    /user.json?selector=:(id,name)

Check out the other supported formats:

    /user.xml?selector=:(id,name)
    /user.xhtml?selector=:(id,name)

Notice that the User object has a property named **favoriteArtists**, which is a complex property type (set of Artist objects). If the Artist object has properties to render, you can name them in a nested selector. This request retrieves data for the user with ID#1, along with some information about his favorite artists:

    /user/1.json?selector=:(id,name,favoriteArtists:(name,currentRecordLabel))

5. Using @Core Annotation

Identify "default" fields you want to always be returned, and add Yoga's @Core annotation to their getters, as follows:

    @Core
    public long getId() {
        return id;
    }

    @Core
    public String getName() {
        return name;
    }

All getters with this annotation will automatically be populated in the responses.  If you do not add an annotation the field will be optional and will appear if it is specified in the Yoga selector.

### 4. FieldPopulator

Create a field populator for each entity.

TODO

### 5. Controller

Update your controller.

TODO

### 6. Complete

Test it out!

TODO
