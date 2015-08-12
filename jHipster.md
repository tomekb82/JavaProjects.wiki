https://jhipster.github.io/

0. 

$ sudo chown -R tomek /usr/local/

1. Install Yeoman

        sudo apt-get install nodejs-legacy  (optional)
        npm install -g yo
        npm install -g generator-jhipster

2. Create an application 

        yo jhipster
        mvn spring-boot:run

3. Client side reload

        grunt serve

4. Add an entity

        yo jhipster:entity foo

5. Run in production 

        mvn -Pprod package
        cd target/
        java -jar jhipster-0.0.1-SNAPSHOT.war --spring.profiles.active=prod
        
    