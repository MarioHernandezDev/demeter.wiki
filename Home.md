# Demeter

**Demeter** es el gemelo digital de tu finca (hasta 101 cultivos distintos; la finca de ejemplo de la demo es de aguacate): una web app responsiva para que un agricultor o técnico vea en tiempo real sus sensores (temperatura, humedad del suelo y ambiente, luminosidad y nivel del depósito), reciba alertas, sepa cuándo y cuánto regar y recorra su finca en 3D con el relieve real del terreno. Guarda el histórico, predice a 24 horas y calcula el agua y la economía de la finca.

Proyecto del equipo **Who is Json** para el **II Reto Agrotech Startup 2026** (Asociación Granada +).

| Fecha | Hito |
| --- | --- |
| 8/12/2026 | Entrega en la plataforma (el repositorio público, sin cambios después) |
| 16/12/2026 | Gran Final: presentación y demo en directo |

## Qué incluye

- Mapa de fincas, panel por parcela y **gemelo 3D** con árboles, tuberías, depósitos y sensores.
- **Alertas**, consejo de riego, predicción a 24 h, agua y economía.
- **Catálogo de 101 cultivos** con calendario, enfermedades y plagas, compañeros y coste de agua.
- **Grupos con roles** (admin, técnico, lector); las invitaciones llegan dentro de la app, sin correo.
- **App del móvil de sensores** (web y APK) y simulador, para enseñar la demo en directo.

## Esta wiki y el repositorio

La wiki explica **cómo trabaja el equipo**. Todo lo que explica **cómo funciona el proyecto** vive en el repositorio, porque pasa por ramas y pull requests:

| Qué buscas | Dónde está |
| --- | --- |
| Instalar y ejecutar la app, capturas, ejemplos de la API | [README](https://github.com/MarioHernandezDev/demeter/blob/main/README.md) |
| Arquitectura y decisiones técnicas | [Arquitectura](https://github.com/MarioHernandezDev/demeter/blob/main/docs/arquitectura.md) |
| Contrato de la API y modelo de datos | [API](https://github.com/MarioHernandezDev/demeter/blob/main/docs/api-contrato.md) · [Modelo de datos](https://github.com/MarioHernandezDev/demeter/blob/main/docs/modelo-datos.md) |
| Catálogo de cultivos | [Catálogo](https://github.com/MarioHernandezDev/demeter/blob/main/docs/catalogo-cultivos.md) |
| Despliegue y CI | [Despliegue](https://github.com/MarioHernandezDev/demeter/blob/main/docs/despliegue.md) · [CI](https://github.com/MarioHernandezDev/demeter/blob/main/docs/ci.md) |
| Tareas y estado | Pestañas **Projects** e **Issues** del repositorio |

## Páginas de la wiki

- [[Plan de equipo]]: quién hace qué, calendario e hitos.
- [[Normas de trabajo]]: ramas, commits, pull requests y revisiones.
- [[Cómo empezar|Como-empezar]]: instalar la app en un solo paso y abrir tu primera PR.

## Stack

Python 3.12 · Reflex · FastAPI · SQLModel · SQLite · GitHub Actions · Docker. Licencia **GPL-3.0-or-later**.
