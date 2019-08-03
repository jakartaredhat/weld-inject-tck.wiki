# TCK Results for the Jakarta Dependency Injection 1.0 Release

- [*] Organization Name ("Organization") and, if applicable, URL\
  Red Hat, Inc., http://redhat.com
- [*] Product Name, Version and download URL (if applicable)\
Weld 2.4.8.Final, https://weld.cdi-spec.org/download/
- [*] Specification Name, Version and download URL\
 Jakarta Dependency Injection 1.0
- [*] TCK Version, digital SHA-256l fingerprint and download URL\
http://download.eclipse.org/ee4j/cdi/jakarta.inject-tck-1.0-bin.zip, b679bac9b1057df894753892a880ba6ade530607dd811157106ed767aa26481f
- [*] Public URL of TCK Results Summary\
https://github.com/jakartaredhat/weld-inject-tck/wiki
- [*] Java runtime used to run the implementation\
OpenJDK Runtime Environment (AdoptOpenJDK)(build 1.8.0_212-b03)
- [*] Summary of the information for the certification environment, operating system, cloud,\
iMacPro, OSX 10.14.4
- [*] By checking this box I acknowledge that I accept the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [*] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

## Jakarta Dependency Injection TCK 1.0, Weld 3.1.1.Final
[source,bash]
----
starksm@weld-inject-tck>mvn test
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------< org.weld:weld-inject-tck-runner >-------------------
[INFO] Building Weld Jakarta Dependency Injection TCK Runner 1.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ weld-inject-tck-runner ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /home/starksm/Dev/JakartaEE/weld-inject-tck/src/main/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ weld-inject-tck-runner ---
[INFO] No sources to compile
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ weld-inject-tck-runner ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] Copying 1 resource
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ weld-inject-tck-runner ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-dependency-plugin:3.1.1:unpack (unpack) @ weld-inject-tck-runner ---
[INFO] Configured Artifact: jakarta.inject:jakarta.inject-api:1.0:jar
[INFO] Configured Artifact: jakarta.inject:jakarta.inject-tck:1.0:jar
[INFO] jakarta.inject-api-1.0.jar already unpacked.
[INFO] jakarta.inject-tck-1.0.jar already unpacked.
[INFO] 
[INFO] --- maven-surefire-plugin:3.0.0-M3:test (default-test) @ weld-inject-tck-runner ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running org.jboss.weld.atinject.tck.JakartaDependencyInjectTCK
Jul 31, 2019 6:02:41 AM org.jboss.weld.bootstrap.WeldStartup <clinit>
INFO: WELD-000900: 3.1.1 (Final)
Jul 31, 2019 6:02:41 AM org.jboss.weld.bootstrap.WeldStartup startContainer
INFO: WELD-000101: Transactional services not available. Injection of @Inject UserTransaction not available. Transactional observers will be invoked synchronously.
Jul 31, 2019 6:02:42 AM org.jboss.weld.environment.se.WeldContainer fireContainerInitializedEvent
INFO: WELD-ENV-002003: Weld SE container e1d90074-3773-4558-a65d-5678ff5a2419 initialized
[INFO] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.515 s - in org.jboss.weld.atinject.tck.JakartaDependencyInjectTCK
Weld SE container e1d90074-3773-4558-a65d-5678ff5a2419 shut down by shutdown hook
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  2.402 s
[INFO] Finished at: 2019-07-31T06:02:42-07:00
[INFO] ------------------------------------------------------------------------
----

## Jakarta Dependency Injection TCK 1.0, Weld 2.3.8.Final
[source,bash]
----
Scotts-iMacPro:rh-weld-inject-tck starksm$ mvn test
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------< org.weld:weld-inject-tck-runner >-------------------
[INFO] Building Weld Jakarta Dependency Injection TCK Runner 1.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ weld-inject-tck-runner ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /Users/starksm/Documents/RedHat/JakartaEE/JakartaEE8/rh-weld-inject-tck/src/main/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ weld-inject-tck-runner ---
[INFO] No sources to compile
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ weld-inject-tck-runner ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /Users/starksm/Documents/RedHat/JakartaEE/JakartaEE8/rh-weld-inject-tck/src/test/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ weld-inject-tck-runner ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-surefire-plugin:3.0.0-M3:test (default-test) @ weld-inject-tck-runner ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running org.jboss.weld.atinject.tck.JakartaDependencyInjectTCK
Jul 25, 2019 12:22:48 PM org.jboss.weld.bootstrap.WeldStartup <clinit>
INFO: WELD-000900: 2.4.6 (Final)
[INFO] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.34 s - in org.jboss.weld.atinject.tck.JakartaDependencyInjectTCK
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  2.006 s
[INFO] Finished at: 2019-07-25T12:22:48-07:00
[INFO] ------------------------------------------------------------------------
----
