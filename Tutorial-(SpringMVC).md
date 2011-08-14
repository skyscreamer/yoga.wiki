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


## Spring MVC

This is a quick start for an existing Spring MVC RESTful API using annotation-based controllers.

### 0. Quick Start Spring MVC Setup

For starters, create a non-Yoga RESTful user controller that returns a JSON representation of the data.  You can skip this step or just use it for reference if you already have an working application.

TODO

### 1. Maven

Import the relevant Yoga projects.

Add the following to your pom.xml:

    <dependency>
        <groupId>org.skyscreamer</groupId>
        <artifactId>yoga-core</artifactId>
        <version>0.1.0</version>
    </dependency>
    <dependency>
        <groupId>org.skyscreamer</groupId>
        <artifactId>yoga-springmvc</artifactId>
        <version>0.1.0</version>
    </dependency>

### 2. Configure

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
