## Summary
**This lab is about setting up Docker01**
****
First I set up the network configurations in */etc/netplan/00-installer-config.yaml* and also set up the hostname. Then I set up the DNS records in server manager in AD01 through MGMT

I also set up the **michael** user and gave it sudo privileges
****
Then I installed Docker on docker01 with the following commands: <br>
**sudo apt install apt-transport-https ca-certificates curl software-properties-common** <br>
*Installs a few prerequisite packages that let "apt" use packages over HTTPS*

**curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -** <br>
*Adds the GPG key for the official Docker repository to your system*

**sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"** <br>
*Adds the Docker repository to APT sources*

**apt-cache policy docker-ce** <br>
*Just checks if the installation will be from the Docker repository instead of the Ubuntu one*

**sudo apt install docker-ce** <br>
*installs Docker*
****
"**systemctl status docker**" to check if it is running <br>

"**sudo docker version**" to check the version of docker <br>

"**sudo docker run hello-world**" for deliverable 4 <br>

"**docker-compose --version**" for deliverable 5 <br>

"**sudo docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS**" for deliverable 6 <br>
<br>
Deliverable 7 Commands:<br>
1: **cat /etc/lsb-release**<br>
2: **echo "Current Kernal is: $(uname -a)"**<br>
3: **sudo docker run -it archlinux /bin/uname -a**<br>

<br>

**docker run -d -P docker/getting-started** to pull a nunch of stuff from *docker/getting-started*<br>

**docker ps** will show the port we need to connect to through a web browser (32768 in my case)<br>

Then I navigated to *hostname*:*port* through the web browser on chrome (*docker01-michael:32768* in my case) <br>

**If it doesn't connect, maybe try installing firewall and adding the port to firewall-cmd, and then reloading firewall-cmd**<br>

Stop the testapp afterwards<br>
****
**Deliverable 10 Requirements:**<br>
Create a wordpress directory with *mkdir* and switch to it using *cd*<br>

Create a compose file called *docker-compose.yml* with nano<br>

Copy all the compose.yaml code from the github link https://github.com/docker/awesome-compose/tree/master/wordpress-mysql
<br>

Post that code into the docker-compose.yml file<br>

Run the command **docker-compuse up -d** to get it started<br>

**docker ps** to get the docker website thing back up<br>

Fill out all the information how you please<br>

Screenshot dashboard part I think
****

|Commands||
|-|-|
|||