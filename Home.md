# Implementación de Patrones Creacionales

## Módulo: Creación de Reservas

### Problema
Antes, la creación de reservas estaba mezclada en la vista:
- Validaciones en el controlador
- Cálculos en el controlador
- Notificaciones hardcodeadas
- Sin separación de responsabilidades

### Solución Arquitectónica

Aplicamos **3 patrones** para separar responsabilidades:

#### 1. Service Layer
**Archivo:** `reservas/services.py`

Orquesta todo el flujo de creación de reservas:
- Usa Builder para construir
- Guarda en BD con transacción atómica
- Usa Factory para notificar
```python
@transaction.atomic
def crear_reserva(self, estudiante, alojamiento, fecha_inicio, fecha_fin):
    # 1. Construir con validaciones
    reserva = (ReservaBuilder()
               .para_estudiante(estudiante)
               .en_alojamiento(alojamiento)
               .en_fechas(fecha_inicio, fecha_fin)
               .build())
    
    # 2. Guardar
    reserva.save()
    
    # 3. Notificar
    self.notificador.enviar_confirmacion(reserva)
    return reserva
```

#### 2. Builder Pattern
**Archivo:** `reservas/domain/builders.py`

Construye reservas validando paso a paso:
- Estudiante verificado
- Alojamiento disponible
- Fechas válidas (futura, duración mínima)
- Calcula monto automáticamente
```python
reserva = (ReservaBuilder()
           .para_estudiante(estudiante)
           .en_alojamiento(alojamiento)
           .en_fechas(inicio, fin)
           .build())
```

#### 3. Factory Pattern
**Archivo:** `reservas/infra/factories.py`

Crea notificadores según ambiente:
- `ENV_TYPE=development` → ConsoleNotificador (imprime en consola)
- `ENV_TYPE=production` → EmailNotificador (envía emails)
```python
notificador = NotificadorFactory.crear()
notificador.enviar_confirmacion(reserva)
```

### Arquitectura
Vista (11 líneas)

↓

Service Layer

└─→ Builder (validaciones)

└─→ Factory (notificaciones)

↓



Modelos

***

### Beneficios

 **Vista delgada**: Solo 11 líneas (requisito: < 15)  
 **Validaciones centralizadas**: En el Builder  
 **Fácil de cambiar**: Factory permite cambiar notificador  
 **Testeable**: Service sin dependencias HTTP  
 **Transaccional**: Todo o nada con `@transaction.atomic`

### Configuración
```bash
# .env
ENV_TYPE=development  # o production
```

### Equipo
- David Rodriguez Espinosa, Luis Alfonso Agudelo Ramirez, Julián Lara Aristizabal
- Febrero 2026

