# ThreadHive backend (Express + Mongoose)
FROM node:22-alpine

WORKDIR /app
ENV NODE_ENV=production \
    PORT=8080

# Install production dependencies only (cached layer)
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Copy application source (.env is excluded via .dockerignore;
# supply variables at runtime with `docker run --env-file`)
COPY --chown=node:node . .

USER node
EXPOSE 8080

CMD ["node", "main.js"]
