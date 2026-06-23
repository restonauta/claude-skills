# Claude Skills

Colección de skills (slash commands) para [Claude Code](https://claude.ai/code).

## Instalación

Copia el archivo `.md` que quieras a `~/.claude/commands/` y reinicia Claude Code.

```bash
cp commands/privacidad-chile.md ~/.claude/commands/
```

## Skills disponibles

### `/privacidad-chile`

**Auditoría de cumplimiento — Ley 21719 (Chile)**

Analiza cualquier proyecto web o app en busca de brechas con la Ley N° 21.719 de Protección de Datos Personales (vigente 1-DIC-2026).

**Cubre:**
- Principios de tratamiento (Art. 3°)
- Derechos ARSOPB — Acceso, Rectificación, Supresión, Oposición, Portabilidad, Bloqueo (Arts. 4°–11°)
- Base legal y consentimiento (Arts. 12°–13°)
- Política de privacidad — 12 ítems obligatorios (Art. 14 ter)
- Privacidad por diseño (Art. 14 quáter)
- Seguridad técnica (Art. 14 quinquies)
- Notificación de brechas en ≤72h (Art. 14 sexies)
- Datos sensibles — salud, religión, sexualidad (Art. 16°)
- Datos de menores de 14 años (Art. 16 quáter)
- Transferencias internacionales (Arts. 27°–29°)
- Evaluación de impacto — EIPD (Art. 15 ter)
- Contratos con encargados/procesadores (Art. 15 bis)

**Output:** informe con hallazgos CRÍTICOS/GRAVES/LEVES + plan de acción + documentos a crear.

**Sanciones que previene:** hasta 20.000 UTM (~$1.500M CLP) por infracciones gravísimas.

---

> Skills creados para uso con Claude Code CLI. No contienen credenciales ni datos de proyectos específicos.
