ssh -i {} ubuntu@141.142.168.30
sudo apt-get upgrade

# java8
# http://askubuntu.com/questions/521145/how-to-install-oracle-java-on-ubuntu-14-04
sudo apt-add-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

#configure maven and git
sudo apt-get install git maven screen

git clone https://github.com/digital-antiquity/skope.git


# set default version of java
http://askubuntu.com/questions/315646/update-java-alternatives-vs-update-alternatives-config-java
sudo update-alternatives --config java
sudo update-alternatives --config javac

# get maven dependencies running and make sure we're compiling
mvn clean compile

# index and setup the tiles
mvn clean compile verify

# run jetty
git pull; mvn clean compile jetty:run
