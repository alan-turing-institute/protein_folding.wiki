### How to install and Deploy the Climber-Grasshopper Module

1. Clone or Download the repository. (climber-Grasshoper branch)
2. Sign up and Download the latest SimTK Climber for **Linux** from the [SimTK](https://simtk.org/projects/climber) website
4. Extract the contents of the downloaded Climber to the "Climber" folder inside the cloned repository
5. Download and install Docker 
6. Log in to dockerhub ```docker login```
** add credentials for climberapp
7. pull docker image ```docker pull climberapp/climber-test:latest```
8. run docker container ```docker run climberapp/climber-test:latest```
9. Mount RUN101 folder in the Climber/examples path in the container  ```docker run -v "%cd%\RUN101":/usr/src/Climber/examples/RUN101 -it climberapp/climber-test:latest bash```
10. add RUN101 folder with start and end states in examples
11. configure paths in grasshopper
