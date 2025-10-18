
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

# Stage 2: Distroless runtime (super small)
FROM gcr.io/distroless/nodejs20-debian12

WORKDIR /app
COPY --from=builder /app /app

EXPOSE 3000
CMD ["server.js"]




