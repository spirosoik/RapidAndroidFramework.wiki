## Run tests

There is a folder which is called scripts. You can use these shell scripts to run the tests. Folder includes
* ```run-circleci.sh``` which is used to run the tests via CircleCI 
* ```run-tests-fast.sh``` which is used to run the tests fast locally via Terminal. This also includes a coverage testing Report which is based on JaCoCo. If you don't want to run a coverage testing you can remove ```:app:jacocoTestReport``` from the script. 

## Coverage testing

[JaCoCo](http://www.eclemma.org/jacoco/) is a Java Code Coverage Library which I have integrated as a gradle task into the app's ```build.gradle``` in order to generate such coverage reports. You can run only ```./gradlew :app:jacocoTestReport``` (or via Android studio in the left side menu for Gradle tasks) to generate such reports.

If you run the ```run-tests-fast.sh``` the reports will be generated into project folder under the directory ```build``` as a local webpage ```index.html``` (there is a message with the full path when the running process of the script stops). 

If you want, you can define the destination folder [here](https://github.com/GR8-LLC/android/blob/master/build.gradle#L51) 