FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install -g expo-cli && npm install

COPY . .

CMD ["expo", "start", "--tunnel"]

