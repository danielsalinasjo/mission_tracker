# 🗡️ Project Ascension — Mission Tracker

> *"Arise."* — The System

Tracker personal de productividad con estética **Solo Leveling / cyberpunk**, diseñado para neurodivergencia (TDAH) y para sostener procesos largos: cambio de trabajo, recuperación física, side quests técnicas (videojuego en C#).

No es una app genérica de hábitos. Es un sistema gamificado con quests, boss fights, XP, dailies y un side quest de 4 semanas (*The Forge*) para reconstruir habilidades de programación sin muletas de IA.

---

## ✨ Features

- **Daily Quests** — 5 hábitos clave (anti-scroll, micro-dosis, ritual, caminata, agua/proteína)
- **Boss Fights** — metas largas con fases marcables vía checkbox
- **The Forge** — side quest de 12 sesiones (4 semanas) clickeables, +30 XP cada una
- **Body Lab** — marcadores de salud con flags por estado (ok/warn/high/pending)
- **Sistema de XP** — recompensa por logro, no por distracción
- **Historial de días** — pips visuales, energía, notas, XP por día
- **Persistencia local** — `localStorage`, todo queda guardado en el navegador
- **Import / Export JSON** — backup y portabilidad
- **Print-ready** — CSS para imprimir estado actual
- **Cero dependencias** — un solo archivo HTML, sin build step

---

## 📦 Stack

- HTML + CSS + JavaScript vanilla
- Fuentes: Share Tech Mono + Rajdhani (Google Fonts)
- Sin frameworks, sin bundler, sin npm

---

## 🚀 Levantar en GitHub Pages

### Paso 1 — Crear el repo

```bash
# en tu carpeta local
mkdir mission-tracker
cd mission-tracker
git init
```

Copia tu archivo `mission_tracker.html` a esta carpeta y **renómbralo a `index.html`**:

```bash
mv mission_tracker.html index.html
```

> GitHub Pages sirve `index.html` por defecto. Si lo dejas como `mission_tracker.html`, tendrás que entrar a `tu-usuario.github.io/mission-tracker/mission_tracker.html` en lugar de la raíz.

Crea también el `README.md` (este archivo) y un `.gitignore`:

```bash
# .gitignore
.DS_Store
*.log
.vscode/
.idea/
ascension_*.json
```

### Paso 2 — Subir a GitHub

```bash
# crear el repo en github.com primero (público o privado, GH Pages funciona en ambos
# si tienes cuenta Pro; en cuenta free GH Pages requiere repo público)

git add .
git commit -m "feat: mission tracker initial release"
git branch -M main
git remote add origin https://github.com/danielsalinasjo/mission-tracker.git
git push -u origin main
```

### Paso 3 — Activar GitHub Pages

1. Ve al repo en GitHub → **Settings** → **Pages** (en el sidebar izquierdo)
2. En **Source**, elige `Deploy from a branch`
3. **Branch:** `main` · **Folder:** `/ (root)`
4. **Save**
5. Espera 30-60 segundos. GitHub te mostrará la URL arriba: `https://danielsalinasjo.github.io/mission-tracker/`

### Paso 4 — Verificar

Abre la URL. Deberías ver el dashboard vacío. Importa tu JSON desde el menú **⬆ IMPORTAR**.

---

## 🔄 Workflow de cambios

Cada vez que modifiques el HTML:

```bash
git add index.html
git commit -m "feat: descripción del cambio"
git push
```

GitHub Pages re-deploya automáticamente en 1-2 minutos.

---

## 💾 Backup de tus datos

El estado vive en `localStorage` del navegador. **Es local a ese navegador**, así que:

- **Cambias de navegador o equipo** → tus datos no se sincronizan automáticamente
- **Limpias caché del sitio** → los datos se borran
- **Modo incógnito** → no persiste

### Estrategia recomendada

1. **Exporta semanalmente** desde el menú **⬇ EXPORTAR** (descarga `ascension_YYYY-MM-DD.json`)
2. Guarda esos JSON en una carpeta con sync (Drive, Dropbox, iCloud)
3. **Opcional:** versiona los JSON en un repo privado aparte si quieres historial completo

```bash
# carpeta separada para backups versionados
mkdir mission-tracker-backups
cd mission-tracker-backups
git init
# ir copiando los exports periódicamente y commiteando
```

---

## ⚙️ Custom domain (opcional)

Si tienes dominio propio:

1. En el repo, agrega un archivo `CNAME` con tu dominio: `tracker.danielsalinasjo.dev`
2. En tu DNS, agrega un registro `CNAME` apuntando a `danielsalinasjo.github.io`
3. En **Settings → Pages → Custom domain**, ingresa el dominio y marca *Enforce HTTPS*

---

## 🎯 Uso diario

1. **Antes de dormir:** abrir el tracker → **[ CERRAR DÍA ]** → marcar dailies + Forge si hubo + energía + notas
2. **Durante la semana:** marcar fases de boss completadas (click en el checkbox de cada fase)
3. **Sesiones de Forge:** click en la sesión cuando termines (+30 XP automáticos)
4. **Domingo:** **⬇ EXPORTAR** y guardar el JSON como backup

---

## 🗺️ Estructura del estado

```jsonc
{
  "meta": {        // info del jugador, XP total, streak
    "player": "...",
    "total_xp": 275,
    "streak": 1
  },
  "player_status": { "hp": 40, "mp": 30, "str": 20, "int_stat": 60 },
  "boss_fights": [ /* array con phase_list por boss */ ],
  "forge_sessions": [ /* 12 sesiones, 4 semanas */ ],
  "health_markers": [ /* labs con flags */ ],
  "medication": [ /* tratamientos activos */ ],
  "pending_exams": [ /* exámenes con fechas */ ],
  "daily_log": [ /* historial día por día con dailies, XP, notas */ ]
}
```

---

## 🧠 Filosofía del proyecto

> Los mínimos son para romper inercia. Superarlos es bonus puro. No hay castigo por fallar — solo recompensa por cumplir.

- **TDAH-friendly:** binarios, tareas atómicas, dopamina por logro
- **Anti-procrastinación:** cero fricción para registrar progreso
- **No reemplaza un tracker profesional** — es un dashboard personal
- **Sin tracking externo, sin analytics, sin servidor** — todo local

---

## 🛠️ Roadmap (ideas futuras)

- [ ] Sync opcional vía gist privado de GitHub
- [ ] Vista calendario mensual con heatmap de dailies
- [ ] Gráficos de evolución de marcadores médicos
- [ ] Modo PWA (instalable, offline-first)
- [ ] Tema claro alternativo
- [ ] Side quests dinámicas configurables

---

## 📜 Licencia

MIT. Úsalo, fork, modifica. Si lo personalizas para tu proceso, mándame un pull request o un mensaje.

---

## 👤 Autor

**Daniel Salinas Jove** · Senior Backend Engineer (.NET / SQL Server) · Santiago, Chile

- GitHub: [@danielsalinasjo](https://github.com/danielsalinasjo)

---

*"No soy un E-Rank. Solo no me han dado el System todavía."*
