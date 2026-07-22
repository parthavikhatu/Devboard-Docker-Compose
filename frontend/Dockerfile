# ---------- Stage 1 : Build ----------
FROM node:22 AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install --legacy-peer-deps

COPY . .

RUN npm run build

# ---------- Stage 2 : Runtime ----------
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --legacy-peer-deps
RUN npm install -g vite

COPY --from=builder /app/dist ./dist
COPY vite.config.js ./

EXPOSE 5173

CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0", "--port", "5173"]
