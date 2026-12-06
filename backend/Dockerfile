FROM node:20-bookworm-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 \
    python3 \
    && rm -rf /var/lib/apt/lists/*

COPY package.json package-lock.json ./

ENV ONNXRUNTIME_NODE_INSTALL_CUDA=skip

RUN npm ci --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]