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

Add Yoga to your Spring configuration files.

In your dispatcher configuration file (the one you reference in the DispatcherServlet definition in web.xml), update your AnnotationMethodHandlerAdapter to user Yoga's resolvers:

	<bean name="handlerAdapter"
		class="org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter">
		<property name="customModelAndViewResolver">
			<bean class="org.skyscreamer.yoga.springmvc.view.SelectorModelAndViewResolver">
				<property name="resultMapper" ref="resultMapper" />
			</bean>
		</property>
        <property name="customArgumentResolver">
            <bean class="org.skyscreamer.yoga.springmvc.view.SelectorWebArgumentResolver"/>
        </property>
	</bean>

In your general application context configuration, define a result traverser for Hibernate:

	<bean id="resultTraverser" class="org.skyscreamer.yoga.springmvc.mapper.HibernateResultTraverser" />

### 3. DTO/Entity

Wire your entities.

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
