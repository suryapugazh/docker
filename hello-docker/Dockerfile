#base image
FROM node:20-alpine

#this is the directory where commands will be run, forward/ app is a standard convention
WORKDIR /app

#first '.' current dir on our machie and second '.' current dir within the container
COPY . .

#command to run
CMD node hello.js