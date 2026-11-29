FROM ubuntu:24.04
#FROM node:24-slim

EXPOSE 5001 

WORKDIR /usr/src/app

COPY . .

RUN apt-get update && apt-get install -y curl  ca-certificates 

# Install Node.js 24 LTS
RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash \
    && apt-get update \
    && apt-get install -y nodejs

RUN npm install -g serve


CMD ["serve", "-s", "-l", "5001", "build"]
