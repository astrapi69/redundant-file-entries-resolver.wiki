Welcome to the redundant-file-entries-resolver wiki!


How to run the profile prepare-release-resources with 8 threads from the cli:

```bash
mvn -Pprepare-release-resources -B -X -e -Dmaven.test.skip=true -DskipTests --threads 8 clean install antrun:run
```

