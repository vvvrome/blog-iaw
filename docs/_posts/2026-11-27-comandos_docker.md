# Repaso de comandos básicos de Docker y Docker Compose

## 1. Información y configuración de Docker

```bash
# Mostrar la versión de Docker
docker --version

# Mostrar información del sistema Docker
docker info

# Mostrar la ayuda de Docker
docker --help

# Mostrar los comandos disponibles
docker
```

- `docker --version`: muestra la versión instalada.
- `docker info`: muestra información sobre el motor Docker, contenedores, imágenes y almacenamiento.

## 2. Gestión de imágenes (Images)

Las imágenes son plantillas que contienen todo lo necesario para crear y ejecutar contenedores.

```bash
# Mostrar las imágenes descargadas
docker images

# Descargar una imagen desde Docker Hub
docker pull nginx

# Descargar una versión específica
docker pull nginx:latest

# Eliminar una imagen
docker rmi nginx

# Eliminar imágenes que no se utilizan
docker image prune

# Inspeccionar una imagen
docker image inspect nginx
```

- `docker images`: muestra las imágenes disponibles localmente.
- `docker pull`: descarga una imagen desde un registro, normalmente Docker Hub.
- `docker rmi`: elimina una imagen.
- `docker image prune`: elimina imágenes no utilizadas.
- `docker image inspect`: muestra información detallada de una imagen.

## 3. Creación y gestión de contenedores

Los contenedores son instancias ejecutables de las imágenes.

```bash
# Crear y ejecutar un contenedor
docker run nginx

# Ejecutar un contenedor en segundo plano
docker run -d nginx

# Asignar un nombre al contenedor
docker run -d --name servidor nginx

# Publicar un puerto del contenedor en el host
docker run -d -p 8080:80 nginx

# Mostrar los contenedores activos
docker ps

# Mostrar todos los contenedores
docker ps -a

# Detener un contenedor
docker stop servidor

# Iniciar un contenedor detenido
docker start servidor

# Reiniciar un contenedor
docker restart servidor

# Eliminar un contenedor
docker rm servidor

# Eliminar un contenedor en ejecución
docker rm -f servidor
```

- `docker run`: crea y ejecuta un contenedor.
- `-d`: ejecuta el contenedor en segundo plano.
- `--name`: asigna un nombre al contenedor.
- `-p`: establece la publicación de puertos entre el host y el contenedor.
- `docker ps`: muestra los contenedores en ejecución.
- `docker stop`: detiene un contenedor.
- `docker start`: inicia un contenedor existente.
- `docker restart`: reinicia un contenedor.
- `docker rm`: elimina un contenedor.

## 4. Acceder a los contenedores

```bash
# Acceder a una terminal Bash del contenedor
docker exec -it servidor bash

# Acceder utilizando sh
docker exec -it servidor sh

# Ejecutar un comando dentro del contenedor
docker exec servidor ls /

# Mostrar los logs del contenedor
docker logs servidor

# Mostrar los logs en tiempo real
docker logs -f servidor

# Inspeccionar un contenedor
docker inspect servidor

# Mostrar los procesos que se ejecutan dentro del contenedor
docker top servidor

# Mostrar las estadísticas de uso de recursos
docker stats
```

- `docker exec`: ejecuta comandos dentro de un contenedor activo.
- `-it`: permite interactuar con el terminal.
- `docker logs`: muestra la salida del contenedor.
- `docker inspect`: muestra información detallada del contenedor.
- `docker stats`: muestra el consumo de CPU, memoria y otros recursos.

## 5. Gestión de volúmenes

Los volúmenes permiten almacenar información fuera del ciclo de vida de los contenedores.

```bash
# Mostrar los volúmenes existentes
docker volume ls

# Crear un volumen
docker volume create datos

# Inspeccionar un volumen
docker volume inspect datos

# Eliminar un volumen
docker volume rm datos

# Eliminar volúmenes que no se utilizan
docker volume prune
```

Para montar un volumen en un contenedor:

```bash
docker run -d \
  --name servidor \
  -v datos:/var/lib/mysql \
  mysql
```

- `-v`: permite montar un volumen o directorio.
- `datos`: nombre del volumen.
- `/var/lib/mysql`: ruta dentro del contenedor.

## 6. Redes en Docker

Docker permite crear redes para comunicar diferentes contenedores.

```bash
# Mostrar las redes disponibles
docker network ls

# Crear una red
docker network create mi-red

# Inspeccionar una red
docker network inspect mi-red

# Conectar un contenedor a una red
docker network connect mi-red servidor

# Desconectar un contenedor de una red
docker network disconnect mi-red servidor

# Eliminar una red
docker network rm mi-red

# Ejecutar un contenedor dentro de una red
docker run -d --name servidor --network mi-red nginx
```

