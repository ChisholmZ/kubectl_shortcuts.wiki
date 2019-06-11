# Setup
## Mac Prerequisites
## homebrew
https://brew.sh/

## Windows Prerequisites 
### git bash
https://git-scm.com/downloads

### chocolaty 
https://chocolatey.org/ 

## Install Docker
https://www.docker.com/

## Install maven  

### Mac
`brew install maven`

### Windows
`choco install maven`

### Linux
`sudo apt-get install mvn`

## Make sure you haave the right Java Version
jdk1.8.0_xxx is what we are looking for

### Setup Java Path
in bash type `vi ~/.profile` and paste the following in vi replacing *PATH_TO_JAVA* with the path to the jdk 
i.e. windows is */c/Program\ Files/Java/jdk1.8.0_201*

```JAVA_HOME=PATH_TO_JAVA 
PATH=$PATH:$HOME/bin:$JAVA_HOME/bin 
export JAVA_HOME 
export JRE_HOME 
export PATH 
``` 

## Install Helm

### Mac
`brew install kubernetes-helm`

### Windows
`choco install kubernetes-helm`

### Linux
`sudo apt-get install kubernetes-helm`

### both
`helm init`

## Add this repo to your path
in bash type `vi ~/.profile` and paste the following.

```PATH=$PATH:PATH_TO_THIS_REPO```

### Copy `ks_config.sh.sample` to `ks_config.sh`
modify the *MAIN_DIR* to the directory where your telhub repos reside. 

```#path to telhub repos
MAIN_DIR=~/telhub
#path to devops repo
DEVOPS=${MAIN_DIR}/devops
#path to helm charts
CHARTS=${DEVOPS}/helm-charts
# local docker namespace
NAMESPACE='local'
# local docker context
CONTEXT='local'
# if windows use the following else remove winpty
DOCKER='winpty docker'
```

## Config Context
In the devops repo, copy *dev-telhub* to *local* and change the *secrets/secrets.yaml* and *config/config.yaml* to fit your needs. 

In your bash program type `config_context create`

## Update Context
Any time you change the *secrets.yaml* or *config.yaml* run `config_context` to update the context values in your local namespace and then rebuild the pod(s) that it affects.

# Local Database 

To use a local database you can install mysql / mariadb on your system. Use `ipconfig` (windows) or `ifconfig` (Mac, *NIX) to find your ip address. Put this ip address in your *config.yaml* and run `config_context` 

# Local SQS with eleasticmq

Checkout the following repo, build the pod and use `kubectl get service` to see the service and get the cluseter ip to set the urls in your config.yaml
 
https://github.com/ChisholmZ/eleasticmq 

## Build Pod
In your terminal, go to the directory for the service that you would like to build and type `build_pod`

use `kg` to see the pods that have been built

use `dk b` to bash into the pod `dk root` will bash into the root user

other commands and shortcuts can be found in the [README](https://github.com/ChisholmZ/kubectl_shortcuts#readme) of this repo