<a href="https://jmorenoyepes-ai.github.io/">
  <img src="./assets/banner.svg" width="100%" alt="Juan Alejandro Moreno — Desarrollador de Software, enfoque Backend" />
</a>

<p align="center">
  <img src="https://img.shields.io/badge/Tecnólogo-SENA-2ee67f?style=flat-square&labelColor=0c1812" alt="Tecnólogo SENA" />
  <img src="https://img.shields.io/badge/Enfoque-Backend-2ee67f?style=flat-square&labelColor=0c1812" alt="Enfoque Backend" />
  <img src="https://img.shields.io/badge/Mentalidad-Disciplina_•_Constancia_•_Aprender-2ee67f?style=flat-square&labelColor=0c1812" alt="Mentalidad" />
</p>
<p align="center">
  <a href="https://jmorenoyepes-ai.github.io/"><img src="https://img.shields.io/badge/Portafolio-Visitar-2ee67f?style=flat-square&labelColor=0c1812&logo=githubpages&logoColor=white" alt="Portafolio" /></a>
  <a href="mailto:jmorenoyepes@gmail.com"><img src="https://img.shields.io/badge/Email-Contacto-2ee67f?style=flat-square&labelColor=0c1812&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://jmorenoyepes-ai.github.io/jugar/"><img src="https://img.shields.io/badge/Modo_carrera-Jugar-f5b942?style=flat-square&labelColor=0c1812&logo=retroarch&logoColor=white" alt="Jugar el modo carrera" /></a>
  <!-- Cuando tengas LinkedIn, descomenta esta línea:
  <a href="https://linkedin.com/in/TU-PERFIL"><img src="https://img.shields.io/badge/LinkedIn-Conectar-2ee67f?style=flat-square&labelColor=0c1812&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  -->
</p>

---

## ✦ Sobre mí

Soy **Juan Alejandro Moreno Yepes (Alejo)**, de Sabanalarga, Antioquia, y vine a Medellín a ser desarrollador de software.
Me formé como **Tecnólogo en Análisis y Desarrollo de Software en el SENA** y hoy hago mis prácticas en **Tecnoparque SENA · Nodo Medellín**, desarrollando software para proyectos reales.

Lo que más disfruto es el **backend**: modelar datos, diseñar **APIs REST** y lograr que la lógica funcione bien detrás de cámaras.
Antes del código empecé con el hardware, armando, reparando y formateando computadores en la media técnica.

Soy de pocas palabras, pero me tomo en serio cada tarea que asumo.

## 🛠️ Stack

### Backend y bases de datos
<img src="https://skillicons.dev/icons?i=py,django,nodejs,express,mysql,sqlite,mongodb&theme=dark" height="44" alt="Python, Django, Node.js, Express, MySQL, SQLite, MongoDB" />

**Backend:** `Python` · `Django` · `Django REST Framework` · `Node.js` · `Express` · `Swagger / OpenAPI`<br />
**Datos:** `SQL` · `MySQL` · `SQLite` · `MongoDB` · `Mongoose`

### Frontend y móvil
<img src="https://skillicons.dev/icons?i=html,css,js,react,nextjs,bootstrap,tailwind,flutter,dart&theme=dark" height="44" alt="HTML, CSS, JavaScript, React, Next.js, Bootstrap, Tailwind, Flutter, Dart" />

`HTML` · `CSS` · `JavaScript` · `React` · `Next.js` · `Bootstrap` · `EJS` · `Flutter` · `Dart`

### Herramientas
<img src="https://skillicons.dev/icons?i=git,github,docker,postman,figma,vscode&theme=dark" height="44" alt="Git, GitHub, Docker, Postman, Figma, VS Code" />

`Git` · `GitHub` · `Docker` · `Postman` · `Figma` · `DBeaver` · `MySQL Workbench` · `phpMyAdmin`

### Fundamentos
`Análisis de requisitos (IEEE 830)` · `UML` · `Modelado de datos` · `APIs REST` · `MVC` · `Scrum` · `Pruebas`

## 📂 Proyectos destacados

