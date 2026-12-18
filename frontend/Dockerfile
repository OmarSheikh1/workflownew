#BUILD phase
FROM node:lts-alpine as builder
#/app/build based folder

WORKDIR /usr/src/app

COPY ["package.json", "package-lock.json*", "npm-shrinkwrap.json*", "./"]

RUN npm install 
COPY . .

RUN npm run build

#RUN phase
FROM nginx

COPY --from=builder /usr/src/app/build /usr/share/nginx/html