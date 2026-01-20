# Guía de Despliegue 🚀

A continuación se detallan los pasos para compilar y desplegar la aplicación en diferentes entornos.

## Prerrequisitos
* Tener instalado **Flutter SDK** (versión 3.9.2 o superior).
* Tener instalado **Git**.

## 1. Despliegue en Android (APK)

Para generar el archivo instalable para dispositivos Android:

1.  Abre la terminal en la raíz del proyecto.
2.  Ejecuta el comando:
    ```bash
    flutter build apk --release
    ```
3.  El archivo generado estará en:
    `build/app/outputs/flutter-apk/app-release.apk`
4.  Copia este archivo a tu dispositivo Android e instálalo.

## 2. Despliegue en Web

Para generar la versión web de la aplicación:

1.  Ejecuta el comando:
    ```bash
    flutter build web
    ```
2.  Los archivos generados estarán en la carpeta:
    `build/web/`
3.  Sube el contenido de esa carpeta a cualquier servidor web (GitHub Pages, Firebase Hosting, Vercel, etc.).

## 3. Despliegue en iOS (Requiere MacOS)

1.  Abre el proyecto `ios/Runner.xcworkspace` en Xcode.
2.  Configura el certificado de firma en la pestaña "Signing & Capabilities".
3.  Ejecuta el comando en la terminal:
    ```bash
    flutter build ios
    ```
4.  Desde Xcode, selecciona **Product > Archive** para subirlo a la App Store o TestFlight.