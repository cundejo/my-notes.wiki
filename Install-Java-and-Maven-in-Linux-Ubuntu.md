# Step 1: Update your server
First, update your system to the latest stable version by running the following command:
```
sudo apt-get update -y
sudo apt-get upgrade -y
```

# Step 2: Install Java

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update -y
sudo apt-get install oracle-java8-installer
```
Verify the Java version by running the following command:

`java -version`

Output:

```
java version "1.8.0_91"
Java(TM) SE Runtime Environment (build 1.8.0_91-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)
```

# Step 3: Install Apache Maven
You can download the latest stable version of Apache Maven from its official website, otherwise you can download it directly with the following command:

```
cd /opt/
wget http://www-eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
```

Once the download has completed, extract the downloaded archive.

`sudo tar -xvzf apache-maven-3.3.9-bin.tar.gz`

Next, rename the extracted directory.

`sudo mv apache-maven-3.3.9 maven `

# Step 4: Setup environment variables
Next, you will need to setup the environment variables such as M2_HOME, M2, MAVEN_OPTS, and PATH.

Put this on your bashrc file (or other *rc according your terminal):

```
export M2_HOME=/opt/maven
export PATH=${M2_HOME}/bin:${PATH}
```

Once everything has been successfully configured, check the version of the Apache Maven.

`mvn --version`
