# Migración a Microservicios (Strangler Pattern)
 
## 1. Contexto del proyecto
 
SwapStay es una plataforma de arrendamiento de alojamientos para estudiantes, construida como monolito en Django. Este documento describe la aplicación del **Strangler Pattern** para extraer la lógica de cotización de reservas hacia un microservicio independiente en Flask.
 
---
 
## 2. Matriz de decisión
 
Se evaluaron los módulos del sistema usando tres criterios:
 
- **Frecuencia de cambio**: ¿El módulo requiere actualizaciones constantes?
- **Consumo de recursos**: ¿Es un proceso pesado que podría bloquear el monolito?
- **Acoplamiento con BD**: ¿Qué tan entrelazado está con la base de datos?
 
| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento BD |
|--------|---------------------|--------------------|--------------------|
| **Cálculo de cotización** (`ReservaBuilder.build()`) | Alta — las reglas de negocio (precio mínimo, duración mínima) cambian con frecuencia | Alto — ejecutado en cada intento de reserva antes de confirmar | **Bajo** — lógica puramente matemática, sin consultas a BD ✅ |
| Crear reserva (`ReservaService`) | Media — flujo estable pero con lógica transaccional | Medio — involucra varias escrituras en BD | Alto — depende de `Estudiante`, `Alojamiento`, `Reserva` |
| Listar alojamientos (`ListarAlojamientosDisponiblesAPIView`) | Baja — raramente cambia | Bajo — simple SELECT | Alto — acoplado al ORM de Django |
| Notificaciones (`NotificadorFactory`) | Alta — canal de notificación puede cambiar (email, SMS, push) | Medio — llamadas externas bloqueantes | Bajo — no accede a BD directamente |
 
### Justificación de la elección
 
Se seleccionó el **cálculo de cotización** como candidato a estrangular por las siguientes razones:
 
1. **Es stateless**: recibe `fecha_inicio`, `fecha_fin` y `precio_mensual`, aplica reglas de negocio puras y retorna `monto_total`. No necesita acceder a la base de datos.
2. **Bajo acoplamiento**: puede evolucionar completamente independiente del ORM de Django.
3. **Alta frecuencia de cambio esperada**: las reglas de precio (descuentos, temporadas, duración mínima) son candidatas naturales a cambiar sin afectar el flujo de creación de reservas.
4. **Fácil de aislar**: la lógica ya estaba encapsulada en `ReservaBuilder.en_fechas()` y `build()`, lo que facilitó la extracción sin romper el monolito.
 
---
 
## 3. Arquitectura resultante
 
```mermaid
graph TD
    Cliente["Cliente (HTTP)"]
    Nginx["Nginx :80\nOrquestador de tráfico"]
    Django["Django :8000\n/api/v1/"]
    Flask["Flask :5000\n/api/v2/funcionalidad"]
    DB["PostgreSQL :5432"]
 
    Cliente -->|"POST /api/v1/reservas/"| Nginx
    Cliente -->|"POST /api/v2/funcionalidad"| Nginx
    Nginx -->|"/api/v1/*"| Django
    Nginx -->|"/api/v2/funcionalidad"| Flask
    Django --> DB
    Flask -.->|"No accede"| DB
```
 
### Descripción del flujo
 
- Todas las peticiones entran por **Nginx** en el puerto 80.
- Las rutas `/api/v1/*` son enrutadas al monolito **Django** (reservas, alojamientos, estudiantes).
- La ruta `/api/v2/funcionalidad` es enrutada al microservicio **Flask** (cotización).
- Flask es completamente independiente de la base de datos.
 
---
 
## 4. Separación técnica
 
### Microservicio Flask (`/flask_service/app.py`)
 
El microservicio expone un único endpoint:
 
**`POST /api/v2/funcionalidad`**
 
Request:
```json
{
  "fecha_inicio": "2026-06-01",
  "fecha_fin": "2026-08-01",
  "precio_mensual": "1500000"
}
```
 
Response exitoso (200):
```json
{
  "resultado": {
    "duracion_dias": 61,
    "duracion_meses": "2.03",
    "monto_total": "3050000.00",
    "moneda": "COP"
  }
}
```
 
