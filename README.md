# 🤖 Setter IA — Dashboard de Llamadas IA

Dashboard de setting automatizado de leads para **servicios de Inteligencia Artificial y automatización**.
Fork del sistema general de llamadas outbound, adaptado específicamente para vender IA a empresas.

## Stack

- **Frontend**: HTML + Vanilla JS + CSS (dark mode, glassmorphism)
- **IA Voice**: [Vapi](https://vapi.ai) — llamadas outbound con transcripción
- **Base de datos**: [NocoDB](https://nocodb.com) — tablas de leads, logs y demos agendadas
- **Deploy**: Vercel

---

## Setup

```bash
cp config.example.js config.js
# Rellena tus API keys en config.js
npm install
npm run dev
```

---

## ✅ Lo que se reutiliza del proyecto base

| Módulo | Archivo | Estado |
|---|---|---|
| Dashboard general + KPIs | `index.html` | ✅ Reutilizable |
| Estilos dark mode / glassmorphism | `style.css` | ✅ Reutilizable |
| Lógica de llamadas Vapi | `main.js` | ✅ Reutilizable (adaptar prompt) |
| Monitor en tiempo real | `main.js` → realtime | ✅ Reutilizable |
| Programador bulk de llamadas | `main.js` → scheduler | ✅ Reutilizable |
| Informes diarios con IA | `daily_analysis.mjs` | ✅ Reutilizable |
| Import CSV de leads | `main.js` → leads tab | ✅ Reutilizable |
| Retry / Rellamar con contexto | `retry_call.mjs` | ✅ Reutilizable |

---

## 🔧 Lo que hay que cambiar / adaptar

### 1. Asistente Vapi (CRÍTICO)
- Crear un **nuevo asistente** en Vapi específico para venta de IA
- El `systemPrompt` debe cubrir: casos de uso IA, automatización de procesos, ahorro de tiempo/coste, demos gratuitas
- Perfilar si el lead es tomador de decisión (CEO, director, gerente) o no
- Objetivo: **agendar una demo online de 20 minutos** (no una visita física)
- Actualizar `VAPI_ASSISTANT_ID` en `config.js`

### 2. NocoDB — Tablas
Crear nuevas tablas con campos adaptados al sector IA:
- **Leads IA**: nombre, cargo, empresa, teléfono, email, sector de la empresa, nº empleados, pain point principal, herramientas que usan
- **Logs de Llamadas**: misma estructura base
- **Demos Confirmadas**: nombre, cargo, empresa, email, fecha/hora de la demo, plataforma (Zoom/Meet/Teams)

### 3. Campos del dashboard (moderado)
- **"Empresa"**: mantener (es B2B)
- **"Sector"**: mantener — crucial para personalizar el pitch IA por vertical
- Añadir campo **"Cargo"** (CEO, Director, Gerente, etc.) — clave para saber si es decisor
- Añadir campo **"Nº empleados"** — segmenta PYME vs empresa grande
- Añadir campo **"Pain point"** detectado en conversación
- En datos confirmados: cambiar "visita técnica" → **"Demo online"** con fecha + plataforma

### 4. Prompt del agente IA
Propuesta de guión:
1. Presentación rápida + hook de curiosidad ("¿ha pensado en cuánto tiempo pierde su equipo en tareas repetitivas?")
2. Detectar pain point concreto (atención al cliente, ventas, administración, RRHH)
3. Presentar solución IA como resultado, no como tecnología
4. Cerrar con demo online de 20 min, sin coste
- Capturar siempre: cargo del interlocutor, tamaño empresa, pain point, disponibilidad para demo

### 5. Textos y branding del UI
- Título: **"Setter IA Dashboard"**
- Logo: cambiar `logo.png` por logo IA/robot
- Agentes en los selects: nombre del nuevo agente IA (ej: "Alejandro — Setter IA")
- Metric label: cambiar "Confirmados" por **"Demos Agendadas"**
- Versión: `v0.1.0`

### 6. Scripts de utilidad
- `bulk_call_all.mjs`: actualizar `assistantId` al agente IA
- `preflight_check.mjs`: ajustar si los campos del lead cambian
- `schedule_tomorrow.mjs`: funciona tal cual — ideal para campañas matutinas B2B

---

## 📋 Hoja de ruta por fases

```
FASE 1 — Funcional (1-2 días)
  [ ] Crear asistente Vapi para setter IA (prompt + herramientas)
  [ ] Crear tablas NocoDB con campos B2B IA
  [ ] Actualizar config.js con nuevos IDs
  [ ] Añadir campo "Cargo" en la tabla de leads del UI

FASE 2 — Optimización (3-5 días)
  [ ] Datos confirmados: añadir "Fecha demo" + "Plataforma"
  [ ] Score adaptado: puntuar si el lead es decisor + tiene pain point claro
  [ ] Branding (logo, título, colores — morado/azul tech)
  [ ] Filtro por sector de empresa

FASE 3 — Avanzado
  [ ] Informe diario con KPIs IA: demos agendadas, tasa decisor, pain points más comunes
  [ ] Integración con calendario (Google Calendar invite automático al confirmar demo)
  [ ] Segmentación por tamaño de empresa y sector
```

---

## 💡 Diferencias clave vs setter-solar

| Aspecto | setter-solar | setter-ia |
|---|---|---|
| Tipo de cliente | B2C / B2B pequeño | B2B (PYME / empresa mediana) |
| Objetivo de la llamada | Visita técnica en domicilio | Demo online 20 min |
| Campo clave extra | Tipo de inmueble | Cargo del interlocutor |
| Sector | Energía / fotovoltaico | Todos los sectores |
| Pitch | Ahorro factura + subvenciones | Ahorro tiempo + eficiencia operativa |
| Ciclo de venta | Corto (decisión rápida) | Medio (necesita demo antes de comprar) |
