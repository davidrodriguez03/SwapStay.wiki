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
| **Cálculo de cotización** (`ReservaBuilder.build()`) | Alta — las reglas de negocio (precio mínimo, duración mínima) cambian con frecuencia | Alto — ejecutado en cada intento de reserva antes de confirmar | **Bajo** — lógica puramente matemática, sin consultas a BD  |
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
 
### Infraestructura (`docker-compose.yml`)
 
Se orquestan 4 servicios:
 
| Servicio | Imagen | Puerto interno | Rol |
|----------|--------|---------------|-----|
| `db` | postgres:16-alpine | 5432 | Base de datos |
| `django` | python:3.12-slim | 8000 | Monolito principal |
| `flask` | Dockerfile propio | 5000 | Microservicio de cotización |
| `nginx` | nginx:1.27-alpine | 80 | Reverse proxy / orquestador |
 
### Ruteo Nginx (`nginx/nginx.conf`)
 
```nginx
location /api/v1/ {
    proxy_pass http://django_upstream;   # → Django
}
 
location /api/v2/funcionalidad {
    proxy_pass http://flask_upstream;    # → Flask
}
```
 
---
 
## 5. Impacto esperado en el sistema
 
| Aspecto | Antes (monolito) | Después (híbrido) |
|---------|-----------------|-------------------|
| Despliegue de reglas de cotización | Requiere redesplegar todo Django | Solo se redesplega el contenedor Flask |
| Escalabilidad del cálculo | Comparte recursos con el resto del monolito | Se puede escalar independientemente |
| Resiliencia | Un error en cotización puede afectar otras vistas | Fallo aislado al microservicio |
| Tecnología | Limitado a Django/Python | Flask puede ser reemplazado por cualquier stack |
 
---