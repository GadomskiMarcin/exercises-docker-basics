FROM ubuntu:24.04

WORKDIR /usr/src/app

COPY script.sh .

RUN apt-get update -q && apt-get install -y curl

CMD ["./script.sh"]
