#build stage
FROM node:22-alpine AS build

WORKDIR /frontend-app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

#production stage
FROM node:22-alpine

WORKDIR /frontend-app

RUN npm i -g serve

ENV PATH="/usr/local/bin:$PATH"

COPY --from=build /frontend-app/dist ./dist

EXPOSE 3000

CMD ["serve", "-s", "dist", "-l", "3000"]