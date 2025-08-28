FROM node:22-alpine AS banana
WORKDIR /hakuna
COPY package*.json .
RUN npm ci && npm run build
COPY . .


FROM nginx:latest
COPY --from=banana /hakuna/dist /usr/share/nginx/html