<table>
  <tr>
    <td width="50%"><a href="https://github.com/jmorenoyepes-ai/Kancha"><img src="./assets/proyecto-1.svg" width="100%" alt="KANCHA: tienda online de fútbol con productos en 3D. Ver repositorio." /></a></td>
    <td width="50%"><a href="https://github.com/jmorenoyepes-ai/INTSHOT-django"><img src="./assets/proyecto-2.svg" width="100%" alt="INTSHOT: inventario, compras, pedidos y contabilidad para empresas textiles. Ver repositorio." /></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/jmorenoyepes-ai/MundoBarrista"><img src="./assets/proyecto-3.svg" width="100%" alt="MundoBarrista: estadísticas de la Liga colombiana, en desarrollo. Ver repositorio." /></a></td>
    <td width="50%"><a href="https://github.com/jmorenoyepes-ai/jmorenoyepes-ai.github.io"><img src="./assets/proyecto-4.svg" width="100%" alt="Portafolio con avatar 3D y mini juego pixel art. Ver repositorio." /></a></td>
  </tr>
</table>

<details>
<summary><b>✦ KANCHA — funcionalidades y detalles técnicos</b></summary>
<br />

Tienda online de una marca de fútbol colombiana, publicada en **[kancha-iota.vercel.app](https://kancha-iota.vercel.app)**.

- Productos en 3D con Three.js / React Three Fiber y personalizador de camisetas en vivo
- Carrito, checkout con pasarela **simulada** (tarjeta, PSE, Nequi, contra entrega) y cupones
- Dos minijuegos en 3D que regalan cupones reales, con validación anti-trampa en el servidor
- Autenticación con JWT (jose), contraseñas con bcrypt, roles y panel de administración
- PostgreSQL + Prisma (15 tablas), validación compartida con Zod y API pública `/api/v1` para la app móvil
- Animaciones con GSAP + Lenis, pruebas con Vitest, Docker Compose y despliegue en Vercel + Supabase

<table>
  <tr>
    <td width="50%"><img src="./assets/kancha-tienda.webp" alt="Tienda de KANCHA con camisetas en 3D" /></td>
    <td width="50%"><img src="./assets/kancha-personaliza.webp" alt="Personalizador de camisetas de KANCHA" /></td>
  </tr>
</table>
</details>

<details>
<summary><b>✦ INTSHOT — funcionalidades y detalles técnicos</b></summary>
<br />

Proyecto formativo del SENA: plataforma web para empresas textiles con panel administrativo y tienda para clientes.

- Roles con permisos: administrador y cliente
- Dashboard con ventas, valor del inventario y alertas de stock bajo
- Movimientos de inventario automáticos (entradas y salidas)
- API REST documentada con Swagger y ReDoc (`drf-spectacular`)
- App móvil en Flutter, envío de correos y recuperación de contraseña
- Documentación completa: ERS IEEE 830, UML, MER, manuales y pruebas

<table>
  <tr>
    <td width="50%"><img src="./assets/intshot-dashboard.png" alt="Panel de control de INTSHOT" /></td>
    <td width="50%"><img src="./assets/intshot-catalogo.png" alt="Catálogo de productos de INTSHOT" /></td>
  </tr>
</table>
</details>

<details>
<summary><b>✦ MundoBarrista — funcionalidades y detalles técnicos</b></summary>
<br />

Proyecto personal (en desarrollo) para aprender un stack moderno uniendo dos cosas que me gustan: el código y el fútbol.

- Next.js + TypeScript + Tailwind en el frontend
- PostgreSQL con Prisma como ORM y Redis para caché
- Entorno completo con Docker
</details>

<details>
<summary><b>✦ Portafolio — funcionalidades y detalles técnicos</b></summary>
<br />

- Avatar 3D con React Three Fiber que saluda y sigue el mouse
- Carta de jugador con mis habilidades y efecto 3D
- **Modo carrera:** mini juego pixel art que recorre mi historia, de Sabanalarga al estadio, con un penal al final
- Docker (desarrollo y producción con Nginx) y despliegue automático en GitHub Pages
</details>

**Otros:** [API de Clientes y Productos](https://github.com/jmorenoyepes-ai/apibasica344) (Node.js, Express y MongoDB), [ALQUIPC](https://github.com/jmorenoyepes-ai/ALQUIPC), facturación de alquiler de portátiles, y la [landing page de INTSHOT](https://github.com/jmorenoyepes-ai/landing-page-INTSHOT), con fondo 3D en canvas.

## 🧭 Trayectoria

```diff
  2023  init   Bachiller + Media Técnica en Sistemas · I.E. San José, Sabanalarga
  2025  feat   Tecnólogo en Análisis y Desarrollo de Software · SENA Itagüí
  2026  feat   Curso complementario en Bases de Datos · SENA
+ 2026  HEAD   Etapa práctica en desarrollo de software · Tecnoparque SENA, Nodo Medellín
```

<p align="center">
  <sub>Español nativo · Inglés B1 &nbsp;·&nbsp; <i>Disciplina en cada línea de código.</i></sub>
</p>
