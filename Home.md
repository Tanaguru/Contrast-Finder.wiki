Welcome to the Contrast-Finder wiki!

# Why another contrast tool ?

Just to **provide contrast solutions** !

All tools just tell you whether the contrast is good or not, which is fine... but insufficient. Webdesigners / webdevelopers need to easily have a good contrast. That's the purpose of Contrast-Finder

# Howto build

Tested on Linux Ubuntu 12.04 LTS

    git clone https://github.com/Tanaguru/Contrast-Finder.git
    cd Contrast-finder
    mvn clean install
    sudo cp color-finder-webapp/target/contrast-finder-webapp-1.0-SNAPSHOT.war /var/lib/tomcat6/webapps/
    sudo invoke-rc.d tomcat6 restart

Contrast-finder should be available at [http://localhost:8080/contrast-finder-webapp-1.0-SNAPSHOT/](http://localhost:8080/contrast-finder-webapp-1.0-SNAPSHOT/)

# Other tools

[[Other contrast tools]]