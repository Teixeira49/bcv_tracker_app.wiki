# ⚙️ Configuración y Despliegue

Para poner en marcha el proyecto en tu entorno local, sigue esta guía detallada.

## 📋 Requisitos Previos
- **Flutter SDK:** >= 3.9.0
- **Dart SDK:** compatible con Flutter.
- **Backend Activo:** El proyecto requiere una instancia del [BCV Tracker Backend](https://github.com/Teixeira49/bcv_tracker_backend) en ejecución.

## 🚀 Pasos de Instalación

### 1. Clonar y Preparar
```bash
git clone https://github.com/Teixeira49/bcv_tracker_app.git
cd bcv_tracker_app
flutter pub get
```

### 2. Variables de Entorno
Crea un archivo `.env` en la raíz del proyecto. Este archivo es crucial para que la app sepa dónde encontrar los datos.
```env
API_URL=http://<YOUR_LOCAL_IP>:8000
```
> [!WARNING]
> Si usas un emulador de Android, usa `10.0.2.2` en lugar de `localhost`.

### 3. Ejecución
Para modo desarrollo:
```bash
flutter run
```

## 📱 Compilación para Producción

### Android
```bash
flutter build apk --release
```

### iOS
```bash
cd ios
pod install
cd ..
flutter build ios --release
```

## 🔗 Integración con el Backend
La aplicación consume diversos endpoints para obtener las tasas. Asegúrate de que el backend tenga los scrapers activos para que la información mostrada en la app sea la más reciente del Banco Central.

---
> [!NOTE]
> Si encuentras problemas de conexión, verifica que tu dispositivo móvil y el servidor backend estén en la misma red local.
