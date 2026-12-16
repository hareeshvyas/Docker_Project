FROM node:24.23.0
# Set the working directory inside the container /app 
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
#Environment=REDIS_HOST=<REDIS-SERVER-IPADDRESS>
#Environment=CATALOGUE_HOST=<CATALOGUE-SERVER-IPADDRESS>
#Environment=CATALOGUE_PORT=8080
ENV CATALOGUE_HOST="catalogue"\
    CATALOGUE_PORT=8080\
    REDIS_HOST="redis"
#ExecStart=/bin/node /app/server.js
CMD ["node", "server.js"]