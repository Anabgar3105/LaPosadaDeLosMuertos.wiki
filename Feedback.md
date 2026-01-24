# 📝 Feedback de la Práctica - [Silvia García Bouza](https://github.com/[SilviaGarciaBouza/T4_1](https://github.com/SilviaGarciaBouza/T4_1))

## 1. Repositorio y README
**Valoración:** ⭐⭐⭐⭐⭐

* **Comentario:** El repositorio cuenta con el archivo `README.md` en la raíz, lo cual es esencial para presentar el proyecto. La estructura de carpetas es limpia y sigue los estándares de Flutter.
* **Positivo:** Las imágenes con las distintas views resultan muy cómodas para la visualización del flujo de la aplicación.

## 2. Documentación del Código
**Valoración:** ⭐⭐⭐⭐⭐

* **Comentarios:** Las clases como `BarModel.dart` y `CrearPedidoView.dart` están muy bien definidas. Las explicaciones, tanto de las clases como de sus método específicos son concisas y fáciles de entender. La documentación también facilita la comprensión de la arquitectura en su conjunto. Muy buen trabajo generando la API.

## 3. Experiencia de Usuario: Tooltips y Validaciones
**Valoración:** ⭐⭐⭐⭐⭐

* **Validaciones:** Según el manual y el código revisado, la aplicación valida correctamente que el número de mesa sea mayor a 0 y no esté duplicado, impidiendo errores de lógica en el negocio.
* **Comentario:** El sistema avisa al usuario mediante mensajes (Snackbars/Avisos) cuando ocurre un error, ofreciendo un feedback visual sin bloquear la experiencia.

## 4. Manual de Usuario 
**Valoración:** ⭐⭐⭐⭐⭐

* **Estructura:** El manual está muy bien elaborado. Cumple con la paginación solicitada (Portada, Índice con enlaces, Explicación, FAQ y Contacto en secciones claras).
* **Contenido:** Las explicaciones son directas y fáciles de entender. Me ha gustado especialmente el detalle de incluir una tabla con imágenes/capturas en la sección de "Resumen del pedido", ya que facilita mucho el seguimiento de los pasos y flujo de la aplicación.
* **Accesibilidad:** El índice con hipervínculos funciona correctamente, lo que agiliza la navegación por la documentación.
* **Feedback constructivo:** En algunos apartados se podrían añadir algunos elementos visuales para hacer la wiki más atractiva. En FAQ, por ejemplo, también se podría marcar más claramente la separación entre la pregunta y la respuesta.

## 5. Guía de Despliegue 
**Valoración:** ⭐⭐⭐⭐⭐

* **Detalle Técnico:** Esta es probablemente la parte más fuerte de la documentación. No se limita a pasos genéricos, sino que incluye los comandos exactos de consola (`flutter build...`, `keytool...`) para cada plataforma.
* **Plataformas:** Cubre todo el espectro solicitado: Móvil (Android/iOS), Web y Escritorio (Windows/Linux/macOS).
* **Claridad:** La distinción entre generar un APK (para pruebas locales) y un AAB (para Play Store) demuestra un buen entendimiento del proceso de publicación en Android.

--- 
# 📝 Feedback de la Práctica - [Javier González Prados](https://github.com/Javimix5/t4_1GestionBar)


---

## 1. Repositorio y README
**Valoración:** ⭐⭐⭐⭐⭐

* **Lo positivo:** El `README.md` es muy visual y estructurado. No se limita a lo básico; incluye "badges" de tecnologías, una captura de pantalla clara, una tabla de contenidos implícita y una sección de "Estructura del Proyecto" que ayuda mucho a entender cómo está organizado el código.
* **Detalles:** Se agradece la inclusión de los comandos de instalación y testing directamente en la portada del repositorio.

## 2. Documentación del Código
**Valoración:** ⭐⭐⭐⭐⭐

* **Comentarios:** Explica muy bien no solo qué hacen las clases, sino el propósito de los métodos específicos como `_decrementarProducto` o `_guardarPedido`.

## 3. Experiencia de Usuario: Tooltips y Validaciones
**Valoración:** ⭐⭐⭐⭐⭐

* **UX Avanzada:** Me ha gustado mucho cómo se han implementado los **Tooltips**. No solo están en los botones, sino también envolviendo el formulario de la mesa (`Tooltip(message: 'Identificador de la mesa...')`), lo cual es un gran detalle de accesibilidad.
* **Validaciones:** La lógica de validación es robusta. No se permite guardar unpedido si la lista de productos está vacía o si el nombre de la mesa es muy corto, y se avisa al usuario con un `SnackBar` claro ("Rellena la mesa y añade productos..."). El feedback visual es constante e informativo, sin llegar a ser pesado o abusivo.

## 4. Manual de Usuario
**Valoración:** ⭐⭐⭐⭐⭐

* **Contenido:** El archivo `manual-usuario.md` está muy completo. Cubre todos los flujos de la aplicación (crear, editar, borrar, cerrar mesa) con explicaciones paso a paso.
* **Estructura:** El índice con enlaces funciona perfectamente y la sección de "Preguntas Frecuentes (FAQ)" aporta valor real resolviendo dudas posibles como "¿Qué pasa si cierro la app sin guardar?".

## 5. Guía de Despliegue
**Valoración:** ⭐⭐⭐⭐⭐

* **Claridad:** La `guia_de_despliegue.md` está muy bien organizada por plataformas.
* **Detalle Técnico:** Se han incluido los comandos exactos de consola para cada sistema operativo (`flutter build windows`, `flutter build apk`, etc.) y también recordatorios importantes como la configuración del `keystore` para Android o el archivo `Info.plist` para iOS. Es una guía muy útil para cualquier desarrollador o equipo de sistemas que se vaya a encargar del despliegue de la aplicación.