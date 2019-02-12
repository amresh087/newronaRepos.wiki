**Step.1**

sudo apt update

**Step.2**

sudo apt install openjdk-8-jdk

**Step.3**

wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -

**Step.4**

sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

**Step.5**

sudo apt update

**Step.6**

sudo apt install jenkins