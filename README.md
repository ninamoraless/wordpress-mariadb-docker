# WordPress + MariaDB · Docker Compose

Despliegue de WordPress con MariaDB en contenedores, realizado sobre un servidor Linux.

**Tecnologías:** Docker Compose · WordPress · MariaDB 11 · Linux

## Puntos clave
- La base de datos no publica puertos; solo WordPress es accesible desde fuera.
- Los volúmenes conservan el sitio y la base al recrear los contenedores.
- Las credenciales se leen de `.env`, fuera del repositorio.

## Cómo ejecutarlo
```bash
cp .env.example .env              # completar con valores propios
docker compose up -d
docker compose ps
```

WordPress queda disponible en http://localhost:8090.

Para comprobar la persistencia, ejecuta `docker compose down` y luego `docker compose up -d`: el contenido se mantiene.
