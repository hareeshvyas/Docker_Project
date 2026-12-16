FROM node:24.23.0
# Set the working directory inside the container /app 
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
CMD ["node", "server.js"]