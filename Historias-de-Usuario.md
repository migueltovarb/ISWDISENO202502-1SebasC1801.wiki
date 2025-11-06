# 🐾 Historias de Usuario – Sistema de Gestión Veterinaria

A continuación, se presentan las historias de usuario que describen las principales funcionalidades del sistema veterinario, junto con sus criterios de aceptación, prioridad y estado actual de desarrollo.

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-01** | Como administrador, quiero registrar nuevas mascotas con su información básica (nombre, especie, edad, dueño y motivo de la cita), para mantener actualizados los datos en el sistema. | - El formulario debe validar los campos obligatorios.<br>- Se debe mostrar un mensaje de confirmación al registrar.<br>- Los datos deben almacenarse correctamente en el sistema. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-02** | Como usuario, quiero poder registrar mi cuenta en el sistema con mis datos personales, para acceder a las funciones disponibles de la veterinaria. | - Se deben validar los campos obligatorios.<br>- El sistema debe verificar que el correo no esté registrado previamente.<br>- Debe mostrarse un mensaje de confirmación al completar el registro. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-03** | Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder a las opciones personalizadas del sistema. | - Debe mostrarse un mensaje de error si las credenciales son incorrectas.<br>- El inicio de sesión debe redirigir a la página principal del usuario.<br>- Las sesiones deben mantenerse activas mientras el usuario no cierre la aplicación. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-04** | Como usuario, quiero registrar a mi mascota en mi perfil para que el veterinario tenga su información disponible durante las citas. | - Se deben solicitar los datos básicos de la mascota.<br>- Se debe mostrar confirmación de registro exitoso.<br>- El usuario debe poder ver sus mascotas registradas. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-05** | Como usuario, quiero poder agendar una cita médica para mi mascota seleccionando fecha, hora y motivo, para recibir atención veterinaria. | - Solo deben mostrarse las fechas y horas disponibles.<br>- Debe mostrarse confirmación al agendar.<br>- Los datos de la cita deben guardarse correctamente. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-06** | Como administrador, quiero ver un listado de todas las citas agendadas para gestionar la atención veterinaria. | - Deben visualizarse las citas con sus datos completos.<br>- Debe poder filtrarse por fecha o veterinario.<br>- El listado debe actualizarse automáticamente. | Media | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-07** | Como veterinario, quiero consultar la información médica y general de cada mascota antes de la cita, para brindar una mejor atención. | - Debe mostrarse la información básica y el historial médico de la mascota.<br>- Los datos deben ser precisos y estar actualizados.<br>- Solo el veterinario autorizado debe tener acceso a esta información. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-08** | Como usuario, quiero recibir una notificación o recordatorio de mi cita veterinaria, para no olvidarla. | - El sistema debe enviar recordatorios al correo registrado.<br>- Debe incluir la fecha, hora y motivo de la cita.<br>- El mensaje debe ser claro y confirmable. | Media | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-09** | Como administrador, quiero poder eliminar o editar citas en caso de errores o cambios en el horario. | - Debe pedirse confirmación antes de eliminar.<br>- Los cambios deben guardarse correctamente.<br>- Se debe notificar al usuario sobre la modificación. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-10** | Como usuario, quiero poder cancelar una cita previamente agendada, en caso de no poder asistir. | - Debe pedirse confirmación antes de cancelar.<br>- El sistema debe actualizar el estado de la cita.<br>- Debe notificarse al administrador. | Media | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-11** | Como veterinario, quiero registrar observaciones médicas después de cada cita, para mantener actualizado el historial clínico. | - El sistema debe permitir añadir notas o diagnósticos.<br>- Los datos deben almacenarse correctamente.<br>- Solo el veterinario puede editar las observaciones. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-12** | Como usuario, quiero ver el historial médico de mi mascota para conocer los tratamientos y diagnósticos previos. | - Debe mostrarse una lista cronológica de las citas.<br>- Solo el dueño de la mascota debe acceder a esta información.<br>- Los datos deben mostrarse de forma clara. | Media | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-13** | Como administrador, quiero gestionar los usuarios del sistema (crear, editar, eliminar), para mantener el control del acceso. | - Se debe validar que el administrador tenga permisos.<br>- Los cambios deben guardarse correctamente.<br>- El sistema debe mostrar confirmación en cada acción. | Alta | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-14** | Como usuario, quiero poder actualizar mis datos personales (nombre, correo, teléfono), para mantener mi información al día. | - Debe validarse que los campos no estén vacíos.<br>- Se debe mostrar mensaje de confirmación.<br>- Los cambios deben reflejarse inmediatamente. | Media | En desarrollo |

---

| ID | Historia de Usuario | Criterios de Aceptación | Prioridad | Estado |
|----|----------------------|--------------------------|------------|---------|
| **HU-15** | Como visitante, quiero poder navegar por la página de la veterinaria para conocer los servicios, horarios y ubicación, sin necesidad de registrarme. | - Debe haber secciones informativas claras.<br>- El sitio debe ser navegable y responsive.<br>- No debe requerirse inicio de sesión. | Baja | En desarrollo |
