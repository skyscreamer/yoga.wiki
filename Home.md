Yoga enables relational queries on existing REST implementations to accelerate query performance and development time. Check out the [Project Website](http://yoga.skyscreamer.org/)!

## Introduction
* For a quick explanation, checkout our [README](https://github.com/skyscreamer/yoga/blob/master/README.md)
* For more detailed explanation with diagrams, check our article on [[REST-Selectors]] in Yoga

***

### Video Demo
This introductory video shows how to plug Yoga into an existing Spring MVC application.
[![ScreenShot](http://farm9.staticflickr.com/8234/8491231928_e971efe63c_z.jpg)](http://youtu.be/EaaoWTMfThE)

### Live Demo
We have a running [Yoga Demo](http://yoga.skyscreamer.org/user/1.yoga) if you want to play around
[![ScreenShot](http://farm9.staticflickr.com/8386/8491258022_f440ebe2b0_z.jpg)](http://yoga.skyscreamer.org/user/1.yoga)

## Getting Started

We have two quick tutorials to show you how to get Yoga wired into a new or existing REST server:

* [InfoQ Article] (http://www.infoq.com/articles/json-yoga)
* The [[Quick-start]] will help you get the demo running on your own box
* [[Tutorial: SpringMVC]]
* [[Tutorial: Configuring Jersey environments without Spring]]
* [[Tutorial: RestEasy]] **Out of date - Needs updating**

## Additional Documentation
* [[Aliases]]
* [[Using the Selector Builder GUI]]
* [[Using Yoga with Hibernate]]
* [[Configuring Resources with YogaEntityConfigurations]]

## Download

Our latest version is **1.0.6**.  [Review build status here.](https://skyscreamer.ci.cloudbees.com/)

You can download artifacts manually from [Maven Central](http://search.maven.org/#browse%7C-1433052131), but it'll be easier to have your pom.xml do it for you:

    <dependency>
        <groupId>org.skyscreamer</groupId>
        <artifactId>yoga-core</artifactId>
        <version>1.0.6</version>
    </dependency>

## News
**8/13/2014** Version 1.0.6 released.  Now supports Jackson 2.

**5/4/2014** Version 1.0.5 released.

**10/24/2013** Version 1.0.4 released.

**7/29/2013** Version 1.0.1 released.

**6/27/2013** [Adding Flexibility to your REST Implementation with Yoga](http://www.infoq.com/articles/json-yoga) on InfoQ

**6/23/2013** Official 1.0.0 released.

**3/17/2013** Version 1.0.0-RC2 released.

**12/7/2012** Version 1.0.0-RC1 released.

**10/29/2012** Version 0.9.4 released.

**9/21/2012** Version 0.9.3 released.

**8/22/2012** Milestone 0.9.2 released.

**6/29/2012** Milestone 0.9.1 released.

**3/18/2012** Milestone 0.9.0 released.  Can now create RESTful URL's around selector aliasing.

**2/13/2012** Released 0.4 as a step to 0.9.  Selector aliasing now included.

**1/3/2012** Milestone 0.9 defined.  Approaching the final stretch to our first major release.

**12/14/2011** Milestone 0.3.0 released.  It includes a graphical interface to help developers build their own yoga selectors.

**12/10/2011** Documentation updated.  Milestone 0.3.0 is almost here!

**9/28/2011** [Milestone for 0.3.0](https://github.com/skyscreamer/yoga/issues?milestone=2&sort=created&direction=desc&state=open) defined.  Slated for December.

**9/1/2011** Version 0.2.1 released.  New @ExtraField functionality.

**8/23/2011** Version 0.2.0 released!  This is our alpha release of core functionality.

**8/7/2011** Created demo site on Cloudfoundry: http://yoga-demo-springmvc.cloudfoundry.com/

**7/26/2011** Version 0.2.0 release milestone defined.  Slated for August.

**6/28/2011** Version 0.1.0 released for pre-alpha developers

**6/22/2011** ["Yoga framework for REST-like partial resource access"](http://stage.vambenepe.com/archives/1787) on William Vambenepe's blog

## Resources for Yoga Contributors:

* [[GitHub-Best-Practices]]

## Vendor Love

We love the companies that give back to the Open Source community.  Yoga appreciates the support of CloudBees and JetBrains.

[![Thanks to CloudBees for continuous integration!](http://web-static-cloudfront.s3.amazonaws.com/images/badges/BuiltOnDEV.png)](http://www.cloudbees.com)

[![Thanks to JetBrains for our open source IntelliJ licenses!](http://www.jetbrains.com/img/logos/banner_general.gif)](http://www.jetbrains.com/idea/)

[![Thanks to github for being awesome!](https://raw.github.com/github/media/master/logos/github_logo_social_coding_outlined.png)](http://github.com)

## License

This project is licensed under [http://www.apache.org/licenses/LICENSE-2.0.txt](Apache License 2.0).