- `docker network ls`: muestra las redes existentes.
- `docker network create`: crea una nueva red.
- `docker network connect`: conecta un contenedor a una red.
- `docker network disconnect`: desconecta un contenedor de una red.
- `docker network rm`: elimina una red.

## 7. Docker Compose

Docker Compose permite definir y gestionar aplicaciones formadas por uno o varios contenedores mediante un archivo YAML, normalmente llamado `compose.yaml` o `docker-compose.yml`.

```bash
# Mostrar la versión de Docker Compose
docker compose version

# Levantar los servicios definidos en el YAML
docker compose up

# Levantar los servicios en segundo plano
docker compose up -d

# Construir las imágenes y levantar los servicios
docker compose up --build

# Detener y eliminar los contenedores y redes del proyecto
docker compose down

# Mostrar los servicios del proyecto
docker compose ps

# Mostrar los logs de los servicios
docker compose logs

# Mostrar los logs en tiempo real
docker compose logs -f

# Reiniciar los servicios
docker compose restart

# Detener los servicios
docker compose stop

# Iniciar los servicios
docker compose start
```

- `docker compose up`: crea e inicia los servicios.
- `docker compose up -d`: ejecuta los servicios en segundo plano.
- `docker compose up --build`: construye las imágenes antes de iniciar los servicios.
- `docker compose down`: detiene y elimina los contenedores y redes creados por Compose.
- `docker compose ps`: muestra el estado de los servicios.
- `docker compose logs`: muestra los registros de ejecución.
- `docker compose restart`: reinicia los servicios.

## 8. Ejecutar comandos dentro de Docker Compose

```bash
# Acceder a una terminal de un servicio
docker compose exec jekyll bash

# Ejecutar un comando dentro de un servicio
docker compose exec jekyll ls

# Mostrar los procesos de los servicios
docker compose top

# Verificar la configuración del archivo YAML
docker compose config

# Descargar las imágenes necesarias
docker compose pull

# Construir o reconstruir los servicios
docker compose build
```

- `docker compose exec`: ejecuta comandos dentro de un servicio en ejecución.
- `docker compose top`: muestra los procesos de los servicios.
- `docker compose config`: valida y muestra la configuración resultante del YAML.
- `docker compose pull`: descarga las imágenes necesarias.
- `docker compose build`: construye las imágenes definidas en el proyecto.

## 9. Ejemplo práctico: trabajar con un proyecto Docker Compose

Si tenemos un proyecto que contiene un archivo `docker-compose.yml`, podemos utilizar los siguientes comandos:

```bash
# Entrar en el directorio del proyecto
cd blog-iaw

# Levantar los servicios
docker compose up -d

# Consultar los contenedores activos
docker compose ps

# Consultar los registros
docker compose logs -f

# Acceder al contenedor Jekyll
docker compose exec jekyll bash

# Reiniciar los servicios
docker compose restart

# Detener y eliminar los contenedores
docker compose down
```

En nuestro proyecto de blog utilizamos Docker Compose para ejecutar Jekyll dentro de un contenedor basado en Ruby.

El servicio utiliza los siguientes elementos:

- **Imagen:** `ruby:3.3-bookworm`.
- **Directorio de trabajo:** `/proyecto`.
- **Puerto 4000:** permite acceder al servidor web de Jekyll.
- **Puerto 35729:** se utiliza para LiveReload.
- **Volumen:** permite mantener los archivos del proyecto y las gemas utilizadas.

## 10. Resumen de comandos

| Comando | Función |
|---|---|
| `docker --version` | Consultar la versión |
| `docker info` | Consultar información del sistema |
| `docker images` | Mostrar imágenes |
| `docker pull` | Descargar imágenes |
| `docker rmi` | Eliminar imágenes |
| `docker run` | Crear y ejecutar contenedores |
| `docker ps` | Mostrar contenedores activos |
| `docker ps -a` | Mostrar todos los contenedores |
| `docker stop` | Detener contenedores |
| `docker start` | Iniciar contenedores |
| `docker restart` | Reiniciar contenedores |
| `docker rm` | Eliminar contenedores |
| `docker exec` | Ejecutar comandos en contenedores |
| `docker logs` | Consultar registros |
| `docker volume ls` | Mostrar volúmenes |
| `docker network ls` | Mostrar redes |
| `docker compose up -d` | Levantar servicios |
| `docker compose down` | Detener y eliminar servicios |
| `docker compose ps` | Consultar servicios |
| `docker compose logs` | Consultar registros |
| `docker compose exec` | Ejecutar comandos en servicios |
| `docker compose build` | Construir imágenes |
| `docker compose config` | Validar configuración YAML |

---

**Nota:** Docker permite crear y gestionar contenedores individualmente, mientras que Docker Compose facilita la gestión conjunta de varios servicios mediante archivos YAML.