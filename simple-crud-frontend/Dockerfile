FROM node:14
WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile
COPY . .
ENV HOST=0.0.0.0
EXPOSE 3000
CMD ["yarn","start"]
