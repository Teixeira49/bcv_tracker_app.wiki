# 🏗 Arquitectura de Software

El proyecto **BCV Tracker App** sigue los principios de **Clean Architecture** y **Modularidad por Características (Feature-driven mapping)**. Esto garantiza que el código sea testeable, mantenible y escalable.

## 📁 Estructura de Directorios

La carpeta `lib/` está organizada de la siguiente manera:

### 1. `core/`
Contiene la lógica base que es independiente de las características específicas.
- Utilidades globales.
- Manejo de errores y excepciones.
- Temas y estilos base.

### 2. `shared/`
Componentes, modelos y fuentes de datos que son compartidos entre múltiples funcionalidades.
- **Data Sources:** Implementaciones de red (API) y bases de datos locales.
- **Widgets:** Botones, inputs y componentes visuales reutilizables.

### 3. `features/`
Cada subcarpeta representa una funcionalidad lógica de la app (ej. `home`, `converter`, `dashboard`). Cada feature se divide internamente en:
- **Domain:** Entidades y casos de uso (Lógica de negocio pura).
- **Data:** Repositorios y fuentes de datos específicas.
- **Presentation:** Widgets de la UI y controladores (manejo de estado).

### 4. `navigation/`
Gestión centralizada de rutas y navegación de la aplicación.

## 🔄 Flujo de Datos
1. El **User** interactúa con la capa de **Presentation**.
2. El **Controller** ejecuta un **UseCase** de la capa **Domain**.
3. El **UseCase** solicita datos a un **Repository**.
4. El **Repository** decide si obtener los datos de la **API (Remote)** o de la **Cache (Local)** a través de la capa de **Data**.

---
> [!IMPORTANT]
> Al agregar una nueva funcionalidad, asegúrate de mantener la separación de capas para no contaminar la lógica de negocio con detalles de la UI.
