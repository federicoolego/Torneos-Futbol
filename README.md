# ⚽ Fútbol · Estadísticas

Dashboard de los torneos de fútbol de **Lolo** y **Fede**. Misma línea visual y mismo login que
*Estadísticas de Pádel*, pero sin base de datos: toda la info sale de **un solo archivo**, `data/torneos.json`.

## 📂 Estructura

```
Estadisticas-Futbol/
├── index.html                  # Vista clásica: login + tabs (una por jugador del JSON)
├── interactivo.html            # Vista interactiva: canchas en 3D, podio, evolución, línea de tiempo, búsqueda y filtros cruzados
├── css/                        # styles.css · admin.css (login/modal) · theme.css (claro/oscuro)
├── js/
│   ├── theme.js                # Tema claro/oscuro
│   ├── supabase-client.js      # Cliente Supabase (SOLO para el login)
│   ├── auth-gate.js            # Login obligatorio (idéntico al de Pádel)
│   └── app.js                  # Dashboards: filtros, KPIs, gráficos, tabla, WhatsApp
├── data/torneos.json           # ← única fuente de datos
└── apps-script/
    └── Exportar-Torneos-JSON.gs  # Script para el Google Sheet que genera el JSON
```

## ✨ Vista interactiva

Botón **✨ Vista interactiva** arriba a la derecha en `index.html` → abre `interactivo.html`; desde ahí, **📊 Vista clásica** vuelve al dashboard original. Comparten login (la sesión de Supabase se reutiliza, no hay que volver a ingresar) y la misma fuente de datos (`data/torneos.json`), así que **no hay nada extra que actualizar**. La vista clásica no cambió.

- **Pestañas por jugador** (Lolo, Fede…): se arman solas desde `jugadores` del JSON.
- **Canchas / Desde arriba**: cada cancha es un *torneo*, un *equipo* o una *categoría* (se elige arriba de la escena). La altura es la cantidad de torneos y el color el % de podios; el pulso marca el último torneo jugado.
- **Podio**: un bloque por torneo, la altura es hasta dónde llegó (campeón, subcampeón, semis…).
- **Evolución**: % de podios acumulado torneo a torneo, con los títulos y subcampeonatos marcados.
- **Línea de tiempo** (un cuadradito por torneo), **búsqueda**, **"Para revisar ahora"** y panel de detalle con el cuadro del torneo. Todo se cruza con los filtros (Año, Categoría, Puesto, Últimos N).
- Los torneos sin `puesto` se ven como *en curso* (cuadradito punteado) y no entran en KPIs ni gráficos, igual que en la vista clásica.
- Es solo-oscuro (no usa el botón de tema) y solo lectura.

## 🔄 Flujo de actualización

1. Cargás el torneo en el Google Sheet (pestaña **LOLO** o **FEDE**).
2. En el Sheet: **⚽ Fútbol → Publicar en GitHub (commit)**. Listo: el script commitea `data/torneos.json`
   y GitHub Pages se republica solo (~1 min). Si lo único que cambió es la fecha `actualizado`, no hace commit.

*Alternativa manual:* **⚽ Fútbol → Ver / copiar / descargar JSON**, pegás en `data/torneos.json` y commit.

### 🔑 Alta de la publicación automática (una sola vez)

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → *Generate new token*.
   - Repository access: **Only select repositories → Torneos-Futbol**
   - Permissions → Repository → **Contents: Read and write** (nada más)
   - Poné vencimiento (ej. 1 año) y anotá la fecha para renovarlo.
2. En el Sheet: **⚽ Fútbol → Configurar token de GitHub** y pegás el token. Queda en *Propiedades del script*,
   no en el código ni en una celda.
3. **⚽ Fútbol → Publicar en GitHub**. La primera vez Google pide autorizar "conectarse a un servicio externo".
4. Opcional: **⚽ Fútbol → Activar publicación diaria automática** (~6 AM; si falla te llega un mail).

Si el proyecto de Apps Script tiene `appsscript.json` con `oauthScopes` explícitos, agregá
`https://www.googleapis.com/auth/script.external_request` (y `script.scriptapp`, `script.send_mail` para el trigger y el mail de error).
Quien pueda **editar** el script puede ver el token: no compartas el Sheet con permiso de edición a quien no corresponda.

Instalación del script: ver el encabezado de `apps-script/Exportar-Torneos-JSON.gs`.

## 🧾 Formato del JSON

```json
{
  "actualizado": "2026-11-26",
  "jugadores": [
    {
      "clave": "lolo",
      "nombre": "Lolo",
      "torneos": [
        {"id": 1, "anio": 2026, "equipo": "Sanchez F.C", "torneo": "Torneo Amistad - GRUD", "categoria": "F8",
         "zona": true, "octavos": false, "cuartos": false, "semifinal": true, "final": true,
         "puesto": "campeon"}
      ]
    }
  ]
}
```

- `categoria`: modalidad del torneo — `F5`, `F6`, `F7`, `F8`, `F9`, `F11`, `Futsal` (o `null` si no se cargó).
  El script y la app normalizan variantes: `Fútbol 5` / `f-5` → `F5`, `salón` → `Futsal`. Cualquier otro texto se respeta tal cual.
- `zona / octavos / cuartos / semifinal / final`: `true` si hay ✅ en el Excel.
- `puesto`: `campeon` · `subcampeon` · `semifinal` · `cuartos` · `octavos` · `zona` · `null` (sin puesto todavía).
  Equivale al dropdown del Excel: 🥇Campeón · 🥈Subcampeón · Semifinal · 4️⃣tos · 8️⃣vos · Zona.
- Las pestañas de la app se arman solas con `jugadores`. Para sumar una persona: nueva pestaña en el Sheet,
  una línea en `JUGADORES` del script y listo.

## 🏷️ Columna CATEGORÍA en el Sheet

En cada pestaña (LOLO y FEDE) agregá una columna **CATEGORÍA** (la posición da igual: el script mapea por nombre).
Conviene ponerle validación de datos (Datos → Validación de datos → Lista de elementos):
`F5, F6, F7, F8, F9, F11, Futsal` — así no hay typos y los filtros/gráficos agrupan bien.

En la app aparece como filtro **Categoría**, columna **Cat.** en la tabla y un gráfico *Categoría · torneos y % podios*
(se oculta solo si ningún torneo tiene categoría cargada).

## 📊 Cómo se calculan las estadísticas

- Un torneo cuenta como **jugado** cuando tiene `puesto` (igual que `COUNTA(PUESTO)` del Excel).
  Los que no tienen puesto aparecen en la tabla como **En curso** y no entran en KPIs ni gráficos.
- **Podios** = campeón + subcampeón. **% Podios** = podios / jugados.
- **Finales jugadas** = campeón + subcampeón (o ✅ en FINAL). **% Finales ganadas** = campeones / finales.
- **Semifinales alcanzadas** = torneos que llegaron a semis o más lejos.
- El Excel guarda solo el **año** (no la fecha): el gráfico de títulos usa el orden de los torneos (año + `#`).

## ▶️ Verlo localmente

```bash
python -m http.server 8000   # y abrir http://localhost:8000
```
En GitHub Pages funciona directo.

## 🔒 Seguridad

El login (Supabase Auth) bloquea la interfaz, pero `data/torneos.json` es un archivo estático:
quien conozca la URL puede leerlo sin loguearse. Es el mismo comportamiento del modo Local de la app de Pádel.
Si los datos tienen que ser realmente privados, hay que servirlos desde un backend con sesión.
