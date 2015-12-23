###Versioning
* MCVERSION-MAJOR.MINOR.PATCH

###To prep for a release
* Update mod version in REFERENCE class
* Update build.gradle file
* Update archivesBaseName
* Update version
* Update Changelog
	
###To build the mod,
* run gradlew build. This will output a file in build/libs with the name[archivesBaseName]-[version].jar. 

###Testing
* Quick test from a clean Minecraft Install
* Formal test from a server environment

###Post Steps
* Update the repository and tag the version
* Update Github wiki



