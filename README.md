# To run the project

1. Set your terminals working dir to the root directory of the project. If you don't know how, see this [cheatsheet](https://terminalcheatsheet.com/). If that's not enough, search "Basic terminal navigation guide" in your favourite search engine.
2. Run `mvn clean install`
3. Run `mvn exec:exec`

# To Start A New Project.

1. `mvn archetype:generate`.
2. Type `maven-archetype-quickstart`.
3. Select whichever matches `org.apache.maven.archetypes:maven-archetype-quickstart`.
4. Fill out the groupId and artifactId.\
    `groupId` Sets the group ID for your project (usually your organization or domain).\
    `artifactId` Sets the artifact ID (the name of your project directory and JAR).\
    Example of each: `groupId: dk.sdu.se4.group1` `artifactId: my-project-name`
5. Press enter to accept default to the rest.

OR

Run the following command 
``` ps
mvn archetype:generate -DgroupId="dk.sdu.se4.groupX" -DartifactId="my-project-name" -DarchetypeArtifactId="maven-archetype-quickstart" -DarchetypeVersion="1.5" -DinteractiveMode="false"
```

After running the Maven archetype command, your project structure should look like this:

```
my-project/
├── .mvn/
├── src/
└── pom.xml
```
6. Delete the `src/` folder.
```
my-project/
├── .mvn/
├── src/   <-- This one
└── pom.xml
```
7. In your root `pom.xml`, replace everything from line 11 onward with lines 28–236 from [reference-project/pom.xml](/reference-project/pom.xml).


## To Create New Modules/Components

1. Make sure your terminal is in the correct working directory (Inside the java projects folder).
2. Run the same command from starting a new project, except now the `artifactId` should be the name of your new module.

``` ps
mvn archetype:generate -DgroupId="dk.sdu.se4.groupX.modulename" -DartifactId="MyModuleName" -DarchetypeArtifactId="maven-archetype-quickstart" -DarchetypeVersion="1.5" -DinteractiveMode="false"
```

3. Remove lines 15–93 from your new module's `pom.xml`.
4. Add the following property.
```xml
<packaging>jar</packaging>
```
5. Create the `module-info.java` file for your newly created module.
```
my-project/
├── .mvn/
├── MyModule/
│   └── src/
│       └── main/
│           └── java/
│               ├── ...
│               └── module-info.java   <-- This one
└── pom.xml
```
6. Define the `module-info.java`.
```java
module MyModule { // The name should match what you named your module in step 2.

}
```

## Common Maven Commands

- Compile: `mvn install`
- Clean build files: `mvn clean`
- Clean & compile: `mvn clean install`
- Run project: `mvn exec:exec`
