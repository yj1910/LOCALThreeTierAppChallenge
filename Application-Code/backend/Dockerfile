FROM node:14   
#official image use in docker

WORKDIR /usr/src/app  
 #set working dir

COPY package*.json ./   
#copy package files

RUN npm install       
  # install dependencies

COPY . .                
 # copy application code

CMD ["node", "index.js"] 
#start application