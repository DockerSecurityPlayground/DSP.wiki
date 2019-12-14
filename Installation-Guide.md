**1 - Clone Docker Security Playground from GitHub**

If you haven't installed Git, open a shell and type  : _sudo apt-get install git_

Clone DSP repository with : _git clone https://github.com/giper45/DockerSecurityPlayground.git_

A repository with DSP has now been created in your main folder ( root/DockerSecurityPlayground )

**2 - Install prerequisites libraries**

_sudo apt install nodejs_

_sudo apt install docker.io_

_sudo apt install npm_

If you are on Kali Linux you may already have g++ installed and build-essentials, so the following cmd may be useless.

_sudo apt install g++_

_sudo apt-get update_

_sudo apt-get install build-essential_

**3 - Install Docker Compose and mydockerjs API**

 Download the Docker Compose binary into the /usr/local/bin directory

_sudo curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose_

Apply executable permissions to the Compose binary

_sudo chmod +x /usr/local/bin/docker-compose_

Download mydockerjs API, a javascript utility library for docker and docker-compose, it provides a simple javascript wrapper in order to execute docker commands and an api in order to use Docker with a node server.

_npm install --save mydockerjs_

**4 - Install NPM libraries and start**

Go in DSP directory

_cd DockerSecurityPlayground_

Open a shell and install the packages required with npm

_npm install express_

_npm install body-parser_

_npm install update_

_npm run update_

_npm install ws_

The following cmd will start the application :

_npm start_

DSP is running on your machine. Now open any browser and go to http://localhost:8080 to be sure all went well.

**5 - Last measures**

This last section shows how to add a docker repo and configure docker to autolaunch on startup (otherwise you will get a socket error when you launch "npm start" since the first time).

- Add Docker repo 

_sudo apt-get install -y apt-transport-https ca-certificates_

_sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D_

_cat > /etc/apt/sources.list.d/docker.list <<'EOF'_

_deb https://apt.dockerproject.org/repo debian-stretch main_

Now close the file created with "cat" typing  : EOF

_sudo apt-get update_

- Configure Docker user group permissions

_sudo groupadd docker_

_sudo gpasswd -a ${USER} docker_

_sudo service docker restart_

- Set Docker to auto-launch on startup

_sudo systemctl enable docker_


