# 🦙 Ollama Dashboard SPA

¡Una interfaz web premium, ultraligera, responsive y **100% local** para la gestión integral y el uso interactivo de tus servidores **Ollama**! 

Con un diseño sofisticado inspirado en sistemas de desarrollo modernos (con soporte completo para temas oscuro y claro), esta aplicación web se compone de un **único archivo HTML autónomo** que no requiere compilación, servidores intermedios ni instalaciones complejas. Se comunica directamente con tu API local de Ollama a través de tu navegador.

---

## 🎯 ¿Para qué sirve?

**Ollama Dashboard SPA** es un centro de control y entorno interactivo (Playground) diseñado para exprimir al máximo el ecosistema de Ollama. Sirve para:
* **Interactuar:** Chatear de forma fluida (con streaming) con tus LLMs locales y aplicar roles/personajes personalizados en segundos.
* **Controlar y Monitorizar:** Ver el estado del servidor en tiempo real, saber qué modelos están consumiendo recursos de tu tarjeta gráfica (VRAM) y liberarlos cuando no los necesites.
* **Descargar y Crear:** Instalar modelos desde la biblioteca oficial de Ollama o directamente desde HuggingFace, así como crear modelos personalizados a partir de archivos GGUF locales o subiéndolos desde tu navegador.
* **Evaluar y Comparar:** Ejecutar el mismo prompt en paralelo en varios modelos a la vez para evaluar tiempos de respuesta, velocidad de procesamiento y calidad del texto.

---

## 🛡️ Ventajas de Privacidad: 100% en tu PC

> [!IMPORTANT]
> **Privacidad absoluta garantizada.** Todo el procesamiento, almacenamiento de datos y comunicación ocurre localmente en tu ordenador.

* **Sin Servidores Externos:** No hay intermediarios, telemetría oculta ni servicios en la nube. La aplicación se ejecuta por completo en tu navegador web.
* **Conexión Directa:** El navegador realiza peticiones directamente al puerto local de tu Ollama (`http://localhost:11434` o la dirección IP que configures).
* **Persistencia Local (Local Storage):** Tus configuraciones multi-servidor, el historial completo de chats, tus roles personalizados y tus preferencias estéticas se guardan en el `localStorage` de tu propio navegador. **Tus datos nunca salen de tu PC.**

---

## ✨ Características Principales y Apartados

Ollama Dashboard SPA cuenta con una amplia gama de herramientas distribuidas en pestañas dinámicas. A continuación se detalla cada apartado junto con su captura de pantalla correspondiente:

### 1. 📊 Dashboard (Panel General)
* Estado de conexión en tiempo real con el servidor configurado.
* Estadísticas clave: número de modelos instalados, modelos cargados en memoria activa y espacio en disco ocupado.
* Contador de datos locales (chats e instrucciones de roles salvados).
* **Modelos Activos Ahora:** Lista los modelos en memoria con sus especificaciones de carga en VRAM.

![Apartado Dashboard](./assets/dashboard.png)

---

### 2. 📦 Modelos Instalados
* Vista en cuadrícula de todos tus modelos con información de tamaño, tipo de cuantización (ej: `Q4_K_M`), arquitectura base y fecha de modificación.
* Acciones rápidas para:
  * 💬 **Chat:** Abrir una conversación inmediata con ese modelo.
  * 🔄 **Actualizar:** Realizar un *repull* individual para descargar la versión más reciente del modelo.
  * 🗑 **Eliminar:** Borrar el modelo físicamente del disco con confirmación de seguridad.
* **Actualizar Todos:** Función secuencial inteligente que recorre todos tus modelos, los actualiza uno a uno y te ofrece un resumen detallado del resultado (actualizados, ya al día, fallidos).

![Apartado Modelos Instalados](./assets/instalados.png)

---

### 3. ⬇️ Instalar Modelos (4 Métodos Potentes)
* **Biblioteca Ollama:** Introduce el nombre (ej. `llama3.2:3b`) o añade varios nombres separados por comas para encolarlos secuencialmente.
* **🤗 HuggingFace:** Descarga repositorios y variantes GGUF directamente desde HuggingFace usando el ID o URL del repositorio.
* **📁 GGUF en Servidor (Local):** Genera un nuevo modelo apuntando a una ruta absoluta de archivo `.gguf` dentro del disco duro de tu servidor Ollama mediante un autocompletado inteligente de `Modelfile`.
* **📤 Subir GGUF desde PC:** Sube archivos GGUF de tu PC local calculando el SHA256 y enviándolos directamente a Ollama a través de la API oficial de blobs (ideal para modelos ligeros).

