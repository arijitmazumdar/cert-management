# syntax=docker/dockerfile:1
FROM node:latest as builder

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm install

COPY . .

RUN npm run build --prod

FROM nginx:alpine

COPY --from=builder /app/dist/frontend /usr/share/nginx/html

# Expose port for the Angular application
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