Response de error (400):
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Business rule validation failed",
    "details": {
      "fecha_fin": "End date must be after start date"
    }
  }
}
```
 
### Reglas de negocio extraídas
 
Las siguientes validaciones fueron migradas del `ReservaBuilder` de Django al microservicio Flask:
 
- La fecha de inicio debe ser futura.
- La fecha de fin debe ser posterior a la de inicio.
- La duración mínima es de 30 días.
- El monto total se calcula como `precio_mensual × (días / 30)`.
 
---
 
## 5. Infraestructura y ruteo
 
### `docker-compose.yml`
 
```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: swapstay_db
    restart: unless-stopped
    environment:
      POSTGRES_DB: swapstay
      POSTGRES_USER: swapstay
      POSTGRES_PASSWORD: swapstay
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U swapstay"]
      interval: 5s
      timeout: 3s
      retries: 5
 
  django:
    image: python:3.12-slim
    container_name: swapstay_django
    working_dir: /app
    restart: unless-stopped
    command: >
      sh -c "pip install --no-cache-dir -r requirements-django.txt &&
      python manage.py migrate &&
      gunicorn config.wsgi:application --bind 0.0.0.0:8000"
    volumes:
      - ./:/app
    environment:
      ENV_TYPE: development
      DB_ENGINE: postgres
      DB_NAME: swapstay
      DB_USER: swapstay
      DB_PASSWORD: swapstay
      DB_HOST: db
      DB_PORT: 5432
      ALLOWED_HOSTS: localhost,127.0.0.1,django,nginx
    depends_on:
      db:
        condition: service_healthy
 
  flask:
    build:
      context: ./flask_service
      dockerfile: Dockerfile
    container_name: swapstay_flask
    restart: unless-stopped
    environment:
      FLASK_ENV: production
    expose:
      - "5000"
 
  nginx:
    image: nginx:1.27-alpine
    container_name: swapstay_nginx
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - django
      - flask
 
volumes:
  postgres_data:
```
 
Se definen cuatro servicios que conviven en la misma red Docker. `django` levanta el monolito existente exponiéndolo internamente en el puerto 8000. `flask` levanta el microservicio estrangulado en el puerto 5000, construido desde su propio `Dockerfile` en `./flask_service`. El servicio `db` es PostgreSQL con un healthcheck que garantiza que Django no intente migrar antes de que la base de datos esté lista. Ninguno de los servicios de aplicación es accesible directamente desde el exterior: solo `nginx` abre el puerto 80 al mundo y actúa como único punto de entrada.
 
### `nginx/nginx.conf`
 
```nginx
events {}
 
http {
    upstream django_upstream {
        server django:8000;
    }
 
    upstream flask_upstream {
        server flask:5000;
    }
 
    server {
        listen 80;
        server_name _;
 
        location /api/v1/ {
            proxy_pass http://django_upstream;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
 
        location /api/v2/funcionalidad {
            proxy_pass http://flask_upstream;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
 
        location = /health {
            return 200 'nginx-ok';
            add_header Content-Type text/plain;
        }
    }
}
```
 
Nginx bifurca el tráfico con una regla simple de prefijo. Cualquier petición que llegue a `/api/v2/funcionalidad` es redirigida al microservicio Flask — ahí vive ahora toda la lógica de cotización. El resto de rutas, incluyendo todas las de `/api/v1/`, siguen llegando al monolito Django sin ningún cambio. Los headers `Host`, `X-Real-IP` y `X-Forwarded-For` se propagan para que cada servicio pueda identificar el origen real de la petición. El endpoint `/health` permite verificar que Nginx está activo sin pasar por ningún servicio de aplicación.
 
---
 
## 6. Impacto esperado en el sistema
 
| Aspecto | Antes (monolito) | Después (híbrido) |
|---------|-----------------|-------------------|
| Despliegue de reglas de cotización | Requiere redesplegar todo Django | Solo se redesplega el contenedor Flask |
| Escalabilidad del cálculo | Comparte recursos con el resto del monolito | Se puede escalar independientemente |
| Resiliencia | Un error en cotización puede afectar otras vistas | Fallo aislado al microservicio |
| Tecnología | Limitado a Django/Python | Flask puede ser reemplazado por cualquier stack |
 
---
 
*Taller 02 — Arquitectura de Software 2026 | Prof. Nicolás Ramírez Vélez*