![Apartado Instalar Modelos](./assets/instalar.png)

---

### 4. 💬 Chat Interactivos con Streaming
* Chat con respuesta fluida caracter por caracter.
* Ajuste dinámico de parámetros de generación como la **Temperatura** mediante un deslizador.
* Integración fluida con **Roles del Sistema** (System Prompts).
* Botón de **⏹ Detener** generación en cualquier momento (utilizando *AbortController*).
* Estadísticas post-respuesta: Tiempo de respuesta exacto en segundos, número de tokens procesados y velocidad media.
* **Gestión del Chat:** Guardar chats en el historial del navegador, acceder a tu historial completo para cargarlos o eliminarlos, limpiar pantalla y exportar la conversación completa a un archivo formateado en `.md` (Markdown).

---

### 5. ⚡ Modelos Activos (`ollama ps`)
* Tabla dinámica que monitoriza los modelos residentes en memoria VRAM.
* Muestra el ID del modelo, tamaño total, volumen cargado en VRAM, número de parámetros y tiempo restante de expiración antes de auto-descargarse.
* Botón para **Forzar Apagado (⏹ Parar)** de cualquier modelo para liberar memoria gráfica de inmediato (compatible con `/api/stop` o el método alternativo de `keep_alive: 0`).

![Apartado Modelos Activos](./assets/activos.png)

---

### 6. 👤 Gestión de Roles (CRUD)
* Diseña y administra tus propios perfiles o asistentes personalizados (ej: *Programador Python, Traductor de Textos, Redactor SEO*).
* Define su nombre, una descripción corta y el **System Prompt** específico que guiará el comportamiento del modelo en el chat.

![Apartado Gestión de Roles](./assets/roles.png)

---

### 7. ⚖️ Comparador de Rendimiento
* Selecciona múltiples modelos de tu lista mediante casillas de verificación.
* Introduce un prompt único y ejecútalo simultáneamente en todos ellos (usando `/api/generate` sin streaming).
* Muestra los resultados lado a lado en un diseño multi-columna, facilitando la comparación de respuestas, tiempos de respuesta exactos y consumo de recursos.

![Apartado Comparar Modelos](./assets/comparar.png)

---

### 8. 🔧 Herramientas Adicionales
* **Info de Modelo:** Inspecciona la ficha técnica detallada del modelo (arquitectura de capas, número de parámetros, tokens de contexto máximo, etc.).
* **Copiar Modelo:** Duplica un modelo instalado bajo un nuevo nombre en segundos por referencia (sin duplicar espacio en disco).
* **Crear Modelo:** Diseña un modelo nuevo escribiendo directamente un archivo de configuración `Modelfile` (FROM, SYSTEM, PARAMETER, etc.).
* **Generación de Embeddings:** Inserta un texto y obtén su vector numérico correspondiente para tareas de desarrollo o búsqueda semántica.
* **Publicar Modelo:** Sube tus variantes de modelos personalizados directamente a tu perfil de ollama.com.
* **Completado de Texto:** Generación rápida de respuestas a prompts directos sin guardar historial de contexto.

![Apartado Herramientas](./assets/herramientas.png)

---

## 📱 Diseño Moderno y Responsive

La interfaz ha sido diseñada meticulosamente bajo los principios estéticos más premium:
* **Diseño Github-Like:** Colores curados, bordes elegantes y tipografías perfectamente legibles.
* **Tema Dinámico (🌓 Claro / Oscuro):** Alterna fácilmente entre modo de visualización claro y oscuro conservando la consistencia visual y los contrastes óptimos.
* **Responsive de Alto Nivel:** Gracias al uso de CSS Grid Flexible y Media Queries (`max-width: 768px`), la web se adapta automáticamente a smartphones, tablets, portátiles y pantallas ultrapanorámicas:
  * En dispositivos móviles, la barra lateral de chat se reposiciona de forma vertical.
  * La cabecera se reorganiza de manera elegante para no obstruir el espacio útil.
  * Los menús y tablas de modelos activos se vuelven desplazables horizontalmente para evitar desbordamientos.
  * Los modales se ajustan al 95% del ancho de la pantalla para garantizar una interacción táctil cómoda.

