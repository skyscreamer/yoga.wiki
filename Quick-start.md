# Quick Start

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

TODO

### 4. FieldPopulator

Create a field populator for each entity.

TODO

### 5. Controller

Update your controller.

TODO

### 6. Complete

Test it out!

TODO
