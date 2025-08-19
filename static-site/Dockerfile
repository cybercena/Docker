#selecting the base image as ubuntu
FROM ubuntu:22.04

#installing nginx server
RUN apt-get update 
RUN apt-get install -y nginx
#removing temporary package list downloaded during apt-get
RUN rm -rf /var/lib/apt/lists/*

#set working directory for site files
WORKDIR /var/www/html

#removing default index.html
RUN rm -rf ./*

#Copying static sites into container
COPY ./2135_mini_finance/ .

#expose port 80 for http
EXPOSE 80

#run nginx in the foreground 
CMD ["nginx", "-g", "daemon off;"]

