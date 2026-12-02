# Historias de Usuario — Proyecto Barbería

Este documento recopila las **54 historias de usuario** del sistema SaaS de gestión y reservas para barberías, organizadas en 7 módulos funcionales.

---

## Módulo 1: Onboarding, Multi-Tenancy y Seguridad (HU-01 a HU-08)

### HU-01: Registro de Barbería

Como dueño de barbería, quiero registrarme con el nombre de mi negocio, correo, teléfono y contraseña para crear mi espacio de trabajo en menos de 2 minutos.

### HU-02: Generación de Slug Único

Como dueño de barbería, quiero que el sistema genere automáticamente un enlace web personalizado (ej. `https://app.com/barberia-imperio`) y valide si está disponible para compartirlo en mis redes sociales.

### HU-03: Aislamiento de Datos

Como dueño de barbería, quiero tener la certeza de que ningún usuario de otra barbería pueda consultar, modificar o ver mis clientes, citas o finanzas.

### HU-04: Gestión de Múltiples Sedes

Como dueño de una marca con varias sucursales, quiero crear y administrar más de una sede bajo mi misma cuenta principal sin tener que cerrar sesión.

### HU-05: Inicio de Sesión por Roles

Como usuario del sistema (SuperAdmin, Dueño, Barbero), quiero iniciar sesión y ser redirigido únicamente a las vistas permitidas según mi rol.

### HU-06: Privacidad de Datos de Clientes

Como dueño de barbería, quiero que mis barberos puedan ver el nombre e historial de cortes de un cliente, pero que su número de teléfono aparezca parcialmente oculto para evitar fugas de base de datos.

### HU-07: Recuperación de Contraseña

Como usuario registrado, quiero restablecer mi contraseña mediante un enlace enviado a mi correo electrónico en caso de olvidarla.

### HU-08: Auditoría de Acciones Críticas

Como dueño de barbería, quiero que quede registrado qué usuario canceló una cita o modificó un pago y a qué hora lo hizo, sin permitir borrar registros definitivamente.

---

## Módulo 2: Configuración del Negocio, Barberos y Servicios (HU-09 a HU-17)

### HU-09: Gestión de Servicios

Como dueño, quiero crear, editar y desactivar servicios indicando nombre, descripción, precio y duración en minutos (ej. Corte 30 min, Corte + Barba 45 min).

### HU-10: Creación de Combos

Como dueño, quiero agrupar servicios en paquetes promocionales con una duración total y precio especial.

### HU-11: Gestión de Barberos

Como dueño, quiero registrar a mis barberos asignándoles nombre, foto de perfil, sede donde trabajan y porcentaje de comisión por defecto.

### HU-12: Comisiones Personalizadas

Como dueño, quiero configurar porcentajes de comisión distintos según el tipo de servicio (ej. 50% en corte en silla, 70% en domicilio, 10% en venta de productos).

### HU-13: Horarios Laborales por Barbero

Como dueño o barbero, quiero definir los días y franjas horarias en las que atiende cada profesional (incluyendo turnos partidos, ej. 8:00–12:00 y 14:00–20:00).

### HU-14: Barberos Flotantes entre Sedes

Como dueño con múltiples sucursales, quiero asignar que un barbero trabaje ciertos días en una sede y otros días en otra sin que se crucen sus horarios.

### HU-15: Bloqueos de Tiempo / Descansos

Como barbero o dueño, quiero bloquear franjas específicas de mi agenda (hora de almuerzo, cita médica, vacaciones) para que no aparezcan disponibles al público.

### HU-16: Configuración de Servicio a Domicilio

Como dueño, quiero activar qué barberos realizan domicilios, en qué horario y definir un tiempo de desplazamiento (buffer) antes y después del servicio para bloquear traslados.

### HU-17: Personalización de Perfil Público

Como dueño, quiero subir el logo de mi barbería, dirección, enlace de Google Maps y redes sociales para que se muestren en mi página de reservas.

---

## Módulo 3: Página Pública de Reservas — Experiencia del Cliente (HU-18 a HU-26)

### HU-18: Reserva Sin Contraseña

