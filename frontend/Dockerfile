FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
# RUN npm run build

EXPOSE 5173

CMD ["npm", "start"]



# Second Stage
# FROM nginx:latest

# COPY ./nginx/nginx.conf /etc/nginx/conf.d/default.conf