# Stage 1: Build Angular application
FROM node:16.20.2 AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build -- --configuration production

# Stage 2: Serve Angular using Nginx
FROM nginx:alpine

COPY --from=build /app/dist/angular6-springboot-client /usr/share/nginx/html

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
