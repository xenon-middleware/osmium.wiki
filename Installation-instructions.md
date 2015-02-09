## How to install Osmium as a system daemon on Ubuntu Linux 14.04.1:

    sudo aptitude install default-jdk maven
    sudo mkdir -p /usr/local/src
    sudo mkdir -p /usr/local/etc
    sudo mkdir -p /usr/local/share/osmium
    sudo useradd -d /usr/local/share/osmium osmium
    sudo chown -R osmium:osmium /usr/local/share/osmium
    cd /usr/local/src
    sudo git clone https://github.com/NLeSC/osmium
    sudo chown -R osmium:osmium osmium
    cd Osmium
    osmium$ mvn package
    osmium$ cp joblauncher.yml-dist osmium.yml
    osmium$ chmod 0600 osmium.yml
    osmium$ vim osmium.yml
    #Set osmium configuration
    osmium$ cp target/osmium-3.0.1.jar /usr/local/share/osmium/
    osmium$ cd /usr/local/share/osmium
    osmium$ ln -s /usr/local/share/osmium/osmium-3.0.1.jar osmium.jar
    osmium$ ln -s /usr/local/share/osmium/osmium-3.0.1.jar osmium-3.jar
    osmium$ exit
    sudo mv osmium.yml /usr/local/etc/
    sudo vim /usr/local/bin/osmium
    #!/bin/bash

    JAVA=/usr/bin/java
    JAR=/usr/local/share/osmium/osmium.jar
    CONF=/usr/local/etc/osmium.yml
    exec $JAVA -jar $JAR server $CONF

    sudo chmod +x /usr/local/bin/osmium
 
    sudo vim /etc/init/osmium.conf
    #
    #!upstart
    description "Osmium/Xenon Server"

    env USER=osmium

    start on startup
    stop on shutdown

    respawn

    exec start-stop-daemon --start --make-pidfile --pidfile /var/run/osmium.pid --chuid $USER --exec /usr/local/bin/osmium >> /var/log/osmium.log 2>&1

## For external access

To get access to a cluster, proper credentials need to be created.

    sudo su osmium
    ssh-keygen
    cat .ssh/id_rsa.pub
    # Copy the id to the intended cluster.
