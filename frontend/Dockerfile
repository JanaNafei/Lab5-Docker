FROM node:24
WORKDIR /app
RUN npm create vite@latest . -- --template react 
RUN npm install
COPY src/App.jsx ./src/App.jsx
EXPOSE 5173
CMD ["npm","run","dev","--","--host","0.0.0.0"]