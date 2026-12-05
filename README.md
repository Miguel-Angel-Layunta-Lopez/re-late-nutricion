# Re-Late · Nutrición Saludable

Aplicación web progresiva (PWA) de nutrición y seguimiento para pacientes en **rehabilitación cardíaca**.
Funciona **sin conexión**, guarda todos los datos **en el propio dispositivo** y no envía nada a ningún servidor.

- **Autor:** Miguel Ángel Layunta López
- **Versión:** PWA 2.1
- **Estado:** prototipo **pendiente de validación clínica**. No es un producto sanitario.
- **Ecosistema:** TRAZA//CO2 · Re-Late

> ⚠️ **Aviso:** aplicación de carácter educativo e informativo. No sustituye las prescripciones del médico especialista, endocrinólogo o nutricionista. Los valores nutricionales son orientativos y deben contrastarse con tablas oficiales (BEDCA, USDA) para uso clínico estricto.

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `index.html` | Aplicación completa (HTML + CSS + JS en un único archivo) |
| `manifest.json` | Manifiesto de la PWA (nombre, iconos, colores, modo standalone) |
| `sw.js` | Service Worker: precachea el shell y permite el uso sin conexión |
| `icon-180.png` | Icono Apple Touch (180×180) |
| `pwa-192.png` | Icono estándar 192×192 |
| `pwa-512.png` | Icono estándar 512×512 |
| `pwa-maskable-512.png` | Icono maskable 512×512 (recorte seguro en launchers) |
| `README.md` | Este documento |

---

## Funcionalidades

### 🥗 Alimentos
Buscador y filtro por categorías con más de 70 alimentos. Cada alimento muestra su **semáforo nutricional** (recomendado / moderado / ocasional) y las kcal por 100 g (o por 100 ml en bebidas).

### 🍽️ Comidas
Registro del día por comidas (desayuno, comida, cena, tentempiés). Combina alimentos de la base de datos, **platos preparados** y recetas del recetario. Resumen nutricional, barra de progreso frente al **objetivo energético diario** configurable y guardado automático en el dispositivo.

### 📖 Recetas
Recetario cardiosaludable mediterráneo con ingredientes, elaboración e índice nutricional por ración, agrupado en desayunos, comidas, cenas y aperitivos. Incluye además recursos externos verificados (Fundación Española del Corazón, Mayo Clinic, Nutrition.gov, Fundación Dieta Mediterránea…).

### ⭐ Apps destacadas del ecosistema Re-Late
Al inicio de la pestaña de recetas, una tarjeta prioritaria enlaza con las tres aplicaciones complementarias del ecosistema (ver sección siguiente).

### ❤️ Seguimiento
Registro local de constantes (tensión arterial, pulso, peso) con clasificación automática y gráficas de evolución, pensado para compartir el resumen con el equipo sanitario.

### 🌙 Experiencia de uso
Modo claro/oscuro, diseño accesible (ARIA, foco visible, `prefers-reduced-motion`), indicador de conexión y funcionamiento completo sin cobertura.

---

## El ecosistema Re-Late

| App | Para qué sirve | Enlace |
|---|---|---|
| 🧠 **Mi bienestar emocional** | Diario de ánimo, ansiedad y sueño, botón SOS, plan de seguridad y ayuda verificada (024 / 112) | [re-late-salud-mental](https://miguel-angel-layunta-lopez.github.io/re-late-salud-mental/) |
| 🏃 **Ejercicio** | Marcha de 6 minutos, fuerza y equilibrio, frecuencia cardíaca y control de tensión, glucemia y colesterol | [re-late-ejercicio](https://miguel-angel-layunta-lopez.github.io/re-late-ejercicio) |
| 🛒 **Aprende a comprar sano** | Escaneo de códigos y etiquetas, diagnóstico de la cesta según perfil (cardiopatía, diabetes, celiaquía) e informe PDF | [re-late-compra](https://miguel-angel-layunta-lopez.github.io/re-late-compra/) |

Todas las apps del ecosistema comparten filosofía: **datos solo en el dispositivo, sin cuentas, sin servidores y sin publicidad**.

---

## Instalación

- **Android / Chrome:** menú ⋮ → «Instalar aplicación», o el botón **⬇️ Instalar** de la cabecera.
- **iPhone / Safari:** botón Compartir → «Añadir a pantalla de inicio».
- **Escritorio:** icono de instalación en la barra de direcciones de Chrome/Edge.

---

## Privacidad y RGPD

- Todos los registros (comidas, constantes, objetivo energético) se guardan exclusivamente en `localStorage` del dispositivo.
- No hay analítica, cookies de terceros ni envío de datos a servidores.
- Los enlaces externos del recetario y de las apps destacadas se abren en el navegador del usuario y requieren conexión; la app no transmite ningún dato personal al abrirlos.
- Avisar al paciente: borrar los datos del navegador o cambiar de dispositivo elimina sus registros.

---

## Despliegue y actualizaciones

La app se sirve como archivo estático (GitHub Pages, por ejemplo). Tras cualquier cambio en `index.html`:

1. Subir el número de versión en `sw.js`:
   ```js
   const CACHE = 'relate-nutricion-v3'; // aumentar en cada publicación
   ```
2. Actualizar la versión visible en el pie de `index.html` (p. ej. `Versión PWA 2.1`).
3. Publicar. Los dispositivos con la PWA instalada recibirán la nueva caché en la siguiente apertura (el Service Worker viejo se elimina automáticamente).

---

## Licencia y contacto

© 2026 Miguel Ángel Layunta López · Ecosistema TRAZA//CO2.
Proyecto educativo-sanitario de código abierto; se permite el uso citando la autoría.