Como cliente, quiero agendar mi cita ingresando únicamente mi nombre y número de WhatsApp, sin tener que crear usuario ni recordar contraseñas.

### HU-19: Selección de Sede

Como cliente de una barbería con varias sucursales, quiero elegir primero en qué sede quiero atenderme antes de ver barberos y horarios.

### HU-20: Selección de Servicio y Barbero

Como cliente, quiero elegir uno o varios servicios y seleccionar mi barbero preferido o la opción "Cualquiera disponible".

### HU-21: Cálculo Real de Disponibilidad

Como cliente, quiero ver únicamente los días y horas reales en los que cabe la duración total de mi servicio sin solaparse con otras citas o bloqueos.

### HU-22: Prevención de Doble Reserva

Como cliente, si intento confirmar un turno al mismo segundo que otra persona, quiero recibir un aviso claro de que el horario acaba de ocuparse y ver las horas cercanas disponibles.

### HU-23: Solicitud de Domicilio

Como cliente, quiero poder seleccionar la modalidad a domicilio (si la barbería la ofrece), ingresar mi dirección exacta y ver el recargo correspondiente.

### HU-24: Comprobante de Reserva

Como cliente, al confirmar mi cita quiero ver un resumen en pantalla con fecha, hora, sede, barbero, valor y un botón para agregarla a mi calendario.

### HU-25: Cancelación o Reprogramación por Enlace

Como cliente, quiero poder cancelar o reprogramar mi cita desde un enlace único enviado en mi confirmación, respetando el tiempo mínimo de anticipación configurado por la barbería.

### HU-26: Control de Inasistencias / No-Show

Como dueño, quiero que si un número de teléfono acumula un límite de citas incumplidas, el sistema le restrinja agendar sin abono previo.

---

## Módulo 4: Operación Diaria, Agenda y Atención en Silla (HU-27 a HU-35)

### HU-27: Vista de Agenda Diaria por Columnas

Como dueño o recepcionista, quiero ver la agenda del día dividida en columnas por cada barbero para identificar de un vistazo quién está ocupado y quién está libre.

### HU-28: Filtro de Agenda por Barbero

Como barbero, quiero ver desde mi celular únicamente mi lista cronológica de citas del día y de la semana.

### HU-29: Turno Rápido / Walk-in

Como dueño o barbero, quiero registrar en menos de 10 segundos a un cliente que llega al local sin cita previa, asignándole el primer espacio libre disponible.

### HU-30: Cambio de Estado de Cita

Como barbero o dueño, quiero marcar una cita como En atención, Completada, No asistió o Cancelada con un solo toque.

### HU-31: Reasignación de Cita

Como dueño, quiero poder mover una cita a otra hora o cambiarla de barbero arrastrando o editando el turno si ocurre un imprevisto en el local.

### HU-32: Reasignación Masiva por Ausencia

Como dueño, si un barbero se enferma o falta hoy, quiero ver todas sus citas del día para reasignarlas rápido a otros barberos o notificar a los clientes.

### HU-33: Pasaporte de Estilo del Cliente

Como barbero, quiero guardar notas técnicas sobre el corte realizado (ej. "Degradado medio con 0.5, barba con navaja") y adjuntar una foto opcional para consultarla en su próxima visita.

### HU-34: Historial del Cliente

Como barbero o dueño, quiero ver cuántas veces ha venido un cliente, cuál es su barbero habitual y cuándo fue su última visita.

### HU-35: Pantalla de Sala de Espera

Como dueño, quiero abrir una vista limpia para proyectar en un televisor o tablet del local que muestre qué cliente está siendo atendido y quién sigue en turno.

---

## Módulo 5: Caja, Vales, Inventario y Liquidación (HU-36 a HU-44)

### HU-36: Cobro de Cita y Congelamiento de Comisión

Como dueño o cajero, quiero registrar el pago al completar una cita seleccionando el método de pago (Efectivo, Nequi/Transferencia, Tarjeta) y que el sistema calcule y congele la comisión del barbero en ese instante.

### HU-37: Pagos Mixtos y Propinas

