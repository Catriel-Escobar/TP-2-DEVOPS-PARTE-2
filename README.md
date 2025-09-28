## EJECUTAR EL PROYECTO CON DOCKER

# UTILIZANDO DOCKER COMPOSE

# Construir y ejecutar el contenedor

```
docker-compose up --build
```

# Ejecutar en segundo plano (detached mode)

```
docker-compose up -d --build
```

# Detener el contenedor

```
docker-compose down
```

# UTILIZANDO DOCKER DIRECTAMENTE

# Construir la imagen

```
docker build -t tp2-frontend .
```

# Ejecutar el contenedor

```
docker run -p 3000:80 tp2-frontend
```

# Puerto de Host Utilizado:

```
Puerto del Host: 3000
Puerto del Contenedor: 80
URL de acceso: http://localhost:3000
```
