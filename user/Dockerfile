FROM node:20.20.2-alpine3.23 as builder
WORKDIR /app 
COPY package.json .
COPY *.js .
RUN npm install 




FROM node:20.20.2-alpine3.23
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/users" \
#     REDIS_URL='redis://redis:6379'
WORKDIR /app
EXPOSE 8080
COPY --from=builder /app /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
USER roboshop
CMD ["server.js"]
ENTRYPOINT ["node"]

# FROM node:20
# WORKDIR /app 
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/users" \
#     REDIS_URL='redis://redis:6379'
# EXPOSE 8080
# COPY package.json .
# COPY *.js .
# RUN npm install 

# CMD ["node","server.js"]
       
  