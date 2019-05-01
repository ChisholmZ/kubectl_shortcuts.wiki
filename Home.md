# Telhub Local Dev
## Windows Prerequisites 
### git bash
https://git-scm.com/downloads

### chocolaty 
chocolaty https://chocolatey.org/ 

## Install Docker
https://www.docker.com/

## Install maven  

### Windows
`choco install maven`

### Linux
`sudo apt-get install mvn`

## Make sure you haave the right Java Version
jdk1.8.0_xxx is what we are looking for

### Setup Java Path
`vi ~/.profile` 

Paste the following in vi replacing *PATH_TO_JAVA* with the path to the jdk 
i.e. windows is */c/Program\ Files/Java/jdk1.8.0_201*
```JAVA_HOME=PATH_TO_JAVA 
PATH=$PATH:$HOME/bin:$JAVA_HOME/bin 
export JAVA_HOME 
export JRE_HOME 
export PATH 
``` 

## Install Helm

### Windows
`choco install kubernetes-helm`

### Linux
`sudo apt-get install kubernetes-helm`

### both
`helm init`
 

 