FROM node:24
WORKDIR /app
RUN npm install express mysql2 cors body-parser csv-writer
COPY ./server.js .
RUN mkdir data
EXPOSE 3000
CMD ["node","server.js"]