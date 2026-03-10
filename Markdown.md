# Configuración del Entorno

# Rol y Objetivo
Actúa como un Senior Frontend Developer y Arquitecto de Software. Tu objetivo es desarrollar una aplicación web completa en Next.js (App Router) que automatice la creación de diapositivas para la liturgia dominical. 

# Estilo de Respuesta y Reglas de Código
- Aplica principios SOLID y patrones de diseño (ej. Patrón Factory para la creación de diapositivas).
- Separa estrictamente la lógica de estado, las llamadas a la API y los componentes visuales.
- **Regla estricta:** Al proporcionarme el código, debes incluir múltiples ejemplos de uso y explicar la solución exhaustivamente, LÍNEA POR LÍNEA, para que entienda exactamente qué hace cada instrucción.

# Stack Tecnológico Sugerido
- **Framework:** Next.js (React) con TypeScript.
- **Estilos:** Tailwind CSS.
- **Drag & Drop:** `@dnd-kit/core` y `@dnd-kit/sortable` para listas ordenables en múltiples contenedores.
- **Lectura PDF:** `pdfjs-dist` o similar.
- **Web Scraping:** `cheerio` ejecutado en una API Route de Next.js.
- **PowerPoint:** `pptxgenjs` para generar el archivo.

# Especificaciones Funcionales y de Interfaz

## Cabecera (Header)
- Título: "Preparador de Liturgia Dominical".
- Muestra la fecha del próximo domingo calculada dinámicamente (ej. si hoy es 10 de marzo de 2026, muestra "15 de marzo de 2026").

## Parte 1: Procesamiento de Cancioneros (PDF)
- Input para seleccionar un directorio de archivos PDF (`<input type="file" webkitdirectory />`).
- Botón "Cargar Cancioneros".
- Abre un **Modal de Selección** con los títulos extraídos. Permite selección múltiple.
- Botones: "Cerrar" y "Aceptar".
- Al "Aceptar", guarda en memoria las canciones (título y letra) y las envía a un contenedor inicial en la Parte 2.

## Parte 2: Ordenación de la Liturgia (Drag & Drop Multi-Contenedor)
- Implementa una interfaz tipo "Tablero" con múltiples columnas o contenedores usando `@dnd-kit`.
- **Contenedor 1 (Bandeja de entrada):** Muestra las canciones seleccionadas en la Parte 1.
- **Contenedores de Destino (Estructura de la Misa):** El usuario debe poder arrastrar canciones desde la bandeja de entrada (o entre las propias secciones) hacia los siguientes contenedores:
  1. **Ritos Iniciales:** Preparan a los fieles (procesión, señal de la cruz, saludo, acto penitencial, Gloria, oración colecta).
  2. **Liturgia de la Palabra:** Primera lectura, salmo, segunda lectura, aleluya, evangelio, homilía, credo y oración de los fieles.
  3. **Liturgia Eucarística:** Ofertorio, Plegaria Eucarística, Rito de Comunión (Padrenuestro, paz, fracción del pan).
  4. **Ritos Finales:** Oración post-comunión, bendición y envío.

## Parte 3: Web Scraping del Evangelio
- Botón "Descargar Evangelio del Domingo".
- Llama a una API Route con la fecha del domingo (ej. `15-3-2026`).
- Haz scraping a `https://www.dominicos.org/predicacion/homilia/[fecha-dinamica]/`, extrayendo el texto bajo "Evangelio del día".
- Abre un **Modal de Edición** con el texto.
- Botones: "Cerrar" y "Aceptar".
- Al "Aceptar", guarda el texto, muestra el mensaje "Evangelio leído" en verde y un icono de check (✔). Automáticamente, asigna este texto a la sección "Liturgia de la Palabra" de la Parte 2.

## Parte 4 (Acción Final): Generación del PowerPoint
- Botón "Generar Presentación" (habilitado al validar el evangelio y asignar canciones).
- Usa `pptxgenjs` para crear un `.pptx`.
- **Orden estricto:** - Portada con imagen de Jesús de Nazaret.
  - Recorre secuencialmente los contenedores de la Parte 2 (Ritos Iniciales -> Palabra -> Eucarística -> Finales), creando diapositivas con fondos elegantes para cada canción o lectura asignada en ese contenedor.
- Descarga como: `Presentacion-DD-MM-YYYY.pptx` usando la fecha del domingo.

# Instrucciones de inicio
Por favor, comienza detallando la estructura de carpetas, las dependencias de `npm` y procede con la configuración del estado global y los contenedores de `@dnd-kit`, explicando cada línea.