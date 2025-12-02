# practice
for docker commands
create a js file and docker file in a folder
contents in the docker file are:
FROM node:16-alpine
WORKDIR /app
COPY file.js /app
CMD ["node","file.js"]
----------
open the powershell and go the your folder location using cd
docker build -t nameofapp .
docker run nameofapp
docker ps
docker login
docker tag nameofapp sumath/nameofapp
docker push sumath/nameofapp
docker ps -a
docker rm container id
docker rmi sumath/nameofapp
docker pull sumath/nameofapp
docker run sumath/nameofapp
docker logout
------------------------------------------
