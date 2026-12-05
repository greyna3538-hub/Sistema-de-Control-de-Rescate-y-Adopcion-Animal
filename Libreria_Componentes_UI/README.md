# Sistema de Diseño UI — Rescate Animal GonRey

Guía de estilos y biblioteca de componentes visuales reutilizables desarrollada para estandarizar la interfaz gráfica del Sistema de Gestión de Rescates y Adopciones Animales **GonRey** (*Salvar, Cuidar y Devolver la Esperanza*).

## Estructura del Proyecto
* `index.html`: Catálogo de demostración visual con ejemplos interactivos de cada componente.
* `style.css`: Hoja de estilos principal con variables corporativas (`:root`), reset del modelo de cajas y clases modulares.
* `README.md`: Documentación y guía rápida de implementación.

## Guía de Uso de Componentes

### 1. Paleta Corporativa (`:root`)
* `--color-primario` (`#1b4d2e`): Identidad institucional y acciones principales.
* `--color-secundario` (`#9e5a2b`): Elementos de apoyo y acciones secundarias.
* `--color-exito` (`#4e8228`), `--color-advertencia` (`#b7791f`), `--color-peligro` (`#c53030`): Estados operativos y niveles de urgencia.

### 2. Botones
Asigne la clase base `.btn` combinada con una variante de acción:
* `.btn .btn-primario`: Registrar rescates, guardar o confirmar procesos.
* `.btn .btn-secundario`: Consultar fichas o acciones complementarias.
* `.btn .btn-peligro`: Reportar emergencias o acciones críticas.

### 3. Formularios
Aplique la clase `.form-control` sobre etiquetas `<input>` y `<select>` dentro de un contenedor `.form-group`.

### 4. Alertas de Urgencia (Badges)
Utilice `.badge` acompañado del nivel de prioridad del caso:
* `.badge .badge-alta`: Atención veterinaria inmediata.
* `.badge .badge-media`: En observación o resguardo temporal.
* `.badge .badge-baja`: Listo para adopción o reinserción.

### 5. Tarjetas de Casos (Cards)
Contenedor `.card` dentro de `.grid-cards`, estructurado con `.card-body` (contenido principal), `.card-badge-esquina` (indicador superior) y `.card-footer` (botones de acción).
