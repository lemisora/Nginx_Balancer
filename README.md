# Balanceador de Carga con Nginx - Guía Completa

## Índice

1. [¿Qué es el Balanceo de Carga?](#qué-es-el-balanceo-de-carga)
2. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
3. [Algoritmos de Balanceo de Carga](#algoritmos-de-balanceo-de-carga)
4. [Configuración de Nginx](#configuración-de-nginx)
5. [Docker Compose Explicado](#docker-compose-explicado)
6. [Cómo Probar el Balanceo](#cómo-probar-el-balanceo)
7. [Parámetros Avanzados](#parámetros-avanzados)

---

## ¿Qué es el Balanceo de Carga?

El balanceo de carga es una técnica que distribuye el tráfico entrante entre múltiples servidores, evitando que un solo servidor se sature y mejorando la disponibilidad y tolerancia a fallos de la aplicación.

```
          ┌─────────────┐
          │   Cliente   │
          └──────┬──────┘
                 │
                 ▼
        ┌────────────────┐
        │  Nginx (LB)    │  ◄── Puerto 80 expuesto
        └────────┬───────┘
                 │
        ┌────────┼────────┬────────────┐
        ▼        ▼        ▼            │
   ┌────────┐┌────────┐┌────────┐      │
   │Backend1││Backend2││Backend3│      │ ◄── Internos
   │(Nginx) ││(Nginx) ││(Apache)│      │
   └────────┘└────────┘└────────┘      │
```

---

## Arquitectura del Proyecto

```
nginx_balance/
├── docker-compose.yml          # Orquestación de contenedores
├── nginx/
│   └── nginx.conf              # Configuración del balanceador
├── backend-nginx1/
│   └── html/index.html         # "Backend Nginx 1"
├── backend-nginx2/
│   └── html/index.html         # "Backend Nginx 2"
└── backend-apache/
    ├── Dockerfile              # Imagen Apache personalizada
    └── html/index.html         # "Backend Apache"
```

### Servicios definidos:

| Servicio | Imagen | Propósito |
|----------|--------|-----------|
| `nginx-lb` | nginx:alpine | Balanceador de carga |
| `backend-nginx1` | nginx:alpine | Servidor web 1 |
| `backend-nginx2` | nginx:alpine | Servidor web 2 |
| `backend-apache` | httpd:alpine | Servidor web 3 |

---

## Algoritmos de Balanceo de Carga

Nginx soporta varios algoritmos para distribuir tráfico:

### 1. Round Robin (Por defecto)

Distribuye las peticiones secuencialmente entre los servidores.

```nginx
upstream backend {
    server backend1:80;
    server backend2:80;
    server backend3:80;
}
```

**Ventajas:** Simple, funciona bien con servidores de capacidad similar.  
**Desventajas:** Ignora la carga actual de cada servidor.

---

### 2. Least Connections (least_conn)

Envía cada petición al servidor con **menos conexiones activas**.

```nginx
upstream backend {
    least_conn;
    server backend1:80;
    server backend2:80;
    server backend3:80;
}
```

**Cuándo usarlo:**

- Cuando los tiempos de procesamiento varían
- Para conexiones de larga duración (WebSockets, streaming)
- Cuando los servidores tienen capacidades diferentes

**Cómo funciona internamente:**

- Nginx lleva un contador de conexiones activas por servidor
- Nueva petición → servidor con menor número de conexiones
- Considera el `weight` (peso) en el cálculo

---

### 3. IP Hash (ip_hash)

Asocia la **IP del cliente** con un servidor específico, garantizando que la misma IP siempre vaya al mismo servidor.

```nginx
upstream backend {
    ip_hash;
    server backend1:80;
    server backend2:80;
    server backend3:80;
}
```

**Cuándo usarlo:**
- Aplicaciones con estado (sesiones locales)
- Cuando necesitas "sticky sessions" sin cookies
- Sistemas de caché donde el cliente debe volver al mismo servidor

**Cómo funciona:**
1. Nginx toma la IP del cliente (IPv4 o IPv6)
2. Aplica una función hash a la IP
3. Usa el hash para seleccionar el servidor
4. Si un servidor falla, las IPs se redistribuyen

**Limitación:** Si muchos usuarios comparten NAT (misma IP pública), el tráfico se concentra en un backend.

---

### 4. Weighted (Peso)

Permite asignar pesos a los servidores para distribuir carga proporcionalmente.

```nginx
upstream backend {
    server backend1:80 weight=3;  # 3x más peticiones
    server backend2:80 weight=2;   # 2x más peticiones  
    server backend3:80 weight=1;   # 1x (por defecto)
}
```

**Cuándo usarlo:**

- Servidores con diferentes capacidades de hardware
- Para gradual migration entre servidores

---

### 5. Generic Hash (hash)

Permite usar una clave personalizada para el hash.

```nginx
upstream backend {
    hash $request_uri;  # Hash basado en la URL solicitada
    server backend1:80;
    server backend2:80;
}
```

---

### 6. Random (NGINX Plus)

```nginx
upstream backend {
    random two least_conn;
    server backend1:80;
    server backend2:80;
}
```

Implementa el algoritmo "Power of Two Choices" - selecciona 2 servidores al azar y elige el menos ocupado.

---

## Configuración de Nginx

### Archivo: `nginx/nginx.conf`

```nginx
events {}

http {
    # Definir el grupo de servidores backend
    upstream backends {
        ip_hash;  # Algoritmo de balanceo
        server backend-nginx1:80;
        server backend-nginx2:80;
        server backend-apache:80;
    }

    # Servidor que recibe las peticiones
    server {
        listen 80;

        location / {
            # Redirigir al grupo de backends
            proxy_pass http://backends;
            
            # Headers útiles
            proxy_set_header Host $host;           # Host original
            proxy_set_header X-Real-IP $remote_addr; # IP real del cliente
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

### Directivas explicadas:

| Directiva | Descripción |
|-----------|-------------|
| `upstream` | Define un grupo de servidores para balanceo |
| `ip_hash` | Algoritmo que usa IP del cliente como clave |
| `server` | Define un servidor backend (formato: `nombre:puerto`) |
| `proxy_pass` | Redirige las peticiones al upstream |
| `proxy_set_header` | Establece headers al pasar la petición al backend |

---

## Docker Compose Explicado

### Archivo: `docker-compose.yml`

```yaml
services:
  # Balanceador de carga Nginx
  nginx-lb:
    image: nginx:alpine
    ports:
      - "80:80"  # Expone el puerto 80 al host
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - backend-nginx1
      - backend-nginx2
      - backend-apache

  # Backend 1 - Nginx
  backend-nginx1:
    image: nginx:alpine
    volumes:
      - ./backend-nginx1/html:/usr/share/nginx/html:ro

  # Backend 2 - Nginx
  backend-nginx2:
    image: nginx:alpine
    volumes:
      - ./backend-nginx2/html:/usr/share/nginx/html:ro

  # Backend 3 - Apache (construido desde Dockerfile)
  backend-apache:
    build: ./backend-apache
```

### Elementos clave:

- **Puertos expuestos:** Solo el balanceador (nginx-lb) expone el puerto 80
- **Backends:** No tienen puertos expuestos, solo son accesibles internamente
- **Volumes:** Montan el HTML personalizado en cada servidor
- **depends_on:** Garantiza que los backends inicien antes que el balanceador
- **:ro** (read-only): El contenedor solo lee los archivos, no los modifica

### Redes en Docker Compose

Por defecto, Docker Compose crea una redbridge donde todos los servicios pueden comunicarse entre sí por nombre de servicio. Por eso `backend-nginx1`, `backend-nginx2`, etc., funcionan como nombres de host.

---

## Cómo Probar el Balanceo

### 1. Iniciar los contenedores

```bash
docker compose up -d
```

### 2. Verificar que están corriendo

```bash
docker compose ps
```

### 3. Probar con curl

```bash
# Desde tu máquina (misma IP)
curl http://localhost
# Repetir múltiples veces - debería dar siempre el mismo resultado con ip_hash
```

### 4. Ver logs del balanceador

```bash
docker compose logs -f nginx-lb
```

### 5. Probar desde diferente IP (para verificar ip_hash)

```bash
# Usar una VPN o proxy para cambiar tu IP externa
curl http://localhost
# Deberías ver un backend diferente
```

### 6. Cambiar algoritmo

Edita `nginx/nginx.conf` y cambia `ip_hash` por `least_conn`:

```nginx
upstream backends {
    least_conn;  # Cambiar aquí
    server backend-nginx1:80;
    server backend-nginx2:80;
    server backend-apache:80;
}
```

Luego recarga la configuración sin detener contenedores:

```bash
docker compose exec nginx-lb nginx -s reload
```

---

## Parámetros Avanzados

### Health Checks Básicos

```nginx
upstream backend {
    server backend1:80 weight=5 max_fails=3 fail_timeout=30s;
    server backend2:80 weight=5 max_fails=3 fail_timeout=30s;
    server backend3:80 weight=5 max_fails=3 fail_timeout=30s;
}
```

- **max_fails**: Intentos fallidos antes de marcar el servidor como caído
- **fail_timeout**: Tiempo que el servidor se considera no disponible
- **weight**: Proporción de tráfico que recibe

### Conexiones keepalive

```nginx
upstream backend {
    least_conn;
    server backend1:80;
    server backend2:80;
    keepalive 32;  # Mantiene conexiones persistentes
}
```

### Balanceo por cookies (alternativa a ip_hash)

Si necesitas sticky sessions pero tienes usuarios detrás de NAT:

```nginx
server {
    location / {
        sticky cookie srv_id expires=1h path=/;
        proxy_pass http://backend;
    }
}
```

---

## Referencias

- [NGINX Official Docs - HTTP Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)
- [NGINX Admin Guide](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
