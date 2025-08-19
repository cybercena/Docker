## hosting Static site using docker
1. Download the source code using:
 ``git clone https://github.com/cybercena/Docker.git``

2. Go to directory using : ``cd static-site``

3. Build image using docker : ``docker build -t <imagename> .``
![alt text](/assets/docker1-1.png)

4. Check if the images was build or not by using : ``docker images`` , if you see the name of image that means it is ready to run .
![alt text](/assets/docker1-2.png)
![alt text](/assets/docker1-3.png)
5. Run the image to make container : ``run -d -p 8080:80 <imagename> ``

6. Check the running container : ``docker ps``

7. Go to browser and visit :``localhost:8080``

![alt text](/assets/docker1-4.png)