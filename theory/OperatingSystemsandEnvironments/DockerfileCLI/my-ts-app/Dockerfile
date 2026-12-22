
FROM node:20-alpine AS builder

WORKDIR /app

# Копируем файлы зависимостей и настройки TypeScript
COPY package*.json tsconfig.json ./

# Устанавливаем все зависимости, включая TypeScript
RUN npm install

# Копируем исходный код
COPY src ./src

# Компилируем TypeScript в JavaScript
RUN npm run build

# Финальный образ
FROM node:20-alpine AS runner

WORKDIR /app

# Копируем скомпилированный JavaScript и package.json
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package*.json ./

# Устанавливаем только production-зависимости
RUN npm install --omit=dev

# Запускаем от непривилегированного пользователя
USER node

CMD ["node", "dist/index.js"]