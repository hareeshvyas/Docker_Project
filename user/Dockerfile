FROM node:24.23.0
# Set the working directory inside the container /app 
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
#Environment=MONGO_URL="mongodb://<MONGODB-SERVER-IPADDRESS>:27017/catalogue"
#Environment=REDIS_URL="redis://<REDIS-SERVER-IPADDRESS>:6379"
ENV MONGO_URL="mongodb://mongodb:27017/users"\
    REDIS_URL="redis://redis:6379"
#ExecStart=/bin/node /app/server.js
CMD ["node", "server.js"]