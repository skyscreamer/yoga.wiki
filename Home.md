# Welcome to Yoga!

Yoga makes new and existing Java-based REST applications **faster** and **more flexible**.

It lives between the Controller and the View.  Yoga transforms and enhances the results of a Controller call in a few ways:

1. [[REST-Selectors]] - Select the information you want -- no more, no less -- at runtime.
2. [[Yoga-and-HATEAOS]] - Using the RESTEasy implementation will allow you to have links between "resources."  Longer term, the plan is to have a full fledged REST API framework that will allow you to expose enough meta data/links to "surf the API" on a running server.  Call it truly self-documenting REST.

## Demo

Want to play around with our demo version?  You can follow the directions on our [[Quick-start]] or take a look at the [Yoga Demo on Cloudfoundry](http://yoga-demo-springmvc.cloudfoundry.com/)

## Download

Our latest version is **0.2.1**.  [Review build status here.](https://skyscreamer.ci.cloudbees.com/)

You can download artifacts manually from [Maven Central](http://search.maven.org/#browse%7C-1433052131), but it'll be easier to have your pom.xml do it for you:

    <dependency>
        <groupId>org.skyscreamer</groupId>
        <artifactId>yoga</artifactId>
        <version>0.2.1</version>
    </dependency>

## Documentation
* [[Quick-start]]
* [[Tutorial: SpringMVC]]
* [[Tutorial: RestEasy]]
* [[Configuring Resources with FieldPopulators]]
* [[Roadmap]]

## News
**12/10/2011** Candidate for milestone 0.3.0 slated for release.

**9/28/2011** [Milestone for 0.3.0](https://github.com/skyscreamer/yoga/issues?milestone=2&sort=created&direction=desc&state=open) defined.  Slated for December.

**9/1/2011** Version 0.2.1 released.  New @ExtraField functionality.

**8/23/2011** Version 0.2.0 released!  This is our alpha release of core functionality.

**8/7/2011** Created demo site on Cloudfoundry: http://yoga-demo-springmvc.cloudfoundry.com/

**7/26/2011** Version 0.2.0 release milestone defined.  Slated for August.

**6/28/2011** Version 0.1.0 released for pre-alpha developers

**6/22/2011** ["Yoga framework for REST-like partial resource access"](http://stage.vambenepe.com/archives/1787) on William Vambenepe's blog

## Contributors' resources:

* [[GitHub-Best-Practices]]

## Vendor Love

We love the companies that give back to the Open Source community.  This project appreciates the support of both CloudBees, who let's us user their Jenkins-as-a-Service for continuous integration, and JetBrains, which provides us with licenses to the top-notch IntelliJ IDE.

[![Thanks to CloudBees for continuous integration!](http://web-static-cloudfront.s3.amazonaws.com/images/badges/BuiltOnDEV.png)](http://www.cloudbees.com)

[![Thanks to JetBrains for our open source IntelliJ licenses!](http://www.jetbrains.com/img/logos/banner_general.gif)](http://www.jetbrains.com/idea/)

## License

This project is licensed under [http://www.apache.org/licenses/LICENSE-2.0.txt](Apache License 2.0).
