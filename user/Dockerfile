FROM node:20
WORKDIR /app 
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/users" \
    REDIS_URL='redis://redis:6379'
EXPOSE 8080
COPY package.json .
COPY *.js .
RUN npm install 

CMD ["node","server.js"]
       
  