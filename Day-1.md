VM Public IP :40.118.190.154
Username : sudipseth Password: Kolkata@2021

how to install java

apt-get update
apt install default-jdk
java --version

https://github.com/gopal1409/ErricssonJenkins/blob/main/Jenkins%20INstallation

How to install Jenkins in ubuntu
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
    /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
systemctl status jenkins

Jenkins url - http://40.118.190.154:8080/
Jenkins : initialAdminPassword
6c8ead6a44264741b4b9bfac5c20efcd

Admin credetials: admin /admin123

How to install maven
apt install maven
mvn --version

Execute the jar file

echo "**********************"
echo "Deploying Jar File"
echo "***********************"

java -jar /var/lib/jenkins/workspace/maven-project/target/my-app-1.0-SNAPSHOT.jar


target/surefire-reports/*.xml

Store artifacts
target/*.jar

https://github.com/jenkins-docs/simple-java-maven-app.git

-- Gopal Jenkins Credentials
http://104.211.1.210:8080/
gopal / hetal123
