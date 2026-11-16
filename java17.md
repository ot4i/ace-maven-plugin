# Overview
The plugin was updated to Java 17. This means that the plugin itself can be now now compiled and used with Java 17.  

The plugin  was tested with: 
- Maven 3.9.2
- IBM Semeru JDK 17.0.8.1 

Important: the Java 17 upgrade does NOT affect the build of the ACE java application. Here you are still bound to either Java 8 (default) or Java 11 as supported runtimes. A good article how to handle the Java runtimes for the ACE application build can be found here: 
- https://github.com/trevor-dolby-at-ibm-com/ace-java11-qpid-demo

# Major changes 
- update to the latest/stable dependencies and plugins (when possible). See the main pom for comments. 
- removed of the maven-scm-plugin and maven-release-plugin as they are not used

# Comments regarding used Maven plugin versions

## org.twdata.maven:mojo-executor
- using 2.4.1 (latest stable; previously 2.3.3)
- the latest version results in compilation issue, because of deprecated/changed classed and method. 
	
## junit:junit
- using junit:junit 4.13.2 component  
- package was moved to junit-jupiter-api 
- still using junit:junit, as the build with junit-jupiter-api fails 

## jakarta.xml.bind:jakarta.xml.bind-api
- using 4.0.5 (latest GA; 4.1.0-M1 is only a milestone; previously 3.0.1)

## org.glassfish.jaxb:jaxb-runtime
- using 4.0.9 (latest stable; previously 3.0.2)

# Maven Plugins used in the code 
To execute some specific tasks the ace-maven-plugin itself uses within the source code the following Maven plugins: 

- maven-dependency-plugin:3.10.0
- maven-resource-plugin:3.5.0
- maven-jar-plugin:3.5.0 
- maven-assembly-plugin:3.8.0 
- maven-antrun-plugin:3.2.0 
- maven-source-plugin:3.4.0 
- build-helper-maven-plugin:3.6.0 

# Hints and Tips 

You can use the following maven properties to show details on validation, warnings and deprecations: 
 -Dmaven.plugin.validation=VERBOSE  -Dmaven.compiler.showWarnings=true -Dmaven.compiler.showDeprecation=true 

# Open points 

Following 'issues' are reported when building the plugin. 

## WARNING: deprecated classes and methods 
Following classes and methods are reported as deprecated: 

- org.apache.maven.plugins.annotations.Component in org.apache.maven.plugins.annotations
- getDependencyArtifacts() in org.apache.maven.project.MavenProject

## WARNING: some dependencies of Maven Plugins are expected to be in provided scope
The plugin:3.16.0:descriptor (default-descriptor) @ ace-maven-plugin reports that "some dependencies of Maven Plugins are expected to be in provided scope"- The plugin seems to check 'auto generated' pom files. 

Thus there is nothing we can currently do about the warnings. 

Only option would be to surpress the warnings; see the parameter <checkExpectedProvidedScope> of the descriptor mojo (https://maven.apache.org/plugin-tools/maven-plugin-plugin/descriptor-mojo.html). 

## org.apache.cxf:cxf-xjc-plugin:4.2.0
- Plugin depends on the deprecated Maven 2.x compatibility layer, which may not be supported in Maven 4.x

Comments/Reason: no update for the plugin available at the moment
