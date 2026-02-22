# Nginx reverse proxy (multi-proyecto)

Este stack expone **80/443** una sola vez en el VPS y enruta por dominio a contenedores de proyectos unidos a la red Docker `proxy`.

## 1) Requisitos

- DNS apuntando al VPS:
  - `scheduly.nextbale.com`
- Docker + Docker Compose plugin instalado.

## 2) Crear red compartida (una vez)

```bash
docker network create proxy
```

## 3) Levantar Scheduly

En la carpeta `scheduly/`:

```bash
docker compose pull
docker compose up -d
```

## 4) Levantar Nginx proxy

En la carpeta (`nginx-proxy/`):

```bash
docker compose up -d nginx
```

## 5) Emitir certificado SSL (primera vez)

```bash
docker compose run --rm \
  --entrypoint certbot certbot certonly \
  --webroot -w /var/www/certbot \
  -d scheduly.nextbale.com \
  --email diegobalestra@nextbale.com \
  --agree-tos \
  --no-eff-email
```

## 6) Recargar Nginx y activar renovación automática

```bash
docker compose restart nginx
docker compose up -d certbot
```

## 7) Para agregar otro proyecto/subdominio

1. El nuevo proyecto debe unirse a la red externa `proxy`.
2. Crear un archivo en `nginx/conf.d/` con su `server_name`.
3. Emitir certificado con `certbot` para ese dominio.
4. Reiniciar Nginx.

---

## Checklist completo: "mañana agrego otro proyecto"

Ejemplo: proyecto `norses` con dominio `norses.nextbale.com`.

### A) DNS

1. En tu proveedor DNS crea un registro `A`:
   - Host: `norses.nextbale.com`
   - Value: `IP_DE_TU_VPS`
2. Espera propagación.

### B) Subir el proyecto al VPS

Estructura recomendada:

```text
/apps/nginx-proxy
/apps/scheduly
/apps/norses
```

En `/apps/norses/docker-compose.yml`:

- No publiques `80:80` ni `443:443`.
- Une `frontend` y/o `backend` a la red externa `proxy`.

Ejemplo mínimo:

```yaml
networks:
  proxy:
    external: true

services:
  backend:
    image: TU_IMAGEN_BACKEND
    networks:
      - default
      - proxy

  frontend:
    image: TU_IMAGEN_FRONTEND
    networks:
      - default
      - proxy
```

Levanta el proyecto:

```bash
cd /apps/norses
docker compose up -d
```

### C) Crear configuración Nginx del nuevo dominio

Archivo: `/apps/nginx-proxy/nginx/conf.d/norses.nextbale.com.conf`

```nginx
server {
    listen 80;
    server_name norses.nextbale.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    http2 on;
    server_name norses.nextbale.com;

    ssl_certificate /etc/letsencrypt/live/norses.nextbale.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/norses.nextbale.com/privkey.pem;

    location /api/ {
        proxy_pass http://NOMBRE_CONTENEDOR_BACKEND:PUERTO;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://NOMBRE_CONTENEDOR_FRONTEND:80;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Aplica cambios del proxy:

```bash
cd /apps/nginx-proxy
docker compose restart nginx
```

### D) Emitir SSL del nuevo dominio

```bash
cd /apps/nginx-proxy
docker compose run --rm certbot certonly \
  --webroot -w /var/www/certbot \
  -d norses.nextbale.com \
  --email TU_EMAIL \
  --agree-tos \
  --no-eff-email

docker compose restart nginx
```

### E) Verificar

```bash
curl -I http://norses.nextbale.com
curl -I https://norses.nextbale.com
curl -I https://norses.nextbale.com/api/health
```

Si no tienes `/api/health`, usa cualquier endpoint real de tu backend.

### F) Repetir para próximos dominios

Para `hubsync.nextbale.com` y `nextbale.com` repites exactamente los mismos pasos.
Solo cambias:

- carpeta del proyecto
- nombre del `.conf`
- `server_name`
- upstream `proxy_pass`
- comando `certbot -d ...`

## Nota importante de frontend (Vite)

`VITE_*` se resuelve en build. Para producción, en `scheduly/.env` usa:

```dotenv
VITE_SCHEDULY_API_URL=/api
NODE_ENV=production
```

Luego reconstruye y publica imagen de frontend antes de desplegar.
