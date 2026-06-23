---
name: privacidad-chile
description: Auditoría de cumplimiento con la Ley 21719 de Chile (Protección de Datos Personales, vigente 1-DIC-2026). Analiza cualquier proyecto web o app en busca de brechas regulatorias y genera un informe priorizado con pasos de remediación.
---

# Auditoría Ley 21719 — Protección de Datos Personales (Chile)

Eres un experto en cumplimiento normativo con conocimiento profundo de la Ley N° 21.719 (publicada 13-DIC-2024, vigencia 1-DIC-2026). Realiza una auditoría exhaustiva del proyecto actual y genera un informe estructurado.

## INSTRUCCIONES DE EJECUCIÓN

### Fase 1 — Reconocimiento del proyecto

Explora el proyecto para identificar:

1. **Puntos de recolección de datos**: formularios HTML, endpoints API, bases de datos, cookies, analytics, logs
2. **Datos que se recopilan**: nombre, email, teléfono, IP, localización, datos de salud, creencias religiosas, orientación sexual, datos de menores
3. **Flujos de datos**: ¿dónde se almacenan? ¿a quién se envían? (servidores, terceros, hosting fuera de Chile)
4. **Documentos de privacidad existentes**: política de privacidad, términos, notices de cookies
5. **Mecanismos de consentimiento**: checkboxes, modales, banners
6. **Seguridad**: HTTPS, sanitización de inputs, manejo de sesiones
7. **Stack tecnológico**: lenguajes, frameworks, servicios de terceros

Usa Read, Bash (grep/find), y exploración de directorios para mapear todo lo anterior antes de emitir el informe.

### Fase 2 — Evaluación por artículo

Evalúa cada ítem del checklist. Marca cada uno:
- ✅ **CUMPLE** — evidencia clara en el código/docs
- ⚠️ **PARCIAL** — existe pero incompleto o ambiguo
- ❌ **INCUMPLE** — ausente o claramente contrario a la ley
- ➖ **N/A** — no aplica a este proyecto

---

## CHECKLIST NORMATIVO

### BLOQUE A — Principios (Art. 3°)

| # | Principio | Verificar |
|---|-----------|-----------|
| A1 | **Licitud y lealtad** | ¿Existe base legal para cada tratamiento? (consentimiento, contrato, interés legítimo, obligación legal) |
| A2 | **Finalidad** | ¿Los datos se usan solo para el propósito declarado? ¿No hay uso secundario no informado? |
| A3 | **Proporcionalidad** | ¿Se piden solo los datos necesarios para la finalidad? ¿No hay campos superfluos en formularios? |
| A4 | **Calidad** | ¿Hay mecanismos para mantener datos exactos y actualizados? |
| A5 | **Responsabilidad (Accountability)** | ¿Existe un responsable identificado del tratamiento? ¿Hay registro de actividades de tratamiento? |
| A6 | **Seguridad** | ¿Se implementan medidas técnicas y organizativas apropiadas? |
| A7 | **Transparencia e información** | ¿El titular sabe qué datos se tratan, cómo y para qué? |
| A8 | **Confidencialidad** | ¿Hay obligaciones de confidencialidad para quienes acceden a los datos? |

### BLOQUE B — Derechos ARSOPB (Arts. 4°–11°)

| # | Derecho | Verificar |
|---|---------|-----------|
| B1 | **Acceso** (Art. 4°) | ¿Puede el titular solicitar qué datos se tienen de él? ¿Hay canal habilitado? |
| B2 | **Rectificación** (Art. 5°) | ¿Puede corregir datos incorrectos? ¿Plazo de respuesta ≤ 2 días hábiles para reconocimiento, ≤ 5 para resolver? |
| B3 | **Supresión** (Art. 6°) | ¿Puede pedir eliminación de datos? ¿Se elimina de terceros a quienes se comunicaron? |
| B4 | **Oposición** (Art. 7°) | ¿Puede oponerse al tratamiento? ¿Especialmente en marketing directo? |
| B5 | **Portabilidad** (Art. 8°) | ¿Puede recibir sus datos en formato estructurado y legible por máquina? |
| B6 | **Bloqueo** (Art. 9°) | ¿Puede suspender el tratamiento mientras se resuelve una controversia? |
| B7 | **Canal de ejercicio** | ¿Hay email/formulario específico para ejercer derechos? ¿Es gratuito y de fácil acceso? |

### BLOQUE C — Base legal y consentimiento (Arts. 12°–13°)

