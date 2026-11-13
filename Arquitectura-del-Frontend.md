# Arquitectura del Frontend — LoopTok

## 1. Stack tecnológico

El frontend de LoopTok utiliza las siguientes tecnologías:

- **React:** biblioteca para construir interfaces mediante componentes reutilizables.
- **TypeScript:** lenguaje basado en JavaScript que incorpora tipado estático.
- **Vite:** herramienta para el desarrollo y la compilación del frontend.
- **React Router:** biblioteca para gestionar la navegación entre páginas sin recargar completamente la aplicación.
- **CSS Modules:** mecanismo para definir estilos encapsulados por componente, evitando conflictos entre nombres de clases.

La aplicación utiliza **Client-Side Rendering (CSR)**, por lo que React se ejecuta en el navegador del usuario. Vite permite generar los archivos estáticos de producción (HTML, CSS y JavaScript), que pueden distribuirse mediante una CDN.

## 2. Arquitectura: Feature-Based

Se utiliza una arquitectura basada en funcionalidades (*Feature-Based Architecture*).

En lugar de organizar todos los componentes, hooks y servicios en carpetas globales, agrupamos el código según la funcionalidad del sistema a la que pertenece.

Una **feature** representa una capacidad del sistema con una responsabilidad definida. No necesariamente corresponde a una pantalla.

### Estructura de carpetas

```text
frontend/
├── public/
│
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   ├── router.tsx
│   │   └── providers.tsx
│   │
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── styles/
│   │   ├── global.css
│   │   └── variables.css
│   │
│   ├── features/
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   │   ├── styles/
│   │   │   │   │   ├── LoginForm.module.css
│   │   │   │   │   └── RegisterForm.module.css
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   └── RegisterForm.tsx
│   │   │   ├── hooks/
│   │   │   ├── api/
│   │   │   └── types.ts
│   │   │
│   │   ├── feed/
│   │   │   ├── components/
│   │   │   │   ├── styles/
│   │   │   │   │   ├── VideoPlayer.module.css
│   │   │   │   │   └── LikeButton.module.css
│   │   │   │   ├── VideoPlayer.tsx
│   │   │   │   └── LikeButton.tsx
│   │   │   ├── hooks/
│   │   │   ├── api/
│   │   │   └── types.ts
│   │   │
│   │   ├── profile/
│   │   │   ├── components/
│   │   │   │   └── styles/
│   │   │   └── api/
│   │   │
│   │   └── analytics/
│   │       ├── hooks/
│   │       └── services/
│   │
│   ├── components/
│   │   ├── styles/
│   │   │   └── BottomNavbar.module.css
│   │   └── BottomNavbar.tsx
│   │
│   ├── hooks/
│   ├── lib/
│   ├── types/
│   └── main.tsx
│
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## 3. Responsabilidad de cada carpeta

### `public/`

Contiene archivos estáticos que se sirven directamente, sin ser procesados por el sistema de módulos de Vite.

Ejemplos:
- Favicon.
- Archivos que necesitan conservar una URL pública fija.
- Recursos que no necesitan importarse desde TypeScript.

### `src/app/`

Contiene la configuración general de la aplicación.

- `App.tsx`: componente raíz de la aplicación.
- `router.tsx`: definición de las rutas y sus componentes asociados.
- `providers.tsx`: configuración de proveedores globales, cuando sean necesarios.

### `src/assets/`

Contiene recursos estáticos importados por los componentes y procesados por Vite.

Ejemplos:
- Logos.
- Imágenes.
- Íconos SVG.
- Fuentes locales.

**Diferencia entre `assets/` y `public/`:**

- `assets/`: recursos importados desde el código, que Vite puede procesar e incluir en el build.
- `public/`: recursos que se copian directamente al build, conservando sus nombres y rutas relativas.

Los videos de los usuarios no se almacenarán en estas carpetas. Se obtendrán desde el almacenamiento de videos del sistema mediante sus URLs.

### `src/styles/`

Contiene los estilos globales de la aplicación.

- `global.css`: estilos generales, reset CSS, tipografía y configuración del documento.
- `variables.css`: variables CSS compartidas, como colores, tamaños y espaciados.

Los estilos globales se importan una sola vez desde `main.tsx`.

Ejemplo:

```tsx
import "./styles/global.css";
```

### `src/features/`

Contiene las funcionalidades principales de LoopTok.

Cada feature agrupa los componentes, hooks, servicios, estilos y tipos relacionados con su responsabilidad.

| Feature | Responsabilidad |
|---|---|
| `auth/` | Inicio de sesión, registro y cierre de sesión |
| `feed/` | Visualización, reproducción, scroll e interacciones con videos |
| `profile/` | Visualización de la información del perfil |
| `analytics/` | Recopilación de métricas y eventos de uso |

Una feature puede contener:

- `components/`: componentes visuales específicos de esa funcionalidad.
- `components/styles/`: archivos CSS Modules correspondientes a los componentes.
- `hooks/`: lógica reutilizable basada en hooks de React.
- `api/`: funciones que realizan peticiones HTTP al backend.
- `services/`: lógica y operaciones propias de la funcionalidad que no dependen necesariamente de React.
- `types.ts`: tipos e interfaces TypeScript específicos de la funcionalidad.

No es obligatorio que todas las features tengan todas estas carpetas. Se crean según las necesidades reales.

### `src/components/`

Contiene componentes reutilizables en diferentes funcionalidades.

Ejemplos:
- Botones genéricos.
- Modales.
- Barras de navegación compartidas.
- Indicadores de carga.

Los componentes específicos de una funcionalidad deben permanecer dentro de su feature.

La subcarpeta `components/styles/` almacena los CSS Modules de los componentes compartidos.

### `src/hooks/`

Contiene hooks personalizados que se utilizan en varias funcionalidades.

Los hooks específicos de una feature deben permanecer dentro de `features/<nombre>/hooks/`.

### `src/lib/`

Contiene utilidades e infraestructura compartida.

Ejemplos:
- Cliente HTTP.
- Configuración de variables de entorno.
- Funciones auxiliares reutilizables.

### `src/types/`

Contiene tipos e interfaces TypeScript compartidos entre varias funcionalidades.

Los tipos específicos de una feature deben definirse dentro de esa feature.

### `src/main.tsx`

Es el punto de entrada de React. Inicializa la aplicación y monta el componente raíz en el DOM.

## 4. Organización de estilos

Se utilizarán **CSS Modules** para los estilos específicos de los componentes y CSS convencional para los estilos globales.

### Estilos globales

Se ubican en `src/styles/`.

Ejemplo de `variables.css`:

```css
:root {
  --color-background: #0b0b0b;
  --color-text: #ffffff;
  --color-primary: #ff3158;
  --navbar-height: 60px;
}
```

### Estilos de componentes

Cada carpeta `components/` tendrá una subcarpeta `styles/` para organizar los CSS Modules de sus componentes.

Ejemplo:

```text
components/
├── styles/
│   └── LikeButton.module.css
└── LikeButton.tsx
```

En `LikeButton.tsx`, los estilos se importan mediante una ruta relativa:

```tsx
import styles from "./styles/LikeButton.module.css";

