FROM ubuntu:20.04 
WORKDIR /usr/src/app
EXPOSE 5001
RUN apt-get update && apt-get install -y curl
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get install -y nodejs
RUN npm install -g serve
COPY . .
RUN npm install
RUN npm run build
CMD ["serve", "-s", "-l", "5001", "build"]