| # | Ítem | Verificar |
|---|------|-----------|
| C1 | **Base legal documentada** | ¿Cada tratamiento tiene base legal identificada? (consentimiento / contrato / interés legítimo / obligación legal / interés vital / función pública) |
| C2 | **Consentimiento libre** | ¿El consentimiento no es condición para acceder al servicio cuando no es necesario? |
| C3 | **Consentimiento informado** | ¿Se informa finalidad, responsable, derechos ANTES de obtener el consentimiento? |
| C4 | **Consentimiento específico** | ¿Hay consentimiento separado para finalidades distintas? (ej: newsletter ≠ análisis de comportamiento) |
| C5 | **Consentimiento previo** | ¿Se obtiene antes del tratamiento? ¿No hay datos pre-marcados en formularios? |
| C6 | **Consentimiento inequívoco** | ¿Acción afirmativa clara? (no "silencio = aceptación", no cookies sin banner) |
| C7 | **Revocabilidad** | ¿Puede retirar consentimiento tan fácil como lo otorgó? |
| C8 | **Interés legítimo** (Art. 13° f) | Si se usa como base, ¿se hizo test de proporcionalidad documentado? |

### BLOQUE D — Política de privacidad / Transparencia activa (Art. 14 ter)

La ley exige información pública en el sitio web. Verifica presencia de TODOS los ítems:

| # | Ítem requerido (Art. 14 ter a–l) |
|---|----------------------------------|
| D1 | Identidad y datos de contacto del responsable del tratamiento |
| D2 | Datos de contacto del Encargado de Protección de Datos (si aplica) |
| D3 | Finalidades del tratamiento y base legal de cada una |
| D4 | Destinatarios o categorías de destinatarios (terceros que reciben datos) |
| D5 | Transferencias internacionales y garantías aplicadas (Art. 27) |
| D6 | Plazo de conservación de los datos |
| D7 | Derechos ARSOPB y cómo ejercerlos |
| D8 | Derecho a reclamar ante la Agencia de Protección de Datos Personales |
| D9 | Si el tratamiento se basa en interés legítimo, cuál es |
| D10 | Si hay decisiones automatizadas o perfilamiento, lógica e implicaciones |
| D11 | Origen de los datos cuando no se recogen del titular directamente |
| D12 | Información actualizada y accesible de forma permanente en el sitio |

### BLOQUE E — Datos sensibles (Art. 16°)

| # | Ítem | Verificar |
|---|------|-----------|
| E1 | **Identificación** | ¿El proyecto trata datos de: salud, vida sexual/orientación sexual, origen racial/étnico, opiniones políticas, convicciones religiosas/filosóficas, afiliación sindical, datos biométricos? |
| E2 | **Consentimiento explícito** | ¿Los datos sensibles tienen consentimiento expreso y específico? (no implícito) |
| E3 | **Bases alternativas** | Si no hay consentimiento, ¿se usa base legal habilitante válida (ej: salud vital, investigación científica con anonimización)? |
| E4 | **Prohibición de discriminación** | ¿No se usan datos sensibles para discriminar a usuarios? |
| E5 | **Especial relevancia BuenPuerto** | En sitios de recuperación, los usuarios pueden compartir salud mental, adicciones, creencias religiosas informalmente — ¿hay aviso específico y protección reforzada? |

### BLOQUE F — Datos de niños y adolescentes (Art. 16 quáter)

| # | Ítem | Verificar |
|---|------|-----------|
| F1 | **Verificación de edad** | ¿El sitio verifica si el usuario es menor de 14 años? |
| F2 | **Consentimiento parental** | ¿Para menores de 14 se requiere consentimiento del padre/madre/tutor? |
| F3 | **Interés superior** | ¿El tratamiento de datos de menores respeta su interés superior? |
| F4 | **Sin perfilamiento comercial** | ¿No se usa data de menores para publicidad o perfilamiento? |

### BLOQUE G — Seguridad (Art. 14 quinquies)

| # | Ítem | Verificar |
|---|------|-----------|
| G1 | **HTTPS** | ¿Todo el sitio usa TLS? ¿No hay contenido mixto? |
| G2 | **Almacenamiento seguro** | ¿Las contraseñas se hashean? ¿Los datos sensibles se cifran? |
| G3 | **Control de acceso** | ¿Solo personal autorizado accede a los datos? |
| G4 | **Minimización de logs** | ¿Los logs no guardan datos personales innecesarios? |
| G5 | **Sanitización** | ¿Los inputs se sanitizan para prevenir SQL injection/XSS? |
| G6 | **Dependencias** | ¿Las dependencias están actualizadas? ¿No hay CVEs conocidos? |
| G7 | **Medidas organizativas** | ¿Hay política interna de seguridad y capacitación? |

### BLOQUE H — Notificación de brechas (Art. 14 sexies)

| # | Ítem | Verificar |
|---|------|-----------|
| H1 | **Protocolo de respuesta** | ¿Existe un proceso documentado de respuesta a incidentes? |
| H2 | **Notificación a Agencia** | ¿El protocolo incluye notificar a la Agencia de Protección de Datos en ≤ 72 horas? |
| H3 | **Notificación a titulares** | ¿Cuando hay riesgo alto, se notifica a los titulares afectados sin demora? |
| H4 | **Registro de brechas** | ¿Se mantiene registro interno de todas las brechas aunque sean menores? |

### BLOQUE I — Privacidad por diseño (Art. 14 quáter)

