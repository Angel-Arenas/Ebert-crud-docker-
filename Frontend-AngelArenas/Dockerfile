# ════════════════════════════════════════════════════════════════════════════
# STAGE 1: BUILD - Compilar la aplicación Angular
# ════════════════════════════════════════════════════════════════════════════
FROM node:20-alpine AS build

WORKDIR /app

# Copiar package.json y package-lock.json
COPY package*.json ./

# Instalar dependencias
RUN npm ci --prefer-offline --no-audit

# Copiar el código fuente
COPY . .

# Compilar para producción
RUN npm run build -- --configuration production

# ════════════════════════════════════════════════════════════════════════════
# STAGE 2: RUNTIME - Servir la aplicación compilada
# ════════════════════════════════════════════════════════════════════════════
FROM node:20-alpine

WORKDIR /app

# Instalar el servidor express global (para servir archivos estáticos)
RUN npm install -g serve

# Copiar la carpeta dist compilada desde el stage anterior
COPY --from=build /app/dist/crud/browser ./dist


# Exponer el puerto
EXPOSE 80



# Comando para servir la aplicación en producción          docker compose down --rmi local para eliminar imágenes locales
# serve sirve archivos estáticos en el puerto especificado
CMD ["serve", "-s", "dist", "-l", "80"]