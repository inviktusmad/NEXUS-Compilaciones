# NEXUS para macOS

Chat local en español para Mac con Apple Silicon y macOS 26 o posterior.

[**Ver instaladores y actualizaciones**](https://github.com/inviktusmad/NEXUS-Compilaciones/releases)

## Instalar

1. Abre la publicación que te interese y descarga el archivo **.dmg**.
2. Cierra NEXUS si estaba abierto. Arrastra la aplicación a **Aplicaciones**.
3. Expulsa la imagen de disco y abre NEXUS desde Aplicaciones.

La serie Genesis se distribuye con firma local de desarrollo, sin Developer ID ni notarización de Apple. macOS puede impedir la apertura de la descarga.

## Empezar

Abre el selector de modelos para usar el modelo de Apple si está disponible o añadir un archivo GGUF compatible con llama.cpp. Los modelos y sus complementos se obtienen por separado. Puedes consultar el catálogo de Hugging Face desde el selector y abrir los archivos en el navegador.

- Comprueba en las gráficas cuánto ocupa cada GGUF en disco y qué memoria necesita en ejecución.
- Adjunta fotos o documentos con **+**. Para analizar imágenes con un GGUF necesitas un modelo con visión y su proyector compatible.
- Consulta el límite de contexto bajo el mensaje y los tokens por segundo junto a la respuesta.

El chat se procesa en el Mac. El historial local incluye el texto de los documentos y copias reducidas de las fotos. El chat temporal descarta sus mensajes al salir. Solo las consultas al catálogo y al canal de actualizaciones necesitan conexión.

## Actualizar

A partir de la versión 0.1.2, usa **NEXUS → Buscar actualizaciones…**. Puedes activar la comprobación automática en Ajustes. Se pide confirmación antes de instalar. NEXUS verifica la firma Ed25519 del paquete de actualización y de sus notas.

Este repositorio es el canal público de distribución. Los archivos **.zip**, **.txt** y **.sig** de NEXUS están destinados al actualizador. Los archivos de código que GitHub genera automáticamente contienen la documentación del repositorio. El código de la aplicación permanece privado.

NEXUS incluye [llama.cpp](https://github.com/ggml-org/llama.cpp), con su licencia MIT dentro de la aplicación.
