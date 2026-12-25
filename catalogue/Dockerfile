FROM node:24-alpine3.23 AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY *.js .


FROM node:24-alpine3.23

WORKDIR /app

RUN apk upgrade --no-cache

EXPOSE 8080

COPY --from=builder --chown=node:node /app /app

ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"

USER node

CMD ["node", "server.js"]