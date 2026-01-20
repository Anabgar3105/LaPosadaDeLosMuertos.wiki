# 🚀 Guía de Despliegue

Esta guía detalla los pasos técnicos necesarios para compilar, firmar y desplegar la aplicación **La Posada de los Muertos** en todas las plataformas soportadas.

## 📋 Índice

1. [Requisitos previos](#1-requisitos-previos)
2. [Android (APK / AAB) / Play Store](#2-android-apk--aab--play-store)
3. [iOS (App Store)](#3-ios-app-store)
4. [Web (Hosting Estático)](#4-web-hosting-estático)
5. [Windows / macOS / Linux (Desktop)](#5-windows--macos--linux-desktop)
6. [Consejos Finales](#6-consejos-finales)

---

## 1. Requisitos previos

Para generar los ejecutables, el entorno de desarrollo debe cumplir lo siguiente:

* **Flutter SDK:** Versión estable instalada (actualmente v3.9.2 o superior).
* **Estado del entorno:** Ejecutar `flutter doctor` y verificar que no hay errores pendientes.
* **Herramientas de Plataforma:**
    * **Android:** Android Studio instalado, Android SDK Command-line Tools y drivers ADB configurados.
    * **iOS:** Xcode instalado (solo macOS) y cuenta de Apple Developer (gratuita para pruebas, de pago para Store).
    * **Web:** Navegador Chrome/Edge/Safari para depuración.
    * **Desktop:**
        * *Windows:* Visual Studio 2022 con la carga de trabajo "Desarrollo de escritorio con C++".
        * *macOS:* Xcode.
        * *Linux:* Clang, CMake, GTK development headers, Ninja, pkg-config.
* **Cuentas de Distribución (Opcional):**
    * Cuenta de Google Play Console (para Play Store).
    * Cuenta de Apple Developer Program (para App Store).

---

## 2. Android (APK / AAB) / Play Store

### Preparación
1.  **Versionado:** Abre `pubspec.yaml` y actualiza la línea `version`.
    * Ejemplo: `version: 1.0.1+2` (Versión 1.0.1, Build número 2).
2.  **Iconos:** Asegúrate de que los iconos en `android/app/src/main/res/mipmap-*` son correctos (La Posada de los Muertos).
3.  **Firma (Keystore):**
    * Genera un archivo `.jks` si no tienes uno:
        ```bash
        keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
        ```
    * Crea el archivo `android/key.properties` (NO subir a GitHub) con:
        ```properties
        storePassword=<tu_password>
        keyPassword=<tu_password>
        keyAlias=upload
        storeFile=../upload-keystore.jks
        ```

### Generar APK (Instalación directa)
Para probar en dispositivos físicos sin pasar por la tienda:

```bash
# APK de debug (para emuladores/pruebas rápidas)
flutter build apk --debug

# APK de release (optimizado y firmada)
flutter build apk --release
```
El archivo estará en: `build/app/outputs/flutter-apk/app-release.apk`

### Generar AAB (Para Play Store)
Es el formato obligatorio para subir a Google Play:
```bash
flutter build appbundle --release
```
El archivo estará en: `build/app/outputs/bundle/release/app-release.aab`

### Subida a Play Console
 1. Accede a [Google Play Console](https://play.google.com/console).
 2. Selecciona la app "La Posada de los Muertos".
 3. Ve a Testing > Internal testing (para pruebas) o Production.
 4. Sube el archivo .aab generado.
 5. Completa la ficha de la tienda, clasificación de contenido y política de privacidad.

## 3. iOS (App Store)
> Nota: Requiere estrictamente un entorno macOS.

### Preparación

1. Asegúrate de que la versión en pubspec.yaml es correcta.
2. Abre el proyecto en Xcode:

```bash
open ios/Runner.xcworkspace
```
3. En Xcode, ve a la pestaña **Signing & Capabilities**.
4. Selecciona tu **Team** y asegura que el **Bundle Identifier** es único (ej: com.anabgar3105.laposadadelosmuertos).

### Compilación y Archive

1. Ejecuta el build de pre-compilación:
```bash
flutter build ios --release
```
2. En Xcode, selecciona el destino Any iOS Device (arm64).
3. En el menú superior: Product -> Archive. 

### Subida a App Store Connect

1. Una vez termine el proceso de _Archive_, se abrirá la ventana **Organizer**.
2. Selecciona el archivo reciente y pulsa **Distribute App**.
3. Elige App Store Connect -> Upload -> Next.
4. Xcode subirá la build automáticamente.
5. Configura los metadatos en [App Store Connect](https://appstoreconnect.apple.com/) y envía a revisión.

## 4. Web (Hosting Estático)

### Construir
Genera los archivos estáticos optimizados (HTML, CSS, JS):
```bash
flutter build web --release
```
Los archivos se generarán en la carpeta `build/web/`.

### Opciones de Despliegue

#### A. GitHub Pages (Recomendado)
Dado que el código ya está en GitHub:

1. Puedes usar una acción de GitHub o mover el contenido de build/web a una rama gh-pages.
2. O compilar indicando la base href:

```bash
flutter build web --base-href "/LaPosadaDeLosMuertos/" --release
```
3. Sube el contenido de `build/web` al repositorio.

#### B. Firebase Hosting
Si prefieres Firebase:
1. Instala las herramientas: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Inicializa: `firebase init hosting` (Selecciona `build/web` como directorio público y "Yes" a **Single Page App**).
4. Despliega:
```bash
firebase deploy --only hosting
```
## 5. Windows / macOS / Linux (Desktop)
### Habilitar soporte

Si es la primera vez que compilas para escritorio, asegúrate de tener activada la configuración:
```bash
flutter config --enable-windows-desktop
flutter config --enable-macos-desktop
flutter config --enable-linux-desktop
```
### Construir Ejecutables
#### Windows (.exe):
```bash
flutter build windows --release
```
Salida: `build/windows/runner/Release/`

#### macOS (.app):
```bash
flutter build macos --release
```
Salida: `build/macos/Build/Products/Release/`

#### Linux (Binario):
```bash
flutter build linux --release
```
Salida: `build/linux/x64/release/bundle/`

### Empaquetado y Distribución
* **Windows**: Se recomienda usar **Inno Setup** para crear un instalador `.exe` que incluya las DLLs necesarias, o comprimir la carpeta `Release` en un `.zip`.
* **macOS**: Para distribuir fuera de la App Store, la app debe ser notariada por Apple para evitar avisos de seguridad.
* **Linux**: Puedes distribuir el archivo comprimido `tar.gz` o crear paquetes `.deb` o `.snap` usando herramientas como `flutter_distributor`.

## 6. Consejos Finales
* **Integración Continua (CI/CD)**: Se recomienda configurar GitHub Actions en este repositorio para que, al hacer un `git push` a la rama `main`, se ejecuten los tests automáticamente y se genere la versión Web en **GitHub Pages**.
* **Seguridad**: Nunca subas claves privadas (como `upload-keystore.jks` o `key.properties`) al repositorio público. Añádelos al `.gitignore`.
* **Documentación**: Si cambia el proceso de build o se añaden "flavors" (versiones de desarrollo/producción), actualiza este documento.

