# 📝 Feedback de la Práctica - [Silvia García Bouza](https://github.com/[SilviaGarciaBouza/T4_1](https://github.com/SilviaGarciaBouza/T4_1))


---

## 1. Repositorio y README
**Valoración:** ⭐⭐⭐⭐⭐

* **Comentario:** El repositorio cuenta con el archivo `README.md` en la raíz, lo cual es esencial para presentar el proyecto. La estructura de carpetas es limpia y sigue los estándares de Flutter.
* **Positivo:** Las imágenes con las distintas views resultan muy cómodas para la visualización del flujo de la aplicación.

## 2. Documentación del Código
**Valoración:** ⭐⭐⭐⭐⭐

* **Análisis:** Se observa que se ha ejecutado correctamente la herramienta `dart doc`, ya que la carpeta `/docs/api` está presente y llena de contenido generado (HTML, JSON, etc.). Esto demuestra que el código ha sido comentado y la documentación técnica está lista.
* **Comentarios:** La existencia de clases bien definidas como `BarModel.dart` y `CrearPedidoView.dart` facilita la comprensión de la arquitectura. Buen trabajo generando la API.

## 3. Experiencia de Usuario: Tooltips y Validaciones
**Valoración:** ⭐⭐⭐⭐⭐

* **Validaciones:** Según el manual y el código revisado, la aplicación valida correctamente que el número de mesa sea mayor a 0 y no esté duplicado, impidiendo errores de lógica en el negocio.
* **Feedback:** El sistema avisa al usuario mediante mensajes (Snackbars/Avisos) cuando ocurre un error, lo cual cumple perfectamente con el requisito de dar feedback visual sin bloquear la experiencia.

## 4. Manual de Usuario 
**Valoración:** ⭐⭐⭐⭐⭐

* **Estructura:** El manual es sobresaliente. Cumple estrictamente con la paginación solicitada (Portada, Índice con enlaces, Explicación, FAQ y Contacto en páginas separadas o secciones claras).
* **Contenido:** Las explicaciones son directas y fáciles de entender. Me ha gustado especialmente el detalle de incluir una tabla con imágenes/capturas en la sección de "Resumen del pedido", ya que facilita mucho el seguimiento de los pasos.
* **Accesibilidad:** El índice con hipervínculos funciona correctamente, lo que agiliza la navegación por la documentación.

## 5. Guía de Despliegue 
**Valoración:** ⭐⭐⭐⭐⭐

* **Detalle Técnico:** Esta es probablemente la parte más fuerte de la documentación. No se limita a pasos genéricos, sino que incluye los comandos exactos de consola (`flutter build...`, `keytool...`) para cada plataforma.
* **Plataformas:** Cubre todo el espectro solicitado: Móvil (Android/iOS), Web y Escritorio (Windows/Linux/macOS).
* **Claridad:** La distinción entre generar un APK (para pruebas locales) y un AAB (para Play Store) demuestra un buen entendimiento del proceso de publicación en Android.
