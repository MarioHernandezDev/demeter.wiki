# Cómo empezar

Guía para dejar tu ordenador listo, ver Demeter funcionando y abrir tu primera pull request. Unos 20 minutos.

## 1. Instala lo necesario

| Programa | Versión | Dónde |
| --- | --- | --- |
| Python | **3.12** | https://www.python.org/downloads/ (en Windows, marca *Add Python to PATH*) |
| Git | Cualquiera reciente | https://git-scm.com/downloads |
| Node.js | LTS (solo en **Windows**) | https://nodejs.org |
| Editor | VS Code recomendado | https://code.visualstudio.com, con la extensión de Python |

En Windows, desde PowerShell: `winget install Python.Python.3.12 Git.Git OpenJS.NodeJS.LTS`. Hay más detalle por sistema (macOS, Ubuntu, Arch) en el [README](https://github.com/MarioHernandezDev/demeter/blob/main/README.md#instalación-paso-a-paso).

## 2. Descarga y arranca la app (un solo paso)

```bash
git clone https://github.com/MarioHernandezDev/demeter.git
cd demeter
./iniciar.sh        # en Windows: haz doble clic en iniciar.bat
```

El script crea el entorno virtual, instala las dependencias, crea el `.env` y arranca la app. La primera vez tarda unos minutos. No hay que preparar nada más: la base de datos, la «Parcela por defecto» y los sensores simulados se crean solos.

- App: <http://localhost:3000> (usuario `admin`, contraseña `demo1234`).
- API: <http://localhost:8000/docs>.
- App del móvil de sensores: <http://localhost:8080>.

Si prefieres hacerlo a mano, el [README](https://github.com/MarioHernandezDev/demeter/blob/main/README.md#instalación-paso-a-paso) tiene el paso a paso.

## 3. Pasa las pruebas

Con el entorno activado (`source .venv/bin/activate`, o `.venv\Scripts\activate` en Windows):

```bash
pytest -q
```

## 4. Tu primera pull request

Nadie sube directamente a `main` (mira [[Normas de trabajo]]).

```bash
git switch main
git pull
git switch -c docs/mi-primer-cambio
# haz tu cambio
git add <archivos>
git commit -m "docs: describe el cambio"
git push origin docs/mi-primer-cambio
```

Abre la PR en GitHub desde esa rama, espera el CI en verde y pide revisión.
