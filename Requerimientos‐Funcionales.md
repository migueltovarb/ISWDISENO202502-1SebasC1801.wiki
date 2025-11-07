# ⚙️ Requerimientos Funcionales

| Requerimiento Nro. | **RQ-001** |
|--------------------|------------|
| **Nombre** | Registro de usuarios |
| **Detalle** | El sistema permitirá registrar nuevos usuarios con datos personales, correo y rol asignado (veterinario o usuario común). |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - Todos los campos obligatorios deben completarse.<br>- El correo no debe estar registrado previamente.<br>- El sistema mostrará un mensaje de confirmación al completar el registro. |

---

| Requerimiento Nro. | **RQ-002** |
|--------------------|------------|
| **Nombre** | Autenticación de usuarios |
| **Detalle** | El sistema permitirá a los usuarios iniciar sesión mediante correo y contraseña válidos para acceder a sus funcionalidades. |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - El sistema debe validar credenciales antes de permitir el acceso.<br>- Si las credenciales son incorrectas, se mostrará un mensaje de error.<br>- La sesión debe mantenerse activa mientras el usuario no cierre sesión. |

---

| Requerimiento Nro. | **RQ-003** |
|--------------------|------------|
| **Nombre** | Registro de mascotas |
| **Detalle** | El sistema permitirá registrar mascotas con sus datos básicos: nombre, especie, raza, edad y dueño asociado. Solo el personal autorizado podrá eliminar o modificar esta información. |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - El registro debe incluir todos los campos obligatorios.<br>- Solo los veterinarios podrán modificar o eliminar registros.<br>- Se debe confirmar el registro exitoso con un mensaje. |

---

| Requerimiento Nro. | **RQ-004** |
|--------------------|------------|
| **Nombre** | Agendar cita médica |
| **Detalle** | El sistema permitirá a los usuarios agendar citas para sus mascotas seleccionando la fecha y hora disponibles. La asignación de tipo y prioridad de la cita será responsabilidad del veterinario. |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - Las citas no deben solaparse con otras ya registradas.<br>- El sistema debe validar la disponibilidad del veterinario.<br>- Se notificará al usuario al registrar la cita exitosamente. |

---

| Requerimiento Nro. | **RQ-005** |
|--------------------|------------|
| **Nombre** | Consultar citas agendadas |
| **Detalle** | El sistema mostrará al usuario la lista de citas médicas programadas para sus mascotas, indicando fecha, hora y estado de cada una. |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - El usuario podrá visualizar todas las citas registradas.<br>- Se debe mostrar la información relevante: fecha, hora y estado.<br>- La lista debe actualizarse en tiempo real ante cambios. |

---

| Requerimiento Nro. | **RQ-006** |
|--------------------|------------|
| **Nombre** | Visualización del historial de mascotas |
| **Detalle** | El sistema permitirá a los veterinarios acceder al registro completo de todas las mascotas registradas en el sistema. |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - Solo veterinarios autenticados podrán acceder al historial.<br>- La información debe mostrarse organizada por nombre o ID.<br>- Se debe poder filtrar por especie o dueño. |

---

| Requerimiento Nro. | **RQ-007** |
|--------------------|------------|
| **Nombre** | Gestión de prioridades y tipos de cita |
| **Detalle** | El sistema permitirá al veterinario asignar o modificar la prioridad y tipo de las citas médicas según el caso. |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - Solo el veterinario podrá modificar la prioridad y tipo de cita.<br>- Los cambios deben reflejarse inmediatamente en el sistema.<br>- Se debe registrar la fecha y hora de modificación. |

---

| Requerimiento Nro. | **RQ-008** |
|--------------------|------------|
| **Nombre** | Administración de usuarios y mascotas |
| **Detalle** | El sistema permitirá al veterinario gestionar los registros de mascotas (crear, actualizar o eliminar) según las políticas del sistema. |
| **Funcional** | X | **No funcional** | |
| **Criterios de aceptación** | - Solo veterinarios autenticados pueden realizar cambios.<br>- El sistema solicitará confirmación antes de eliminar un registro.<br>- Los cambios deben reflejarse inmediatamente en la interfaz. |


