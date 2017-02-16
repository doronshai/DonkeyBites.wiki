    sudo apt-key adv \
                   --keyserver hkp://ha.pool.sks-keyservers.net:80 \
                   --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
    echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list
    sudo apt-get update -yy
    sudo apt-get install -yy default-jre default-jdk apt-transport-https ca-certificates
    sudo apt-get install -yy linux-image-extra-$(uname -r) linux-image-extra-virtual
    sudo apt-get install -yy docker-engine

    sudo service docker start
    sudo usermod -aG docker $(whoami)