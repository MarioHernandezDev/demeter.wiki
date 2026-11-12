<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de equipo</h1>
<p>Cinco áreas, cada una con un único dueño. Cada archivo del repositorio pertenece a una sola persona (ver <code>.github/CODEOWNERS</code>), así trabajamos en paralelo sin pisarnos.</p>
<h2>Roles</h2>

Persona | Rol | Se encarga de
-- | -- | --
Alex | Backend y API | FastAPI dentro de Reflex, autenticación, ingesta de datos, histórico, endpoint del dashboard, WebSocket
David | Datos y simulador | Modelos y migraciones, repositorio de consultas compartido, datos semilla, simulador de sensores y escenarios de demo
Nieto | Frontend Reflex | Layout y tema, login, parcelas, gestión de umbrales, mapa, diseño responsive
Mario Luna | Dashboard y alertas | Motor de alertas, dashboard en tiempo real, gráficas históricas, página de alertas, avisos por Telegram
Mario Hernández | Innovación y DevOps | Repositorio, CI y Docker, predicción a 24 h, recomendación de riego, exportación CSV


<p><strong>MVP</strong> = el simulador envía datos → la API los guarda → salta una alerta → se ve en el dashboard, desde el móvil.</p>
<h2>Dependencias críticas</h2>
<p>Si una de estas tareas se retrasa, <strong>se avisa ese mismo día</strong> en el grupo:</p>
<pre><code class="language-mermaid">flowchart LR
  E1[E1 Repo] --&gt; B1[B1 Modelos] --&gt; B6[B6 Repositorio] --&gt; A5[A5 Ingesta]
  D2[D2 Motor de alertas] --&gt; A5
  A5 --&gt; B4[B4 Simulador] --&gt; MVP{{MVP}}
  B6 --&gt; D3[D3 Dashboard] --&gt; MVP
</code></pre>
<h2>Quién hace qué en la final</h2>
<ul>
<li><strong>Nieto:</strong> problema y solución.</li>
<li><strong>Mario Hernández:</strong> conduce la demo.</li>
<li><strong>David:</strong> lanza el escenario <code>helada</code> en directo para que salte la alerta.</li>
<li><strong>Mario Luna:</strong> enseña la alerta en el móvil y el aviso de Telegram.</li>
<li><strong>Alex:</strong> explica la arquitectura y responde las preguntas técnicas.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Plan de equipo

Cinco áreas, cada una con un único dueño. Cada archivo del repositorio pertenece a una sola persona (ver `.github/CODEOWNERS`), así trabajamos en paralelo sin pisarnos.

## Roles

| Persona | Rol | Se encarga de |
| --- | --- | --- |
| **Alex** | Backend y API | FastAPI dentro de Reflex, autenticación, ingesta de datos, histórico, endpoint del dashboard, WebSocket |
| **David** | Datos y simulador | Modelos y migraciones, repositorio de consultas compartido, datos semilla, simulador de sensores y escenarios de demo |
| **Nieto** | Frontend Reflex | Layout y tema, login, parcelas, gestión de umbrales, mapa, diseño responsive |
| **Mario Luna** | Dashboard y alertas | Motor de alertas, dashboard en tiempo real, gráficas históricas, página de alertas, avisos por Telegram |
| **Mario Hernández** | Innovación y DevOps | Repositorio, CI y Docker, predicción a 24 h, recomendación de riego, exportación CSV |

Además, cada persona tiene una tarea transversal de las que puntúan:

| Persona | Tarea transversal |
| --- | --- |
| Alex | Documento de [arquitectura](https://github.com/MarioHernandezDev/demeter/blob/main/docs/arquitectura.md) y decisiones ([arquitectura](https://github.com/MarioHernandezDev/demeter/blob/main/docs/arquitectura.md) y ADR en la carpeta docs/adr) |
| David | README |
| Nieto | Diapositivas del pitch |
| Mario Luna | QA, bitácora semanal y CHANGELOG |
| Mario Hernández | Guion de la demo y plan B |

## Tareas

Cada tarea es una issue con su ID (`[A3]`, `[D2]`…), su rama y su criterio de "hecho". Una tarea solo está **hecha** cuando su PR está revisada, con el CI en verde y unida a `main`.

| Área | Tareas |
| --- | --- |
| A · Alex | A1 Contrato API y stubs · A3 Auth · A4 Parcelas y sensores · A5 Ingesta e histórico · A6 Dashboard · A7 WebSocket · A8 Tests |
| B · David | B1 Modelos · B2 Migraciones · B6 Repositorio · B3 Seed · B4 Simulador · B5 Escenarios y backfill · B8 BD de demo · B7 Tests |
| C · Nieto | C1 Wireframes y tipos · C2 Layout · C3 Login · C4 Parcelas · C5 Umbrales · C7 Mapa · C6 Responsive y tests |
| D · Mario Luna | D1 Contrato alertas · D2 Motor de alertas · D3 Dashboard · D4 Gráficas · D5 Página de alertas · D6 Telegram · D7 Tests |
| E · Mario Hernández | E1 Repo · E2 CI · E3 Contrato insights · E9 Docker · E4 Predicción · E7 Página insights · E5 Riego · E6 Exportación · E8 Tests |

## Calendario

| Semana | Fase | Qué se cierra | Hito |
| --- | --- | --- | --- |
| 12/11–15/11 | Arranque y contratos | Esqueleto del repo, CI, esquema de BD, contrato de API, tipos de UI, reglas de alertas, formato de insights, stubs | **Contratos congelados · 15/11** |
| 16/11–22/11 | Núcleo y MVP | Migraciones, seed, repositorio real, auth, layout, login, motor de alertas, ingesta, simulador, dashboard | **MVP de extremo a extremo · 22/11** |
| 23/11–29/11 | Profundidad e innovación | Gráficas, umbrales, página de alertas, predicción, riego, exportación. Extras si hay tiempo: WebSocket, mapa, Telegram | **Congelación de funcionalidades · 29/11** |
| 30/11–6/12 | Calidad | Solo errores, tests, responsive, README, arquitectura, plan de pruebas | **Congelación de código · 6/12** |
| 7/12–8/12 | Entrega | Revisión final, etiqueta `v1.0.0`, subida a la plataforma | **Entrega · 8/12** |
| 9/12–16/12 | Final | Pitch, demo y ensayos. Nada de código salvo errores críticos | **Gran Final · 16/12** |

**MVP** = el simulador envía datos → la API los guarda → salta una alerta → se ve en el dashboard, desde el móvil.

## Dependencias críticas

Si una de estas tareas se retrasa, **se avisa ese mismo día** en el grupo:

```mermaid
flowchart LR
  E1[E1 Repo] --> B1[B1 Modelos] --> B6[B6 Repositorio] --> A5[A5 Ingesta]
  D2[D2 Motor de alertas] --> A5
  A5 --> B4[B4 Simulador] --> MVP{{MVP}}
  B6 --> D3[D3 Dashboard] --> MVP
```

## Quién hace qué en la final

- **Nieto:** problema y solución.
- **Mario Hernández:** conduce la demo.
- **David:** lanza el escenario `helada` en directo para que salte la alerta.
- **Mario Luna:** enseña la alerta en el móvil y el aviso de Telegram.
- **Alex:** explica la arquitectura y responde las preguntas técnicas.