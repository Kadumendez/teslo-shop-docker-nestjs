# Teslo API: Docker Multi-Stage Builds y NestJS

<p align="center">
  <table>
    <tr>
      <td align="center">
        <a href="https://www.docker.com/" target="blank">
          <img src="https://www.docker.com/wp-content/uploads/2022/03/Moby-logo.png" width="280" alt="Docker Logo" />
        </a>
      </td>
      <td align="center">
        <a href="https://nestjs.com/" target="blank">
          <img src="https://nestjs.com/img/logo-small.svg" width="280" alt="NestJS Logo" />
        </a>
      </td>
    </tr>
  </table>
</p>

<p align="center">
  Configuración de contenedores para desarrollo y producción con NestJS, Docker Compose y build multi-stage.
</p>

## ¿Qué se configuró?

En este proyecto dejaste preparada una base de contenedores para NestJS con dos escenarios claros: desarrollo y producción.

El archivo [Dockerfile](Dockerfile) está armado con varias etapas multi-stage:

1. `dev`: instala dependencias y arranca Nest en modo desarrollo con `yarn start:dev`.
2. `dev-deps`: instala dependencias de desarrollo con lockfile.
3. `builder`: toma las dependencias, compila la aplicación y genera `dist`.
4. `prod-deps`: instala solo dependencias de producción.
5. `prod`: construye la imagen final, expone el puerto `3000` y ejecuta `node dist/main.js`.

El [docker-compose.yml](docker-compose.yml) está orientado a desarrollo:

- Usa la variable `STAGE` para decidir qué etapa del Dockerfile construir.
- Incluye `develop.watch` para sincronizar cambios del código y reconstruir cuando cambia `package.json`.
- Mantiene `node_modules` dentro del contenedor para evitar problemas con dependencias locales.
- Levanta también una base de datos PostgreSQL 14.3 con volumen persistente.

El [docker-compose.prod.yml](docker-compose.prod.yml) está orientado a producción:

- Construye la imagen usando el mismo Dockerfile, pero con la etapa definida por `STAGE`.
- Publica una imagen lista para despliegue en Docker Hub o en otro registry.
- Conserva la base de datos PostgreSQL como servicio aparte.

## Cómo ejecutar en desarrollo

1. Clonar el proyecto.
2. Ejecutar `yarn install`.
3. Clonar el archivo `.env.template` y renombrarlo a `.env`.
4. Ajustar las variables de entorno.
5. Levantar la base de datos y el entorno:

```bash
docker-compose up -d
```

6. Levantar la aplicación en modo desarrollo:

```bash
yarn start:dev
```

7. Ejecutar el seed:

```bash
http://localhost:3000/api/seed
```

## Notas de producción

Para levantar el entorno de producción localmente:

```bash
docker-compose -f docker-compose.prod.yml up --build
```

Para subir la imagen con arquitectura definida:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t kadudesposorio/teslo-shop:X.X.X . --push
```

Para subir la imagen con arquitectura definida a un registry de DigitalOcean:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t registry.digitalocean.com/devkadu-registry/teslo-shop:x.x.x . --push
```