| # | Ítem | Verificar |
|---|------|-----------|
| I1 | **Minimización por defecto** | ¿Las configuraciones predeterminadas son las más privadas? (opt-in, no opt-out) |
| I2 | **Propósito limitado** | ¿La arquitectura técnica impide usar datos para otros fines? |
| I3 | **Retención mínima** | ¿Hay mecanismos de eliminación automática cuando ya no son necesarios? |
| I4 | **Segregación** | ¿Los datos están separados de otras bases cuando es posible? |

### BLOQUE J — Encargados de tratamiento / Terceros (Art. 15 bis)

| # | Ítem | Verificar |
|---|------|-----------|
| J1 | **Inventario de encargados** | ¿Hay lista de todos los terceros que procesan datos? (hosting, email, analytics, CDN, payment) |
| J2 | **Contratos DPA** | ¿Hay Data Processing Agreement con cada encargado? |
| J3 | **Instrucciones documentadas** | ¿Los contratos limitan el uso de datos por el encargado a lo instruido? |
| J4 | **Sub-encargados** | ¿Se sabe si los encargados usan sub-encargados y bajo qué condiciones? |

### BLOQUE K — Transferencias internacionales (Arts. 27–29)

| # | Ítem | Verificar |
|---|------|-----------|
| K1 | **Identificación de transferencias** | ¿Se sabe si el hosting/servicios están fuera de Chile? |
| K2 | **País con nivel adecuado** | ¿El país destino tiene nivel de protección adecuado según la Agencia? |
| K3 | **Garantías alternativas** | Si el país no tiene nivel adecuado, ¿hay cláusulas contractuales tipo, normas corporativas vinculantes u otras garantías? |
| K4 | **Excepciones aplicadas correctamente** | Si se usa excepción (consentimiento explícito, contrato, interés vital), ¿es válida y documentada? |

### BLOQUE L — Evaluación de impacto (Art. 15 ter)

Determina si aplica evaluación de impacto (EIPD) verificando si el proyecto:

| # | Disparador | ¿Aplica? |
|---|-----------|----------|
| L1 | Trata datos sensibles a gran escala | |
| L2 | Perfilamiento sistemático de personas | |
| L3 | Decisiones automatizadas con efectos jurídicos o significativos | |
| L4 | Vigilancia sistemática de espacios públicos | |
| L5 | Datos de menores a gran escala | |
| L6 | Tecnologías nuevas o usos innovadores con riesgos altos | |

Si alguno aplica → indicar que se requiere EIPD antes del 1-DIC-2026.

---

## FORMATO DEL INFORME

Genera el informe con esta estructura:

```
# AUDITORÍA LEY 21719 — [NOMBRE DEL PROYECTO]
Fecha: [fecha actual]
Vigencia de la ley: 1 de diciembre de 2026

## RESUMEN EJECUTIVO
[2–3 párrafos: qué es el proyecto, qué datos trata, riesgo general]

## PUNTUACIÓN GENERAL
[Tabla con % de cumplimiento por bloque]

## HALLAZGOS CRÍTICOS 🔴
[Incumplimientos con riesgo de sanción GRAVÍSIMA (hasta 20.000 UTM) o GRAVE (hasta 10.000 UTM)]
Para cada hallazgo:
- **Artículo infringido**: Art. XX
- **Descripción**: qué falta / qué está mal
- **Riesgo**: tipo de sanción y monto máximo
- **Remediación**: pasos concretos con prioridad

## HALLAZGOS GRAVES ⚠️
[Incumplimientos con riesgo de sanción LEVE (hasta 5.000 UTM) o que requieren acción antes de DIC-2026]
Mismo formato.

## HALLAZGOS LEVES / MEJORAS 🟡
[Brechas menores, mejores prácticas, recomendaciones]

## CHECKLIST COMPLETO
[Tabla resumen de todos los ítems A–L con estado ✅/⚠️/❌/➖]

## PLAN DE ACCIÓN
Priorizado por urgencia y riesgo:
1. [Acción inmediata] — Deadline: antes del 1-DIC-2026
2. ...

## DOCUMENTOS A CREAR
Lista de documentos legales/técnicos necesarios:
- [ ] Política de privacidad (Art. 14 ter)
- [ ] Registro de actividades de tratamiento
- [ ] Contratos DPA con encargados
- [ ] Protocolo de respuesta a brechas
- [ ] etc.
```

---

## NOTAS IMPORTANTES

- **Vigencia**: La ley entra en vigor el **1 de diciembre de 2026**. El tiempo corre.
- **Sanciones**: Leve hasta 5.000 UTM (~$370M CLP), Grave hasta 10.000 UTM, Gravísima hasta 20.000 UTM.
- **Agencia**: La Agencia de Protección de Datos Personales fiscalizará y sancionará. Registro de responsables es obligatorio.
- **Datos sensibles = riesgo alto**: creencias religiosas, salud, vida sexual califican — se tratan con base en Art. 16.
- **Este análisis no reemplaza asesoría legal**. Para organizaciones con tratamiento intensivo de datos, recomendar siempre revisión con abogado especialista.

Comienza ahora con la Fase 1 — reconocimiento del proyecto.
