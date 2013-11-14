Tested on Linux Ubuntu 12.04 LTS

## Prerequesites

* Tomcat
* Maven

## Howto actually build

    git clone https://github.com/Tanaguru/Contrast-Finder.git
    cd Contrast-finder
    mvn clean install
    sudo cp color-finder-webapp/target/contrast-finder-webapp-1.0-SNAPSHOT.war /var/lib/tomcat6/webapps/
    sudo mkdir /var/log/color-finder/
    sudo touch /var/log/color-finder/color-finder.log
    sudo chown -R tomcat6 color-finder/
    sudo invoke-rc.d tomcat6 restart

Contrast-finder should be available at [http://localhost:8080/contrast-finder-webapp-1.0-SNAPSHOT/](http://localhost:8080/contrast-finder-webapp-1.0-SNAPSHOT/)
