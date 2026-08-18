This is a fork of Hibernate with a few patches

Versions
--------

### 7.4.5.Servoy1
Based on 7.4.5.Final  
Includes 2 patches:
* [HHH-19742 Define optional imports for packages that are optionally loaded in the code](https://hibernate.atlassian.net/browse/HHH-19742)  
PR https://github.com/hibernate/hibernate-orm/pull/12373

* [HHH-20441 Add Service Loader Mediator manifest headers for OSGI](https://hibernate.atlassian.net/browse/HHH-20441) 
PR https://github.com/hibernate/hibernate-orm/pull/12451

Building
--------
To use the modified version of these libs, build using JDK25:
```
./gradlew -I publish-target.init.gradle :hibernate-core:clean :hibernate-core:publishAllPublicationsToLocalRemoteDirRepository :hibernate-community-dialects:clean :hibernate-community-dialects:publishAllPublicationsToLocalRemoteDirRepository :hibernate-vector:clean :hibernate-vector:publishAllPublicationsToLocalRemoteDirRepository
```

Upload the `hibernate-core`, `hibernate-community-dialects` and `hibernate-vector` jars to the Servoy maven repository.

