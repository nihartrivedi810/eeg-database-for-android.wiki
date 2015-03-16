* Clone the repository.
* Install **maven 3.2.1**.
* Use [sdk deployer](https://github.com/simpligility/maven-android-sdk-deployer) to install the components of android sdk into maven repository. Setting up environment variable **ANDROID_HOME** is required. 
* Run the command **mvn install** in the sdk deployer directory. All android API levels must be downloaded. For api level specific build command **mvn install -p** along with a version number.
* Go to project directory and run the command **mvn clean package**.
* Successful build will result in generation of .apk file in the target folder in the project directory.
