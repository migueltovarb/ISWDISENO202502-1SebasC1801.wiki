# ⚙️ Requerimientos No Funcionales

| Requerimiento Nro. | **RQNF-001** |
|--------------------|--------------|
| **Nombre** | Rendimiento del sistema |
| **Descripción** | El sistema deberá responder a las solicitudes del usuario en un tiempo razonable (menos de 5 segundos) bajo condiciones normales de uso. |
| **Funcional** |  | **No funcional** | **X** |
| **Criterios de aceptación** | - El tiempo promedio de carga de las páginas no debe superar los 5 segundos.<br>- Las operaciones básicas (registro, login, agendar cita) deben ejecutarse sin errores visibles.<br>- El sistema debe mantenerse estable con varios usuarios simultáneos en pruebas locales. |

---

| Requerimiento Nro. | **RQNF-002** |
|--------------------|--------------|
| **Nombre** | Seguridad de datos |
| **Descripción** | Los datos de los usuarios y mascotas deben estar protegidos y no ser accesibles sin autorización. |
| **Funcional** |  | **No funcional** | **X** |
| **Criterios de aceptación** | - Las contraseñas deben almacenarse cifradas o protegidas mediante hash.<br>- Solo usuarios autenticados pueden acceder a información privada.<br>- Debe evitarse mostrar información sensible en la interfaz pública. |

---

| Requerimiento Nro. | **RQNF-003** |
|--------------------|--------------|
| **Nombre** | Disponibilidad y mantenimiento |
| **Descripción** | El sistema debe estar disponible la mayor parte del tiempo y permitir ajustes o correcciones sin afectar el funcionamiento general. |
| **Funcional** |  | **No funcional** | **X** |
| **Criterios de aceptación** | - El sistema debe poder iniciarse y funcionar correctamente en todo momento durante las pruebas.<br>- Las actualizaciones menores deben realizarse sin pérdida de información.<br>- En caso de fallas, debe poder reiniciarse el sistema sin comprometer los datos guardados. |