function LikeButton() {
  return (
    <button className={styles.button}>
      ❤️
    </button>
  );
}
```

Y en `LikeButton.module.css`:

```css
.button {
  background: transparent;
  border: none;
  cursor: pointer;
}

.button:hover {
  opacity: 0.8;
}
```

Vite procesa los CSS Modules y genera nombres de clases únicos, evitando conflictos entre componentes que utilizan nombres como `.button` o `.container`.

### Regla para ubicar estilos

- **Estilos globales:** `src/styles/`.
- **Estilos de una feature:** `features/<nombre>/components/styles/`.
- **Estilos de componentes compartidos:** `src/components/styles/`.
- **Recursos visuales (imágenes, íconos y fuentes):** `src/assets/`.

## 5. Regla para identificar y ubicar funcionalidades

Para identificar una feature, debemos preguntarnos:

1. **¿Qué funcionalidad ofrece al usuario o al sistema?**
2. **¿Tiene una responsabilidad propia y lógica relacionada con ella?**
3. **¿Sus componentes y operaciones pertenecen a un mismo propósito?**

Una feature no equivale necesariamente a una pantalla o una acción individual.

Por ejemplo, `auth` incluye login, registro y logout porque todas estas operaciones pertenecen a la responsabilidad de autenticación.

### Regla para ubicar código

> **¿A qué funcionalidad pertenece esta lógica?**

- Si pertenece exclusivamente a una funcionalidad, debe ubicarse dentro de su feature.
- Si se reutiliza entre varias funcionalidades y es independiente de ellas, puede ubicarse en una carpeta compartida.
- Si corresponde a configuración global, debe ubicarse en `app/` o `lib/`, según su responsabilidad.

**Ejemplo:** `VideoPlayer` pertenece a `feed/`, porque su responsabilidad es reproducir videos. Sin embargo, la lógica para registrar el tiempo de visualización pertenece a `analytics/`, aunque se utilice desde `VideoPlayer`.

### Cuándo dividir una feature

Una feature puede contener varias operaciones relacionadas sin que esto implique una sobrecarga.

Por ejemplo, `auth` puede incluir login y registro.

Solo se considera dividirla internamente cuando su tamaño o complejidad dificulte el mantenimiento.

**Principio:** evitar tanto la concentración de responsabilidades no relacionadas como la fragmentación excesiva en carpetas y abstracciones innecesarias.

## 6. Principios de organización

- Organizar el código según las responsabilidades de las funcionalidades.
- Mantener la lógica específica dentro de su feature.
- Extraer código compartido cuando exista una necesidad real de reutilización.
- Separar la presentación de la comunicación con el backend.
- Mantener los estilos de los componentes dentro de su correspondiente carpeta `styles/`.
- Utilizar CSS Modules para evitar conflictos entre estilos locales.
- Evitar que los componentes visuales contengan directamente lógica de infraestructura.
- Mantener una estructura sencilla que pueda evolucionar conforme crezca el proyecto.

La estructura propuesta es una convención del equipo, no una restricción impuesta por React.