---

## 🚀 Cómo Usarlo

Al ser una aplicación basada en un único archivo estático, ponerla en marcha es extremadamente simple:

### Paso 1: Configurar Ollama (Permitir CORS)
Por seguridad de los navegadores, debes habilitar los permisos de origen cruzado (CORS) en tu instalación de Ollama para que la web local pueda conectarse a él.

* **En Windows:**
  1. Cierra Ollama por completo desde la barra de tareas.
  2. Abre la consola o PowerShell y ejecuta:
     ```powershell
     [Environment]::SetEnvironmentVariable("OLLAMA_ORIGINS", "*", "User")
     ```
  3. Vuelve a iniciar la aplicación de Ollama.

* **En macOS:**
  Abre tu Terminal y ejecuta:
  ```bash
  launchctl setenv OLLAMA_ORIGINS "*"
  ```
  Y reinicia la aplicación Ollama.

* **En Linux (systemd):**
  1. Ejecuta `sudo systemctl edit ollama.service`.
  2. En la sección `[Service]`, añade:
     ```ini
     Environment="OLLAMA_ORIGINS=*"
     ```
  3. Guarda y cierra el editor.
  4. Recarga y reinicia el servicio:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl restart ollama
     ```

### Paso 2: Ejecutar la Web
1. Descarga el archivo `ollama-dashboard.html` en tu ordenador.
2. Haz doble clic sobre él para abrirlo en tu navegador favorito (Chrome, Brave, Edge, Firefox, etc.).
3. ¡Listo! La web se conectará automáticamente a tu servidor local de Ollama en `http://127.0.0.1:11434`.

> [!TIP]
> Si tienes Ollama corriendo en otro equipo de tu red local (o en un servidor doméstico), haz clic en el botón ⚙️ **Servidor** de la parte superior derecha para añadirlo a tu lista de servidores y alternar entre ellos al instante.

---

## 📦 Gestión de Copias de Seguridad (Backup)
Si decides abrir este panel en otro navegador, tus chats guardados y roles personalizados no aparecerán automáticamente ya que residen en el *Local Storage* de tu navegador inicial.
* Haz clic en el botón **📤 Backup** en el header.
* Selecciona **Exportar JSON** para descargar un archivo con todos tus datos de configuración.
* En el nuevo navegador, usa la opción **Importar JSON** y selecciona dicho archivo para restaurar al instante todos tus servidores, roles e historial de chats.

---

## ⌨️ Atajos de Teclado Rápidos

Agiliza tu flujo de trabajo en la aplicación mediante los atajos de teclado globales integrados:

| Atajo | Acción |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Ir a pestaña **Dashboard** |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Ir a pestaña **Modelos Instalados** |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Ir a pestaña **Instalar Modelos** |
| <kbd>Ctrl</kbd> + <kbd>4</kbd> | Ir a pestaña **Chat** |
| <kbd>Ctrl</kbd> + <kbd>5</kbd> | Ir a pestaña **Modelos Activos** |
| <kbd>Ctrl</kbd> + <kbd>6</kbd> | Ir a pestaña **Roles** |
| <kbd>Ctrl</kbd> + <kbd>7</kbd> | Ir a pestaña **Comparar Modelos** |
| <kbd>Ctrl</kbd> + <kbd>8</kbd> | Ir a pestaña **Herramientas** |
| <kbd>Ctrl</kbd> + <kbd>9</kbd> | Ir a pestaña **Ayuda** |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Enviar mensaje en el **Chat** |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd> | Alternar **Tema Claro / Oscuro** |
| <kbd>Esc</kbd> | Cerrar cualquier ventana emergente (modal) activa |

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**. Puedes consultar el archivo [LICENSE](file:///C:/Users/jonat/Downloads/antigravity/LICENSE) para obtener más información.

Siéntete libre de descargar, modificar, adaptar y distribuir este proyecto como prefieras. ¡Las contribuciones son bienvenidas!