Como cajero, quiero registrar un pago dividido (ej. mitad efectivo, mitad transferencia) e incluir un monto de propina que vaya 100% al barbero sin afectar el cálculo de comisiones.

### HU-38: Registro de Vales / Adelantos

Como dueño, quiero registrar adelantos de dinero en efectivo entregados a un barbero durante el día con una nota explicativa para descontarlos automáticamente de su pago.

### HU-39: Venta Rápida de Productos

Como dueño o barbero, quiero registrar la venta de productos físicos (ceras, shampoos, minoxidil, bebidas) vinculada o no a una cita, descontando el stock automáticamente.

### HU-40: Control Básico de Inventario

Como dueño, quiero gestionar el catálogo de productos por sede con su precio de venta, costo y alertas cuando queden pocas unidades.

### HU-41: Registro de Gastos Operativos

Como dueño, quiero registrar salidas de dinero de la caja (compra de cuchillas, café, servicios públicos) para conocer la utilidad real del negocio.

### HU-42: Liquidación de Comisiones por Rango

Como dueño, quiero generar un reporte por fechas (diario, semanal, quincenal) que muestre por cada barbero: total producido, comisión ganada, propinas, menos vales entregados y saldo neto a pagar.

### HU-43: Transparencia de Ganancias para el Barbero

Como barbero, quiero consultar desde mi cuenta cuánto llevo producido hoy, cuánto llevo acumulado en la semana y el historial de vales que he pedido.

### HU-44: Cierre de Caja Diario

Como dueño, quiero realizar el cierre de caja del día comparando el dinero esperado por método de pago contra el dinero físico contado en caja.

---

## Módulo 6: Notificaciones, Fidelización y Retención (HU-45 a HU-48)

### HU-45: Confirmación Automática por Correo

Como cliente, quiero recibir un correo electrónico inmediato al agendar o cancelar mi cita con todos los detalles.

### HU-46: Recordatorio por WhatsApp en 1 Clic

Como dueño o barbero, quiero tener un botón junto a cada cita próxima que abra WhatsApp con un mensaje prearmado y personalizado listo para enviar sin costo de API.

### HU-47: Recordatorios Automáticos Programados

Como dueño en plan Pro, quiero que el sistema envíe automáticamente un mensaje de recordatorio 2 horas antes de la cita para reducir las inasistencias.

### HU-48: Lista de Reactivación de Clientes

Como dueño, quiero ver un listado automático de clientes que llevan más de 30 días sin cortarse el cabello con un botón directo para escribirles por WhatsApp e invitarlos a volver.

---

## Módulo 7: Monetización SaaS y Panel SuperAdmin (HU-49 a HU-54)

### HU-49: Periodo de Prueba Automático

Como nueva barbería registrada, quiero recibir automáticamente 14 días de prueba gratuita con acceso completo al sistema sin necesidad de ingresar tarjeta.

### HU-50: Gestión de Planes y Suscripciones

Como dueño de barbería, quiero ver el estado de mi suscripción, elegir plan (Mensual, Trimestral, Anual) y pagar mediante pasarela local (Wompi / MercadoPago / Nequi / PSE).

### HU-51: Bloqueo Gradual por Mora

Como administrador del SaaS, quiero que si una barbería vence su periodo de prueba o factura, primero muestre una alerta de pago y tras unos días de gracia suspenda su link público de reservas hasta que regularice el pago.

### HU-52: Panel Global de SuperAdmin

Como fundador del SaaS, quiero ver un dashboard con el total de barberías registradas, barberías activas vs. en prueba, total de citas procesadas y métricas de ingresos recurrentes (MRR).

### HU-53: Activación y Soporte Manual

Como SuperAdmin, quiero poder activar, extender días de prueba o suspender manualmente cualquier barbería desde mi panel en caso de acuerdos comerciales o soporte.

### HU-54: Métricas de Adopción por Inquilino

Como SuperAdmin, quiero ver cuántas citas ha creado cada barbería en los últimos 7 días para detectar cuáles están abandonando el sistema y contactarlas a tiempo.
