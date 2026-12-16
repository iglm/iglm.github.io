**Idioma / Language:** **Español** · [English](README.en.md)

> **Página puente:** el sitio oficial de Lucas Mateo Tabares Franco es https://lucasmateo.cloud — este GitHub Pages enlaza hacia allá y no compite con él. / **Bridge page:** the official site is https://lucasmateo.cloud.

<p align="center"><img src="assets/readme-hero.svg" alt="IGLM — Lucas Mateo Tabares Franco" width="100%"></p>

<p align="center">[![Sitio](https://img.shields.io/badge/sitio-iglm.github.io-16a34a?style=flat-square)](https://iglm.github.io) [![Libros](https://img.shields.io/badge/115%20libros-DOI%20verificado-0f3d24?style=flat-square)](https://github.com/iglm/lucas-mateo-books-catalog) [![Last commit](https://img.shields.io/github/last-commit/iglm/iglm.github.io?style=flat-square&color=f59e0b)](https://github.com/iglm/iglm.github.io/commits) [![Author](https://img.shields.io/badge/author-Lucas%20Mateo%20Tabares%20Franco-7c4a12?style=flat-square)](https://lucasmateo.cloud)</p>

## Arquitectura en una mirada

```mermaid
flowchart LR
  A["🌱 Campo y extensión"] --> B["📱 Apps agrícolas"]
  A --> C["📚 Libros con DOI"]
  B --> D["🌐 iglm.github.io"]
  C --> D
  D --> E["☕ Caficultores y técnicos"]
```

# 🌱 IGLM — Software y Asesoría Agrícola

Sitio web profesional de **Lucas Mateo Tabares Franco** — Ingeniero Agrónomo (Universidad de Caldas) y extensionista de la Federación Nacional de Cafeteros en Sevilla, Valle del Cauca, Colombia.

Aquí viven las páginas públicas de sus proyectos: las apps de gestión agrícola, el proyecto Finca Cafetera y las páginas legales (privacidad y términos) que usan las aplicaciones.

🌐 **Sitio**: https://iglm.github.io

## 📱 Apps

| App | Descripción | Tecnología |
|---|---|---|
| ☕ **Finca Cafetera** | El libro digital de la finca cafetera: lotes, labores, recolección, beneficio, ventas e inventario, con costo por arroba y punto de equilibrio | TanStack Start + React + TS |
| 🌿 **Monitoreo Broca y Roya** | Evaluación árbol por árbol de broca y roya en café | React + TS + Capacitor |
| 📋 **Programador de Labores** | Planificación agrícola multi-cultivo | React + TS + Capacitor |
| 🛒 **CompraCafé** | Gestión de compras de café con margen P&L | Android nativo (Jetpack Compose) |

## 📚 Libros

- 🧪 **Ácidos húmicos en Colombia** — libro técnico sobre producción de humatos desde leonardita con KOH y su uso en café, aguacate y plátano/banano, con evidencia verificada y fichas de campo.
- 🍌 **El cultivo del plátano** — libro técnico del cultivo con alcance mundial para el lector colombiano, con énfasis en la asociación plátano–café.

## 👤 Autor

**Lucas Mateo Tabares Franco** — Ing. Agrónomo & Desarrollador

## 🔗 Enlaces

- 🌐 Sitio web: https://iglm.github.io
- 🐙 GitHub: https://github.com/iglm
- 📧 Contacto: mateotabares7@gmail.com

---

> Hecho en Colombia 🇨🇴
> Powered by [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) Jekyll Theme

## 🌐 Sitio principal

La presencia editorial principal de **Lucas Mateo Tabares Franco**
vive en https://lucasmateo.cloud (catálogo completo de libros con
lectura gratuita y DOI de Zenodo). Este sitio de GitHub Pages se
conserva como página de proyectos y páginas legales de las apps.

## 🗂️ Estructura

Sitio Jekyll (tema Chirpy): `_posts/` artículos, `_tabs/` páginas,
`_data/` datos del sitio, `assets/` recursos y carpetas por proyecto
(`finca-cafetera/`, entre otras).

## Estado y mantenimiento (2026-12-10)

- Sitio principal editorial: https://lucasmateo.cloud. Este GitHub Pages conserva proyectos, apps y páginas legales enlazadas desde tiendas.
- No borrar rutas de privacidad/términos mientras una app las referencie; verificar enlaces tras cada cambio.
- Autor siempre completo: **Lucas Mateo Tabares Franco**.


## 🔀 Flujos de trabajo

Estos tres diagramas explican cómo se produce y se mantiene este sitio: qué
piezas lo componen, cómo llega un visitante desde una app o un libro hasta la
página correcta y cómo se verifica cada cambio antes de publicarlo. El sitio
principal editorial vive en [lucasmateo.cloud](https://lucasmateo.cloud);
este GitHub Pages conserva proyectos, apps y páginas legales.

### 1. Arquitectura

El contenido nace en este repositorio (Jekyll con tema Chirpy), se construye
en GitHub Actions y se sirve en [iglm.github.io](https://iglm.github.io),
enlazado con las apps, el catálogo de libros y el sitio principal.

```mermaid
flowchart TD
  Repo["📦 Repositorio iglm.github.io<br/>Jekyll · tema Chirpy"]
  Contenido["✍️ Contenido<br/>_posts · _tabs · _data · assets"]
  Apps["📱 Páginas de apps<br/>Finca Cafetera y demás"]
  Legal["⚖️ Páginas legales<br/>privacidad y términos"]
  Actions["🤖 GitHub Actions<br/>pages-deploy"]
  Sitio["🌐 iglm.github.io<br/>sitio publicado"]
  Principal["🏠 lucasmateo.cloud<br/>sitio editorial principal"]
  Repo --> Contenido
  Repo --> Apps
  Repo --> Legal
  Contenido --> Actions
  Apps --> Actions
  Legal --> Actions
  Actions --> Sitio
  Sitio <--> Principal
```

### 2. Flujo de trabajo y uso

El visitante (cliente de una app, lector o técnico) llega desde una tienda,
un libro o un buscador; el sitio actúa como hub que lo enruta a la herramienta
o página que necesita, y cada visita deja una señal útil: qué se consultó y
qué enlace debe seguir vivo.

```mermaid
flowchart LR
  A["1️⃣ Visitante<br/>caficultor, lector o cliente"] --> B["2️⃣ Hub del sitio<br/>iglm.github.io"]
  B --> C["3️⃣ Herramientas y páginas<br/>apps · libros · legales"]
  C --> D["4️⃣ Uso real<br/>descarga, lectura o consulta"]
  D --> E{"¿Enlace o ruta<br/>rota?"}
  E -->|"Sí"| F["🚧 Corrección en el repo<br/>sin borrar rutas legales"]
  F --> B
  E -->|"No"| G["5️⃣ Reporte de estado<br/>enlaces verificados"]
```

### 3. Verificación y calidad

Antes de publicar, un verificador distinto de quien escribió el cambio
relee el resultado, comprueba enlaces y rutas legales, y deja evidencia con
hash del commit; la CI de despliegue es la compuerta mecánica final.

```mermaid
flowchart TD
  Cambio["✍️ Cambio en el repo<br/>contenido o estructura"] --> Hash["🔐 Commit con hash<br/>evidencia del cambio"]
  Hash --> Verif["🧑‍⚖️ Verificador distinto<br/>relee y prueba enlaces"]
  Verif --> Ok{"¿Enlaces y rutas<br/>legales en verde?"}
  Ok -->|"No"| Corr["↩️ Corrección concreta<br/>antes de publicar"]
  Corr --> Cambio
  Ok -->|"Sí"| CI["🤖 CI pages-deploy<br/>construcción Jekyll"]
  CI --> Pub["✅ Publicado en<br/>iglm.github.io"]
```

## Licencias

El tema Chirpy es MIT de Cotes Chung (ver `LICENSE`). El contenido propio de Lucas Mateo Tabares Franco no se licencia por esa vía salvo indicación expresa en cada página.

<!-- donaciones-lucas-mateo -->
## Apoya este proyecto

Este proyecto es gratuito y de código abierto bajo su licencia, y seguirá siéndolo. Si te resulta útil y quieres apoyar el trabajo de Lucas Mateo Tabares Franco, puedes hacer una donación voluntaria. Donar no es requisito para usarlo, no compra funciones ni soporte, y no cambia la licencia.

- **Binance Pay ID (UID de Binance):** `73300140`

<details>
<summary>Donación con criptomonedas</summary>

- **USDT (red BEP20 / BNB Smart Chain):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (red Bitcoin):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (red Tron / TRC20; depósito mínimo >0,99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

Usa únicamente la red indicada para cada activo; enviar por otra red puede causar la pérdida de los fondos.
</details>
