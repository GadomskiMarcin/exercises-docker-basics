FROM ubuntu:24.04

EXPOSE 5001 

WORKDIR /usr/src/app

COPY . .

RUN apt-get update && apt-get install -y curl  ca-certificates 

RUN curl -fsSL https://deb.nodesource.com/setup_16.x | bash \
    && apt-get update \
    && apt-get install -y nodejs

RUN npm install -g serve

RUN npm ci && npm run build

CMD ["serve", "-s", "-l", "5001", "build"]
