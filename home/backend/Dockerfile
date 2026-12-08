FROM node:24-bookworm-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    python3 make g++ \
    && rm -rf /var/lib/apt/lists/*

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

RUN mkdir -p /app/data

EXPOSE 3000

CMD ["sh", "-c", "if [ ! -f /app/data/database.db ]; then cp /app/database.db /app/data/database.db; fi; exec node server.js"]