# Gradle build

This repository originally used Maven 1 (`project.xml`, `maven.xml`) together
with Ant. The Gradle build initially covers the core Struts library:

* compile `src/share` and package `struts-1.2.4.jar`;
* compile against Jakarta Servlet 6.0, Jakarta Server Pages 3.1, and Jakarta EL 5;
* require Java 11 or newer;
* use the Jakarta Servlet 6 variant of Commons FileUpload 2;
* generate and package the TLD and DTD resources;
* run the unit-test selection declared in `project.xml`;
* create source and Javadoc JARs and expose Maven publication metadata.

Run the build with `./gradlew build` (`gradlew.bat build` on Windows).

The Tomcat 3.2-5.0/Cactus integration matrix and the example web-application
distribution remain in the Ant files. They require obsolete external container
installations and are intentionally not wired into the normal Gradle lifecycle.

This is a Jakarta EE migration: public Struts APIs now use `jakarta.servlet.*`
and are binary-incompatible with deployments using the historical
`javax.servlet.*` namespace.
