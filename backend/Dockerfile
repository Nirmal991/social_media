FROM node:20-alpine

WORKDIR /app

# COPY package.json package-lock.json ./
COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 4000

# for production 
# CMD ["npm", "run", "dev"]

# for deploument
CMD [ "node", "dist/index.js" ]