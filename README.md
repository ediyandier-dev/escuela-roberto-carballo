# Escuela de Música Roberto Carballo

Página web y app de gestión de la Escuela de Música Roberto Carballo.
Calle de los Olivos 9, Benidorm · +34 666 28 11 28

## Qué hay en este repositorio

| Carpeta | Qué es |
|---|---|
| `admin/index.html` | Panel de administración: pagos, facturas por WhatsApp, alumnos agrupados por profesor, calendario de clases, liquidaciones de profesores y copia de seguridad. |
| `web-principal/index.html` | Web pública original de la escuela (un solo archivo): instrumentos con sonido, formulario de primera clase por WhatsApp. |
| `web-v2/index.html` | Web pública versión 2, estilo limpio en violeta, con más interacciones. |

## Panel de administración

Todo el panel es un solo archivo HTML, sin instalar nada.

Funciones principales:

- **Pagos**: por mes, pagados y pendientes, y un botón para generar los cobros del mes con la cuota de cada alumno.
- **Facturas**: en PDF, que se envían por WhatsApp. Se pueden ver por alumno o por profesor.
- **Alumnos**: agrupados por profesor, con su instrumento, teléfono, cuota mensual y días de clase fija.
- **Calendario**: clases con hora, que se repiten cada semana hasta final de curso. Se pueden editar una sola o esa y las siguientes.
- **Profesores**: lo que le toca cobrar a cada uno (un % de lo que pagan sus alumnos), su hoja de pago por WhatsApp y un código personal para consultar sus datos.
- **Mis datos**: datos de la escuela para las facturas, acceso del administrador (usuario, correo, contraseña o PIN) y copia de seguridad.

Instrumentos: canto, guitarra, piano, batería, violín, viola, jardín musical, ukelele, bajo, acordeón y percusión menor (cajón, bongós, maracas, güiro).

### Dónde se guardan los datos

- **Abierto como artifact en Claude** (https://claude.ai/artifact/AwuxzMj3aVWrd1aWhK6wi6): los datos se guardan en la cuenta de Claude del dueño, y los profesores pueden entrar con su código.
- **Abierto como página normal** (por ejemplo, con GitHub Pages): los datos se guardan solo en ese navegador y el acceso de los profesores no funciona. Para pasar los datos de un sitio a otro, usa «Mis datos → Descargar copia / Restaurar copia».

Este repositorio guarda el **código**, no los datos de los alumnos. Los datos nunca se suben aquí.

## Administración en Floot (V2)

Además del panel de `admin/`, existe una app de administración en Floot (PWA con base de datos propia) con alumnos por profesor, clases repetidas, facturas con IVA incluido y estados de clase. Su código vive en Floot, no en este repositorio.

Reglas de cobro: falta en clase grupal, se cobra; falta en clase individual, no se cobra.
