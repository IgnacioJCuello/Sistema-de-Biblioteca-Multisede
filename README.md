# TPI 2026 · Tema 1 · Biblioteca

Sistema de préstamos locales e interbibliotecarios para una red de sedes. Implementado en Python 3.10+, FastAPI y SQLite. El archivo `Tema1 - Biblioteca.pdf` es el enunciado original de la cátedra y se conserva intacto.

## Inicio rápido

Abrir una terminal en la raíz del proyecto.

### 1. Crear el entorno e instalar las dependencias

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
```

Solo es necesario realizar este paso una vez o cuando cambien las dependencias.

### 2. Crear la base de demostración

```powershell
.\.venv\Scripts\python.exe -m backend.demo --db demo_biblioteca.db
```

Este comando carga sedes, socios, libros, ejemplares, préstamos, reservas y remitos de ejemplo.

El generador se niega a modificar una base existente. Si la base demo ya fue creada, omitir este paso.

### 3. Crear una cuenta de acceso

```powershell
.\.venv\Scripts\python.exe -m backend.services.usuarios --db demo_biblioteca.db --usuario personal
```

El programa solicitará una contraseña sin mostrarla en pantalla. Debe tener al menos 8 caracteres.

Usar como usuario:

```text
personal
```

La contraseña puede ser la que elijas al crear la cuenta.

### 4. Iniciar la aplicación

```powershell
.\.venv\Scripts\python.exe -m backend.web --db demo_biblioteca.db
```

Abrir:

```text
http://127.0.0.1:8000
```

La documentación interactiva de los endpoints está disponible en:

```text
http://127.0.0.1:8000/docs
```

Para detener el servidor, presionar `Ctrl+C` en la terminal.

Las sesiones finalizan al reiniciar el servidor.

## Reutilizar la base demo

Si la base demo y el usuario ya fueron creados anteriormente, solo es necesario iniciar el servidor:

```powershell
.\.venv\Scripts\python.exe -m backend.web --db demo_biblioteca.db
```

No repetir el generador ni crear nuevamente el usuario, salvo que se quiera generar una base nueva.

## Base vacía

También puede utilizarse una base vacía:

```powershell
.\.venv\Scripts\python.exe -m backend.services.usuarios --db biblioteca.db --usuario personal
.\.venv\Scripts\python.exe -m backend.web --db biblioteca.db
```

La base `biblioteca.db` se crea automáticamente si todavía no existe.

## Configuración

Los valores ajustables se encuentran en `backend/configuracion.json`.

| Clave | Uso | Valor inicial |
|---|---|---|
| `base_datos` | Base usada cuando no se indica `--db` | `biblioteca.db` |
| `puerto` | Puerto web cuando no se indica `--port` | `8000` |
| `plazo_dias` | Días entre la entrega y el vencimiento | `14` |
| `multa_diaria_centavos` | Multa por día de atraso, en centavos | `10000` |
| `filas_por_pagina` | Filas por página en las tablas | `10` |
| `idioma` | Formato regional de fechas y números | `es-AR` |
| `moneda` | Moneda utilizada | `ARS` |
| `espera_busqueda_ms` | Espera antes de filtrar al escribir | `300` |
| `tiempo_solicitud_ms` | Tiempo máximo de espera para solicitudes | `15000` |
| `duracion_aviso_ms` | Duración visible de los avisos | `4800` |

Reiniciar el servidor después de modificar este archivo para aplicar los cambios.

Las reglas de estados están definidas en `backend/models/modelo.py`. Los reportes están definidos en `backend/daos/reportes.py`.
## --------------------------------------------------------------------------------------------------------------------
## --------------------------------------------------------------------------------------------------------------------
## Uso opcional desde consola
## --------------------------------------------------------------------------------------------------------------------
## --------------------------------------------------------------------------------------------------------------------

La consola permite administrar o probar el sistema sin utilizar la interfaz web. Al utilizarla, especificar la base correspondiente con `--db`.

### Crear datos

```powershell
.\.venv\Scripts\python.exe -m backend --help
.\.venv\Scripts\python.exe -m backend --db biblioteca.db sede-crear "Centro" "San Martín 100" "351-111" "L-V 9-18"
.\.venv\Scripts\python.exe -m backend --db biblioteca.db sede-crear "Norte" "Colón 200" "351-222" "L-V 9-17"
.\.venv\Scripts\python.exe -m backend --db biblioteca.db socio-crear 12345678 "Ana Pérez" "ana@example.com"
.\.venv\Scripts\python.exe -m backend --db biblioteca.db libro-crear 9780000000001 "Diseño con objetos" "A. Autor" --anio 2026
.\.venv\Scripts\python.exe -m backend --db biblioteca.db ejemplar-crear EJ-001 1 1
.\.venv\Scripts\python.exe -m backend --db biblioteca.db disponibilidad
```

Consultar los registros creados:

```powershell
.\.venv\Scripts\python.exe -m backend --db biblioteca.db listar sedes
.\.venv\Scripts\python.exe -m backend --db biblioteca.db listar socios
.\.venv\Scripts\python.exe -m backend --db biblioteca.db listar libros
.\.venv\Scripts\python.exe -m backend --db biblioteca.db listar ejemplares
```

Los IDs necesarios para las operaciones se asignan automáticamente y pueden consultarse con estos comandos.

### Préstamo local

```powershell
.\.venv\Scripts\python.exe -m backend --db biblioteca.db prestamo-solicitar 1 1 1 1
.\.venv\Scripts\python.exe -m backend --db biblioteca.db prestamo-entregar 1
.\.venv\Scripts\python.exe -m backend --db biblioteca.db prestamo-devolver 1 --condicion BUENO
```

### Préstamo entre sedes

Los números `1 1 1 2` representan:

- Socio `1`
- Ejemplar `1`
- Sede de origen `1`
- Sede de destino `2`

```powershell
.\.venv\Scripts\python.exe -m backend --db biblioteca.db prestamo-solicitar 1 1 1 2
.\.venv\Scripts\python.exe -m backend --db biblioteca.db listar remitos
.\.venv\Scripts\python.exe -m backend --db biblioteca.db remito-avanzar 1 EMPAQUETADO --detalle "Caja sellada"
.\.venv\Scripts\python.exe -m backend --db biblioteca.db remito-avanzar 1 DESPACHADO --detalle "Sale de Centro"
.\.venv\Scripts\python.exe -m backend --db biblioteca.db remito-avanzar 1 RECIBIDO --detalle "Ingresa en Norte"
.\.venv\Scripts\python.exe -m backend --db biblioteca.db remito-historial 1
.\.venv\Scripts\python.exe -m backend --db biblioteca.db prestamo-entregar 2
.\.venv\Scripts\python.exe -m backend --db biblioteca.db prestamo-devolver 2 --condicion BUENO
```

Al devolver un préstamo interbibliotecario se crea un remito de regreso. Al recibirlo en la sede de origen, el ejemplar vuelve a estar disponible o queda en revisión si fue devuelto dañado.

### Reservas y administración

```powershell
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reserva-crear 1 1 1
.\.venv\Scripts\python.exe -m backend --db biblioteca.db listar reservas
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reserva-cancelar 1
.\.venv\Scripts\python.exe -m backend --db biblioteca.db socio-editar 1 --habilitado 0
.\.venv\Scripts\python.exe -m backend --db biblioteca.db sede-editar 2 --activa 0
.\.venv\Scripts\python.exe -m backend --db biblioteca.db libro-editar 1 --titulo "Nuevo título"
.\.venv\Scripts\python.exe -m backend --db biblioteca.db revision-cerrar 1 --apto 1
```

`revision-cerrar` solamente corresponde a ejemplares en estado `EN_REVISION`.

Las sedes y socios utilizan baja o inhabilitación lógica para conservar el historial. Se pueden editar la dirección, contacto y horarios de las sedes, así como el nombre y correo de los socios.

### Reportes

```powershell
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reporte activos_transito
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reporte vencidos_multas
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reporte mas_solicitados
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reporte disponibilidad
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reporte logistica
.\.venv\Scripts\python.exe -m backend --db biblioteca.db reporte movimientos
```

Las consultas agregadas y sus alcances están documentados en [DISEÑO.md](DISEÑO.md).

## Pruebas

Las pruebas utilizan bases SQLite temporales independientes:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s backend/tests -v
```

Cubren circuitos local e interbibliotecario, trazabilidad, persistencia, reservas, duplicados, bajas lógicas, fechas, multas, reportes, ediciones parciales, comandos de consola y API web.

## Organización

```text
backend/
  controllers/   Endpoints FastAPI y validación
  services/      Casos de uso y autenticación
  database/      Conexión SQLite y esquema
  daos/          Operaciones de persistencia y reportes
  models/        Entidades y reglas de negocio
  tests/         Pruebas automáticas
  configuracion.json
  requirements.txt
  __main__.py
  web.py
  demo.py

frontend/
  index.html
  login.html
  css/
  js/
```

En la raíz permanecen el enunciado y la documentación:

- [DISEÑO.md](DISEÑO.md): dominio y patrones.
- [DESIGN.md](DESIGN.md): diseño.
- [UX-CONTRACT.md](UX-CONTRACT.md): interacción y experiencia de usuario.

La base `backend/database/biblioteca.db` se crea automáticamente al ejecutar el primer comando. Para comenzar una base nueva, utilizá otra ruta con `--db`.
