Welcome to the redundant-file-entries-resolver wiki!

How to create the DuplicateFilesFinder.exe file:

On linux you have to install launch4j and run it with the config-file '/redundant-file-entries-resolver/dist/launch4j/launch4j-linux.xml'. Before you launch you have to adapt the path for the tag jar and outputfile to your project path.

How to run the profile prepare-release-resources with 8 threads from the cli:

```bash
mvn -Pprepare-release-resources -B -X -e -Dmaven.test.skip=true -DskipTests --threads 8 clean install antrun:run
```

This will create target dir the jar file DuplicateFilesFinder.jar that contains the installer. The jar file DuplicateFilesFinder.jar must be set as executable(in unix) for start the installer.

