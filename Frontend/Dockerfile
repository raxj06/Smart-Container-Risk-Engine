FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

# Build-time environment variable from docker-compose args
ARG VITE_API_URL=http://localhost:5000/api
ENV VITE_API_URL=$VITE_API_URL

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npx", "serve", "-s", "dist", "-l", "3000"]
