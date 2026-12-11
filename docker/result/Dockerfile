FROM node:22-bookworm-slim

ENV NODE_ENV=production

WORKDIR /app

COPY application/result/package.json application/result/package-lock.json ./

RUN npm ci --omit=dev

COPY application/result/ .

EXPOSE 4000

USER node

CMD [ "node", "server.js" ]