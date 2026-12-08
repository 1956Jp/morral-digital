# Pendientes del proyecto — El Morral Digital

Última actualización: 2026-12-06.

## 1. Correo EmailJS — operativo (verificado 2026-12-06)

La prueba real de «Leer gratis» con `abogjoseperez014@gmail.com` devolvió **`200 OK`**
y creó la fila `GR-U0DW7Y` en `solicitudes` con el enlace de la edición de 1900 de
*El presidio político en Cuba*. El antiguo `404 Account not found` ya no ocurre.

- **Pendiente de confirmación:** revisar la bandeja/spam del destinatario.
- **Allowlist:** `https://1956jp.github.io`, el dominio de Vercel (si se usa) y
  `http://localhost:8000`.
- **Diagnóstico:** `404` cuenta/Service caídos · `403` origen no permitido ·
  `400` Public Key inválida.
- **Si hay que reconectar:** crear/entrar a la cuenta en
  [dashboard.emailjs.com](https://dashboard.emailjs.com), conectar el Service,
  recrear la plantilla de `emailjs/plantilla-cliente.html` (To Email = `{{email}}`)
  y actualizar `config.js` → `emailjs`; subir `?v=` si se toca `index.html`.

## 2. Copia externa (CWD) — actualizada 2026-12-06

`/home/kali/Proyectos/morral-digital` quedó sincronizada con el repo (`?v=44`,
docs y `assets/favicon.svg`). Sigue sin `.git`: editar, servir y commitear desde
`morral-digital/`. Verificación: `?v=44` en el `index.html` externo y `cmp` de los
archivos rastreados outer↔repo sin diferencias.

## 3. Próximos pasos candidatos (fase, no urgentes)

- **UI de «Recursos»**: vista sección en el sitio (filtros por
  materia/grado/idioma) + formulario de envío que haga `INSERT recursos`
  (`estado='pendiente'`) contra la RLS ya aplicada; moderación desde el
  Table Editor. Esquema listo en `db/supabase_recursos.sql` (ver
  AGENTS.md «Recursos educativos»).
- **B2** → hecho (2026-12-06): EmailJS `200 OK` (ref. `GR-U0DW7Y`); solo falta confirmar la recepción en la bandeja/spam del destinatario.
- **Contraste modo oscuro**: medir con WCAG AA y ajustar variables si hace
  falta (única parte de Fase 0 abierta).
- Revisar periódicamente advisors de seguridad/performance de Supabase
  (ónimo MCP) — hoy 0 lints de seguridad.
