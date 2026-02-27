#  SwapStay
## Entrega 1: Núcleo de Negocio y API REST

---

## 📋 Tabla de Contenidos
1. [Justificación de Estructura](#justificación-de-estructura)
2. [Implementación de Patrones](#implementación-de-patrones)
3. [Arquitectura API REST](#arquitectura-api-rest)
4. [Diagrama de Secuencia](#diagrama-de-secuencia)
5. [Preparación para API Gateway](#preparación-para-api-gateway)

---

## Justificación de Estructura

### Estructura de Carpetas

```
SwapStay/
├── config/                     # Configuración del proyecto
│   ├── settings.py             # Configuración Django + DRF
│   ├── urls.py                 # URLs principales
│   └── wsgi.py
│
├── reservas/                   # Aplicación principal
│   ├── domain/                 # CAPA DE DOMINIO
│   │   └── builders.py         # Builder Pattern (lógica de construcción)
│   │
│   ├── infra/                  # CAPA DE INFRAESTRUCTURA
│   │   └── factories.py        # Factory Pattern (notificadores)
│   │
│   ├── models.py               # Modelos de datos (50-60% implementado)
│   ├── services.py             # Service Layer (lógica de negocio)
│   ├── serializers.py          # DRF Serializers (validación I/O)
│   ├── api_views.py            # API Views (presentación REST)
│   ├── api_urls.py             # URLs de la API
│   └── admin.py                # Admin de Django
│
└── .env                        # Variables de entorno
```

### Principios Aplicados

**Separación por Capas (Clean Architecture):**

1. **Capa de Dominio** (`domain/`):
   - Contiene la lógica de negocio pura
   - Independiente de frameworks
   - Patrones creacionales (Builder)

2. **Capa de Aplicación** (`services.py`):
   - Orquesta los casos de uso
   - NO contiene lógica de negocio directa
   - Coordina entre dominio e infraestructura

3. **Capa de Infraestructura** (`infra/`):
   - Implementaciones concretas (notificadores)
   - Factory Pattern para intercambiabilidad

4. **Capa de Presentación** (`api_views.py`, `serializers.py`):
   - Exposición de la API REST
   - Solo manejo de HTTP
   - NO contiene lógica de negocio

**Ventajas de esta estructura:**
- Alta cohesión (cada módulo hace una cosa)
- Bajo acoplamiento (fácil de modificar)
- Testeable (cada capa se prueba aisladamente)
- Escalable (fácil agregar nuevas funcionalidades)

---

## Implementación de Patrones

### 1. Builder Pattern (`domain/builders.py`)

**Problema resuelto:** 
Construcción compleja de Reservas con múltiples validaciones de negocio.

**Ventajas:**
- Fluent Interface (legibilidad)
- Validaciones centralizadas
- Objeto siempre válido
- Separación de construcción y representación

```python
# Uso del Builder
reserva = (ReservaBuilder()
           .para_estudiante(estudiante)      # Valida verificación
           .en_alojamiento(alojamiento)      # Valida disponibilidad
           .en_fechas(inicio, fin)           # Valida fechas + calcula monto
           .build())                         # Retorna reserva válida
```

**Validaciones que realiza:**
- Estudiante verificado
- Alojamiento disponible
- Fecha inicio futura
- Duración mínima 1 mes
- Cálculo automático del monto

---

### 2. Factory Pattern (`infra/factories.py`)

**Problema resuelto:**
Necesidad de cambiar implementaciones de notificadores según el ambiente.

**Ventajas:**
- Open/Closed Principle
- Dependency Inversion
- Fácil de testear (inyección de mocks)

```python
# La Factory decide según ENV_TYPE
notificador = NotificadorFactory.crear()

# development → ConsoleNotificador (imprime en terminal)
# production  → EmailNotificador (envía emails reales)
```

**Implementaciones:**
- `ConsoleNotificador`: Desarrollo (imprime en consola)
- `EmailNotificador`: Producción (SMTP real)
- Fácil agregar: `SMSNotificador`, `PushNotificador`, etc.

---

### 3. Service Layer (`services.py`)

**Problema resuelto:**
Separar la lógica de negocio de la capa de presentación.

**Responsabilidades:**
1. Orquestar el flujo completo
2. Usar Builder para construir
3. Gestionar transacciones atómicas
4. Usar Factory para notificar

```python
@transaction.atomic
def crear_reserva(self, estudiante, alojamiento, fecha_inicio, fecha_fin):
    # 1. Construir con Builder (validaciones)
    reserva = (ReservaBuilder()
               .para_estudiante(estudiante)
               .en_alojamiento(alojamiento)
               .en_fechas(fecha_inicio, fecha_fin)
               .build())
    
    # 2. Persistir
    reserva.save()
    alojamiento.disponible = False
    alojamiento.save()
    
    # 3. Confirmar
    reserva.estado = 'CONFIRMADA'
    reserva.save()
    
    # 4. Notificar (Factory)
    self.notificador.enviar_confirmacion(reserva)
    
    return reserva
```

**Por qué `@transaction.atomic`:**
- Si falla cualquier paso → ROLLBACK completo
- Garantiza consistencia de datos
- Evita estados inconsistentes

---

## Arquitectura API REST

### Django Rest Framework (DRF)

**Componentes implementados:**

#### 1. Serializers (`serializers.py`)

**Responsabilidad:** Validación de formato de datos (NO lógica de negocio)

```python
class CrearReservaSerializer(serializers.Serializer):
    estudiante_id = serializers.IntegerField()
    alojamiento_id = serializers.IntegerField()
    fecha_inicio = serializers.DateField()
    fecha_fin = serializers.DateField()
    
    # Solo validación de formato, NO de negocio
    def validate(self, data):
        if data['fecha_inicio'] >= data['fecha_fin']:
            raise serializers.ValidationError("Fechas inválidas")
        return data
```

#### 2. APIView (`api_views.py`)

**Responsabilidad:** Manejo HTTP (NO lógica de negocio)

```python
class CrearReservaAPIView(APIView):
    def post(self, request):
        # 1. Validar formato
        serializer = CrearReservaSerializer(data=request.data)
        if not serializer.is_valid():
            return Response(serializer.errors, status=400)
        
        # 2. DELEGAR al Service (lógica de negocio)
        service = ReservaService()
        reserva = service.crear_reserva(...)
        
        # 3. Retornar respuesta HTTP
        return Response(data, status=201)
```

**Códigos HTTP implementados:**
- `200 OK`: Consultas exitosas
- `201 CREATED`: Recurso creado
- `400 BAD REQUEST`: Datos inválidos
- `404 NOT FOUND`: Recurso no existe
- `500 INTERNAL SERVER ERROR`: Error del servidor

---

## Diagrama de Secuencia

### Flujo: Crear Reserva (Funcionalidad más compleja)

```
Cliente (Frontend/Postman)
    |
    | POST /api/reservas/
    | { estudiante_id, alojamiento_id, fechas }
    ↓
┌─────────────────────────┐
│  CrearReservaAPIView    │ ← CAPA DE PRESENTACIÓN
│  (api_views.py)         │
└─────────────────────────┘
    |
    | 1. Validar formato (Serializer)
    ↓
┌─────────────────────────┐
│  CrearReservaSerializer │
└─────────────────────────┘
    |
    | 2. Obtener entidades de BD
    ↓
┌─────────────────────────┐
│  Models (Django ORM)    │
│  - Estudiante           │
│  - Alojamiento          │
└─────────────────────────┘
    |
    | 3. DELEGAR a Service Layer
    ↓
┌─────────────────────────┐
│  ReservaService         │ ← CAPA DE APLICACIÓN
│  (services.py)          │
└─────────────────────────┘
    |
    | 4. Construir Reserva
    ↓
┌─────────────────────────┐
│  ReservaBuilder         │ ← CAPA DE DOMINIO
│  (domain/builders.py)   │
└─────────────────────────┘
    |
    | Validaciones:
    | - Estudiante verificado ✓
    | - Alojamiento disponible ✓
    | - Fechas válidas ✓
    | - Calcular monto ✓
    |
    | 5. Retornar Reserva construida
    ↓
ReservaService
    |
    | 6. Persistir en BD
    | @transaction.atomic
    ↓
Base de Datos
    |
    | 7. Crear notificador
    ↓
┌─────────────────────────┐
│  NotificadorFactory     │ ← CAPA DE INFRAESTRUCTURA
│  (infra/factories.py)   │
└─────────────────────────┘
    |
    | 8. Enviar notificación
    ↓
ConsoleNotificador / EmailNotificador
    |
    | 9. Retornar Reserva al APIView
    ↓
CrearReservaAPIView
    |
    | 10. Serializar respuesta
    ↓
ReservaSerializer
    |
    | 11. HTTP 201 Created
    ↓
Cliente (recibe JSON con datos de la reserva)
```

### Principios SOLID evidentes en el flujo:

- **S**ingle Responsibility: Cada clase hace UNA cosa
- **O**pen/Closed: Podemos agregar notificadores sin modificar código existente
- **L**iskov Substitution: Cualquier notificador funciona igual
- **I**nterface Segregation: Interfaces específicas y pequeñas
- **D**ependency Inversion: Service depende de abstracción (NotificadorBase)

---

## Preparación para API Gateway

### Visión de Escalabilidad

#### Estado Actual (Monolito Modular)

```
                    ┌─────────────────────┐
                    │   Load Balancer     │
                    └─────────────────────┘
                              │
                    ┌─────────────────────┐
                    │   Django App        │
                    │   (uniforaneos)     │
                    │                     │
                    │  /api/reservas/     │
                    │  /api/alojamientos/ │
                    └─────────────────────┘
                              │
                    ┌─────────────────────┐
                    │   PostgreSQL        │
                    └─────────────────────┘
```

#### Futuro con API Gateway

```
                    ┌─────────────────────┐
                    │    API Gateway      │
                    │   (Kong/AWS API)    │
                    │                     │
                    │  - Autenticación    │
                    │  - Rate Limiting    │
                    │  - Logging          │
                    │  - Cache            │
                    └─────────────────────┘
                       │        │       │
           ┌───────────┘        │       └───────────┐
           ↓                    ↓                   ↓
    ┌─────────────┐      ┌─────────────┐    ┌─────────────┐
    │  Servicio   │      │  Servicio   │    │  Servicio   │
    │  Reservas   │      │ Alojamiento │    │  Pagos      │
    │             │      │             │    │             │
    │  /reservas/ │      │ /alojamientos/│  │  /pagos/    │
    └─────────────┘      └─────────────┘    └─────────────┘
           │                    │                   │
    ┌─────────────┐      ┌─────────────┐    ┌─────────────┐
    │  DB Reservas│      │  DB Alojs   │    │  DB Pagos   │
    └─────────────┘      └─────────────┘    └─────────────┘
```

### Preparación Actual del Código

**1. Service Layer desacoplado:**
- Puede extraerse fácilmente a un microservicio
- No depende de Django (solo de models que pueden ser reemplazados)

**2. API REST con endpoints claros:**
- `/api/reservas/` → Puede ser un servicio independiente
- `/api/alojamientos/` → Puede ser otro servicio independiente
- URLs versionadas preparadas: `/api/v1/reservas/`

**3. Factory Pattern para configuración:**
- Fácil cambiar entre implementaciones locales y servicios externos
- `NotificadorFactory` puede apuntar a un servicio de notificaciones externo

**4. Transacciones atómicas:**
- `@transaction.atomic` se puede adaptar a Saga Pattern en microservicios

### Estrategia de Migración a API Gateway

**Fase 1 (Actual):** Monolito modular
- Un solo Django con API REST bien estructurada

**Fase 2:** Introducir API Gateway
- Kong o AWS API Gateway delante del monolito
- Implementar autenticación JWT
- Rate limiting y cache

**Fase 3:** Extraer microservicios
- Servicio de Reservas independiente
- Servicio de Alojamientos independiente
- Servicio de Pagos independiente
- Comunicación asíncrona con RabbitMQ/Kafka

**Fase 4:** Event-Driven Architecture
- Domain Events (`ReservaCreada`, `AlojamientoReservado`)
- CQRS para lecturas optimizadas

---

## Cumplimiento de Requisitos - Entrega 1
| **50-60% Modelos** | 4 modelos de ~7 planeados (57%)
| **Service Layer + SOLID** | `services.py` sin lógica en views 
| **DRF Profesional** | APIView + Serializers + códigos HTTP 
| **Builder Pattern** | `domain/builders.py` 
| **Factory Pattern** | `infra/factories.py` 
| **Wiki Técnica** | Este documento |
| **Diagrama Secuencia** | Sección anterior 
| **Visión API Gateway** | Sección anterior

---

## Endpoints de la API

### Crear Reserva
```http
POST /api/reservas/
Content-Type: application/json

{
  "estudiante_id": 1,
  "alojamiento_id": 2,
  "fecha_inicio": "2026-03-01",
  "fecha_fin": "2026-09-01"
}

Response: 201 Created
{
  "mensaje": "Reserva creada exitosamente",
  "reserva": {
    "id": 1,
    "estudiante_nombre": "Juan Pérez",
    "alojamiento_nombre": "Apartamento Centro",
    "fecha_inicio": "2026-03-01",
    "fecha_fin": "2026-09-01",
    "estado": "CONFIRMADA",
    "monto_total": "4800000.00"
  }
}
```

### Listar Reservas
```http
GET /api/reservas/listar/

Response: 200 OK
[
  {
    "id": 1,
    "estudiante_nombre": "Juan Pérez",
    ...
  }
]
```

### Ver Detalle
```http
GET /api/reservas/1/

Response: 200 OK
{
  "id": 1,
  "estudiante": {...},
  "alojamiento": {...},
  ...
}
```

### Alojamientos Disponibles
```http
GET /api/alojamientos/disponibles/

Response: 200 OK
[
  {
    "id": 1,
    "nombre": "Apartamento Centro",
    "ciudad": "Medellín",
    "precio_mensual": "800000.00",
    "disponible": true
  }
]
```

---

## 👥 Equipo

- **David Rodriguez Espinosa**
- **Luis Alfonso Agudelo Ramirez**
- **Julián Lara Aristizabal**

**Curso:** Arquitectura de Software 2026  
**Profesor:** Nicolás Ramírez Vélez  
**Fecha:** Febrero 2026