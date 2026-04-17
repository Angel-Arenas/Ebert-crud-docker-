🏗️ Manual de Despliegue y Distribución (Docker & Cloud)

Este documento detalla el flujo de trabajo para la contenerización, distribución en Docker Hub y la configuración de infraestructura necesaria para el proyecto AngelArenas.

📦 1. Construcción y Distribución (Docker Hub)

Para que las imágenes sean accesibles desde cualquier instancia o servidor, se deben versionar y subir a un repositorio central.

🔐 Paso A: Login en Docker Hub
docker login -u <TU_USUARIO_DOCKERHUB>
🏗️ Paso B: Construcción y Etiquetado

Desde la carpeta de cada componente (donde reside su respectivo Dockerfile):

# Construir imagen del Backend
docker build -t <USUARIO>/backend-angelarenas:v1 .

# Construir imagen del Frontend
docker build -t <USUARIO>/frontend-angelarenas:v1 .
🚀 Paso C: Subida al Repositorio (Push)
docker push <USUARIO>/backend-angelarenas:v1
docker push <USUARIO>/frontend-angelarenas:v1
🛠️ 2. Orquestación con Docker Compose

Para levantar todo el ecosistema (Base de Datos, Backend y Frontend) de forma local o en una instancia, se utiliza el archivo docker-compose.yml.

# Levantar todos los servicios en segundo plano
docker-compose up -d

Este comando automatiza la creación de redes y volúmenes necesarios.

🌐 3. Configuración de Red e IPs
🔄 Comunicación Interna (Docker Network)

Se utiliza el Service Discovery de Docker, lo que permite que los servicios se comuniquen por nombre.

El Backend se conecta a la base de datos usando el nombre del servicio:

sqlserver-db
En lugar de usar una IP fija.

Puerto interno de SQL Server:

1433
🌍 Comunicación Externa (Public IP)
Para acceder desde el navegador:
Usar la IP pública de la instancia
O localhost si se ejecuta en entorno local
El Frontend realiza peticiones al Backend usando esta IP
🛡️ 4. Reglas de Entrada (Firewall / Security Groups)

Para permitir el tráfico hacia los contenedores, se deben habilitar los siguientes puertos en el firewall de la instancia (AWS, Azure o Google Cloud):

Protocolo	Puerto	Origen	Descripción
TCP	80 / 3000	0.0.0.0/0	Acceso público al Frontend
TCP	8085	0.0.0.0/0	Acceso a la API / Swagger
TCP	1433	Solo IP Admin	Gestión remota de SQL Server (opcional)
TCP	22	Solo IP Admin	Acceso SSH a la instancia
