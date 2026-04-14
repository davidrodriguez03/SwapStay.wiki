<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Migración a Microservicios (Strangler Pattern)</h1>
<h2>1. Contexto del proyecto</h2>
<p>SwapStay es una plataforma de arrendamiento de alojamientos para estudiantes, construida como monolito en Django. Este documento describe la aplicación del <strong>Strangler Pattern</strong> para extraer la lógica de cotización de reservas hacia un microservicio independiente en Flask.</p>
<hr>
<h2>2. Matriz de decisión</h2>
<p>Se evaluaron los módulos del sistema usando tres criterios:</p>
<ul>
<li><strong>Frecuencia de cambio</strong>: ¿El módulo requiere actualizaciones constantes?</li>
<li><strong>Consumo de recursos</strong>: ¿Es un proceso pesado que podría bloquear el monolito?</li>
<li><strong>Acoplamiento con BD</strong>: ¿Qué tan entrelazado está con la base de datos?</li>
</ul>

Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento BD
-- | -- | -- | --
Cálculo de cotización (ReservaBuilder.build()) | Alta — las reglas de negocio (precio mínimo, duración mínima) cambian con frecuencia | Alto — ejecutado en cada intento de reserva antes de confirmar | Bajo — lógica puramente matemática, sin consultas a BD ✅
Crear reserva (ReservaService) | Media — flujo estable pero con lógica transaccional | Medio — involucra varias escrituras en BD | Alto — depende de Estudiante, Alojamiento, Reserva
Listar alojamientos (ListarAlojamientosDisponiblesAPIView) | Baja — raramente cambia | Bajo — simple SELECT | Alto — acoplado al ORM de Django
Notificaciones (NotificadorFactory) | Alta — canal de notificación puede cambiar (email, SMS, push) | Medio — llamadas externas bloqueantes | Bajo — no accede a BD directamente


<hr>
<p><em>Taller 02 — Arquitectura de Software 2026 | Prof. Nicolás Ramírez Vélez</em></p></body></html><!--EndFragment-->
</body>
</html>