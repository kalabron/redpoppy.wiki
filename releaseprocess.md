###Versioning
* MCVERSION-MAJORMOD.MAJORAPI.MINOR.PATCH

###To prep for a release
* Update mod version in REFERENCE class
* Update build.gradle file
* Update archivesBaseName
* Update version
	
###To build the mod,
* run gradlew build. This will output a file in build/libs with the name[archivesBaseName]-[version].jar. 
