# ---------------------------------------
# stage 1 (Build stage)
# ---------------------------------------

# Node.js - Official Image
# Safe choices for Node 22 apps:
# - npm
# - pnpm
# - yarn

FROM node:22-alpine AS builder   
# 178.7 MB
RUN apk update  && apk add  nano curl 

# ENV http_proxy=http://10.190.21.24:3128
# ENV https_proxy=http://10.190.21.24:3128
# ENV no_proxy=localhost,127.0.0.1,.example.com
# ENV HTTP_PROXY=http://10.190.21.24:3128
# ENV HTTPS_PROXY=http://10.190.21.24:3128
# ENV NO_PROXY=localhost,127.0.0.1,.example.com


WORKDIR /app

# Copy dependency files first for better caching
COPY . .
# COPY public ./public
# COPY src ./public
# COPY package*.json ./


# Build the application with npm
RUN npm install
RUN npm run build

# Build the application with pnpm
RUN pnpm install
RUN pnpm build

# Build the application with yarn
RUN yarn install
RUN yarn build




# EXPOSE 3000
# USER 1001
# CMD npm run dev
# CMD pnpm dev
# CMD yarn dev



# ---------------------------------------
# if use stage 2 (runner)
# ---------------------------------------

# # Runtime stage with minimal base image
# Node.js - Official Image
FROM node:22-alpine AS runtime
# 69.83 MB

WORKDIR /app
# ENV NODE_ENV production

COPY --from=builder /app/build ./
COPY --from=builder /app/public ./public

EXPOSE 3000
USER 1001

# Run the application with npm
CMD npm run start

# Run the application with pnpm
# CMD pnpm start

# Run the application with yarn
# CMD yarn start

# Run the application with node
# CMD node app.js

# Command to run the web server
# CMD serve -s build 

# Run the application with pm2
# CMD pm2 start app.js


# # docker build -t image-node22:dev-0.0.1 . 