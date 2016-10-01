# Installing Docker

Check the Docker [install page](https://docs.docker.com/engine/installation/) to install Docker on your machine

# Installing Jenkins with Gradle and Android SDK

- When docker has been installed on your machine. Download the Dockerfile from [this repository](https://github.com/tuannha/Docker-Jenkins-Android).

- Build the downloaded Dockerfile with the following command
```
docker build -t jenkins .
```
- When the Dockerfile has been properly built, start the Jenkins server by
```
docker run -d --name jenkins -p 8080:8080 jenkins
```
- Open your web browser, type: [http://localhost:8080](http://localhost:8080) you will see the Jenkins landing page. If this is the first time, you will be asked for the initialAdminPassword. This can be achieve by typing
```
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
- Install the plugin of your needs (or simply try the default recommended plugins by Jenkins).

- **Note**: by default, the jenkins homepage will be configured at [http://localhost:8080](http://localhost:8080). You can change it to your domain. The default webhook for Github is [http://localhost:8080/github-webhook/](http://localhost:8080/github-webhook/).

# Assembling an Android Gradle project with Jenkins

## Configuring environment for Jenkins-Gradle

- Go to **Manage Jenkins** > **Global Tool Configuration**. Scroll down to **Gradle** section, click **Add Gradle** and type:

![Jenkins-Gradle setting](http://i.imgur.com/MutDNy9.png)

## Creating an Android project for Jenkins

- Go back Jenkins homepage, click on **New item** and then create a new project
![Freestyle project](http://i.imgur.com/B5McA4S.png)

- On the **general** section of the project, click on **Github project** check-box and type your project links on Github. Here I use my example project which is located [here](http://i.imgur.com/LZWfWmY.png)

![Github link](http://i.imgur.com/LZWfWmY.png)

- At the **Source Code Management** section, also tick on the Git checkbox. You might also need to provide proper credential to access your project 

![source code management](http://i.imgur.com/EHILZ3U.png)

- Scroll down to **Build trigger** section, choose at your need. If you want to build the project automatically when there is a change on the project, tick at **Build when a change is pushed to GitHub**. However, you need to provide the proper webhook to your Github project. The detailed tut for creating webhook for Jenkins is [here](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Plugin)

- At the **Build** section, choose Invoke Gradle script (or Maven, Ant ...). 
![Gradle script](http://i.imgur.com/ikkEqLV.png)

- Save the project. You will be redirected to the Project homepage, click on **Build Now** button. The first build will be quite slow, but the next builds will be much faster.

# Sending notification messages when the build trigger is called

# Installing Jenkins CI apps on slack

- Open your slack page, go to **Apps & integrations** page. Find **Jenkins CI** app and install it

![Jenkins CI](http://i.imgur.com/a2o2qYI.png)

- Go to **Jenkins CI** apps management page, Add a new configuration

![new config](http://i.imgur.com/BvKIKeD.png)

- Choose the channel of your need, and click **Add Jenkins CI Integration**

![select channel](http://i.imgur.com/T5Lyh6A.png)

- Scroll down to the Token section, copy the text generated

# installing slack plugin on Jenkins and integrate it to your project

- Go to **Manage Jenkins** > **Manage Plugins**, find and install **Slack Notification Plugin**

- Go back to **Manage Jenkins** > **Configure System**. Scroll down to **Global Slack Notifier Settings**. Enter the requested value. Note that the token is generated in the previous step

- Go back to your created project home page. click **Configure** scroll down to **Post-build Actions** choose **Slack notifications** and then choose what you want to be notified. 

![config slack status](http://i.imgur.com/x4zmd3B.png)

- Save the project and build the project again. Check your slack messages 

![slack messages](http://i.imgur.com/qIDk3hw.png)