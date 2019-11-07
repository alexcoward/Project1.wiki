### For Project1 we have chosen to host a DevOps centered application called Artifactory

Artifactory is an advanced Binary Repository Manager for use by build tools (like Maven and Gradle), dependency management tools (like Ivy and NuGet) and build servers (like Jenkins, Hudson, TeamCity and Bamboo). 

Repository managers serve two purposes: they act as highly configurable proxies between your organization and external repositories and they also provide build servers with a deployment destination for your internally generated artifacts.

More information is available here: [Artifactory](https://jfrog.com/artifactory/)

For information about the installation of Artifactory look here: [Artifactory Installation](https://www.jfrog.com/confluence/display/RTF/Installing+Artifactory)

### Important information about our Artifactory deployment

1. Our version of Artifactory is `6.13.1` located in the path `/opt`
2. Artifactory runs on port 8081 by default
3. We proxy HTTP requests from port 80 through Apache2 to Artifactory's bundled Tomcat server
4. We also use the Apache2 rewrite module to redirect/rewrite requests for documentRoot to `teamaerialcsun.gq/artifactory`
`www.teamaerialcsun.gq/artifactory`
5. Artifactory requires enabling sticky sessions on the application load balancer for session management
