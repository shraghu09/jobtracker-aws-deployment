
# Stage 1: Build React application
FROM node:20-alpine AS build

WORKDIR /app

# Install available Alpine security updates
RUN apk upgrade --no-cache

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build


# Stage 2: Nginx runtime
FROM nginx:alpine

# Install available Alpine security updates
RUN apk upgrade --no-cache

RUN rm /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
