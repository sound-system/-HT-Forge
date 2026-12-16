<img width="1536" height="1024" alt="Designer" src="https://github.com/user-attachments/assets/31b3fd97-ad42-44d3-8abf-8f0f69011b18" />
<img width="1862" height="912" alt="11" src="https://github.com/user-attachments/assets/78244a35-a89b-429b-a8e3-87c6155df27f" />
<img width="1867" height="911" alt="10" src="https://github.com/user-attachments/assets/6cd7443c-49c2-41a8-9ddd-991282fd06ec" />
<img width="1862" height="915" alt="9" src="https://github.com/user-attachments/assets/d5673b72-fcdd-4b1b-9c5f-fdffb51e4c07" />
<img width="1867" height="912" alt="8" src="https://github.com/user-attachments/assets/edf2f60d-349e-466a-8bee-72c7aeb5f262" />
<img width="1867" height="916" alt="7" src="https://github.com/user-attachments/assets/0dd40e56-e4c2-4467-aee5-bcfc2706342a" />
<img width="1867" height="910" alt="6" src="https://github.com/user-attachments/assets/b2a873bd-a5b4-4316-b710-c1aad90cf886" />
<img width="1867" height="912" alt="5" src="https://github.com/user-attachments/assets/4a3130d3-d269-4a97-b615-f2f5aa7013b8" />
<img width="1867" height="912" alt="4" src="https://github.com/user-attachments/assets/def24b70-7982-4110-b337-7a0988a33c68" />
<img width="1862" height="905" alt="3" src="https://github.com/user-attachments/assets/6eccb1a5-93a9-48a1-987c-39b1cb5962c2" />
<img width="1866" height="912" alt="2" src="https://github.com/user-attachments/assets/efa2c2e0-7d95-487e-87bf-896dc4c0f201" />
<img width="1867" height="911" alt="1" src="https://github.com/user-attachments/assets/b6beaf24-cd75-43d8-ac40-8402823ac6ed" />

# HT Forge 2.3.3

## Plataforma profesional de pentesting automatizado

HT Forge es una plataforma modular de ciberseguridad ofensiva y defensa
aplicada, desarrollada en español. Integra reconocimiento, análisis,
explotación validada, gestión de evidencia y generación de informes en una
sola instalación, con interfaz gráfica y CLI.

> **Uso autorizado únicamente.** HT Forge está pensado para activos propios,
> engagement con contrato y programas de bug bounty con permiso explícito.

🌐 English version: [README.en.md](README.en.md) ·
Registro de cambios: [CHANGELOG.md](CHANGELOG.md)

---

## Novedades 2.3.3

### Matriz de cobertura OWASP Top 10:2025

Los informes incluyen una matriz derivada de los módulos realmente ejecutados,
con estados honestos: **PROBADO**, **PARCIAL**, **NO EJECUTADO** y
**NO TESTEABLE**. La categoría A09 (fallos de logging y alertado) se marca
explícitamente como no testeable desde una evaluación externa: nunca se
presenta como superada sin evidencia.

La matriz aparece en JSON, HTML, Markdown y en el PDF con formato Hacking Team.

### Verificación de fixes

Cada hallazgo dispone de la acción **Verificar fix**. HT Forge repite la
evidencia registrada y guarda el resultado en el propio hallazgo:

- **CERRADO**: la firma de evidencia ya no aparece.
- **SIGUE_ABIERTO**: la firma vuelve a aparecer, así que el exploit sigue vivo.
- **INCONCLUSIVO**: no hay firma, URL verificable o la petición no se pudo
  completar. Nunca se afirma un arreglo sin prueba.

El resultado queda trazado con fecha, firma buscada, código de respuesta y
extracto de la respuesta real.

### BOLA multi-tenant

Nuevo detector de broken object level authorization con dos tokens de tenants
distintos. La prueba pasa a **VERIFIED** solo cuando la respuesta obtenida con
el token del tenant A contiene la marca exclusiva del tenant B. Sin esa marca,
el hallazgo queda como **CANDIDATE** y requiere confirmación.

Está disponible desde el Workbench y como módulo `api_bola` dentro de un
escaneo, para modelos de autorización multi-tenant y APIs con identificadores
de objeto.

Detalles técnicos en [docs/RELEASE_NOTES_2.3.3.md](docs/RELEASE_NOTES_2.3.3.md).

---

## Qué incluye

- Motor nativo Forge con fases de reconocimiento, enumeración y análisis.
- Crawler, fingerprinting tecnológico y descubrimiento de superficie.
- Detectores de SQLi, XSS, SSRF, SSTI, XXE, LFI, path traversal, RCE,
  cabeceras de seguridad, CSRF, CORS, secretos y configuración expuesta.
- APIs REST/GraphQL y WebSocket testing, con importación de OpenAPI/Swagger.
- Workbench con Repeater, historial, comparación de respuestas y fuzzing
  controlado.
- MCP en vivo: descubre servidores instalados en el sistema, permite
  seleccionarlos y ejecutar sus herramientas desde la GUI con registro en
  tiempo real.
- OSINT interactivo: rastro público de dominios, URLs, emails y usuarios
  (DNS, Certificate Transparency, RDAP, TLS, huella HTTP, robots.txt y
  Wayback) con grafo de relaciones clicable, verificación de datos añadidos
  contra la evidencia y brief opcional con IA local (Ollama).
- Detectores reforzados de inyección de comandos (canario benigno evaluado en
  parámetros GET y campos almacenados) y de SSTI multi-motor reflejado y
  almacenado (Jinja/Twig, EJS/ERB, Pug, Velocity, Thymeleaf…).
- MCP propio ampliado: análisis de cadenas de ataque sobre sesiones
  (estados Observed/Confirmed/Inferred/Not tested con prerrequisitos),
  búsqueda en el pack local recon-skills y recolección OSINT como herramientas.
- Pipeline de Evidencia con puntuación ponderada, estados de verificación y
  cola de revisión humana.
- HT Forge AI Core local con Ollama/Hermes, análisis de hallazgos y playbooks
  de explotación consultivos.
- Grafo de Superficie de Ataque interactivo con selección de nodo y análisis
  por IA.
- Matriz OWASP Top 10:2025 y verificación de fixes.
- Informes en JSON, HTML, PDF, CSV, Markdown, XML, TXT, SARIF 2.1.0, STIX y
  paquete de evidencias.
- Dashboard Infographic Fixed v3 y tema claro/oscuro.
- Token de API por arranque, validación de Host/Origin y manifiesto de
  integridad.
- Licencias gestionadas localmente.

---

## Ediciones

| Edición | Alcance |
|---|---|
| **Estándar** | Motor, detectores, informes y AI Core local. |
| **PRO** | Capacidades ampliadas según licencia. |
| **PREMIUM** | Conjunto completo de módulos y Workbench. |

Una sola instalación, una sola base de código. La edición activa se resuelve
desde la licencia local.

---

## Arranque en Linux

```bash
chmod +x launch.sh
./launch.sh
```

Por defecto la GUI queda disponible en `http://127.0.0.1:9090`.

## Arranque en Windows

El paquete incluye `build_tools\build_windows_exe.ps1` para generar el PE
nativo y, si está instalado Inno Setup 6, el instalador. No se incluye un
`.exe` precompilado ni una licencia activada.

## Contenedores

```bash
docker compose up --build
```

## CLI

```bash
htforge --version
htforge scan -t https://objetivo-autorizado.example -f sarif --fail-on high
htforge license --status
```

El escaneo por CLI admite selección de perfiles, formato de informe y umbral
de severidad para pipelines CI.

---

## Informes

Los informes se guardan en `Documentos/HTForge` en Windows y en
`~/.htforge/reports` en Linux/macOS. Incluyen resumen ejecutivo, superficie
observada, matriz de cobertura, hallazgos priorizados, evidencia, impacto y
remediación, con la marca editorial de Hacking Team.

SARIF 2.1.0 puede subirse a GitHub Code Scanning u otros agregadores.

---

## Gráficos

HT Forge incluye un generador de gráficos con [chartli](https://github.com/ahmadawais/chartli)
(Apache-2.0). La página `/charts` permite pegar datos, elegir tipo
(`svg`, `spark`, `bars`, `columns`, `ascii`, `unicode`, `braille`, `heatmap`) y
generar la salida en el navegador; también se puede partir del ID de una
sesión para obtener los gráficos de hallazgos por módulo y por severidad.

En CLI: `htforge charts --values "5 2 1 3" --labels web,api,db,proxy -t svg -o grafico.svg`.
Requiere `npm install -g chartli@1.0.0` (o `CHARTLI_BIN`). Detalle en
[`docs/CHARTS.md`](docs/CHARTS.md).

---

## Seguridad del producto

- Token de API aleatorio por arranque, enviado en `X-HTForge-Token` (o
  `?token=` en descargas). Sin token, la API responde 403.
- Validación de `Host` y `Origin`; sin CORS wildcard.
- Límite de cuerpo y timeouts en el servidor local.
- ScopeGuard opt-in en `config/settings.json` o `HTFORGE_ENFORCE_SCOPE=1`.
- Manifiesto SHA-256 en `security/manifest.json` para verificar integridad.
- El paquete no incluye licencias activadas, credenciales de usuario ni
  historial de sesiones.
- Actualizador informativo: avisa de nuevas versiones, nunca descarga ni
  ejecuta código automáticamente.

---

## Autor y licencia

Creada por **Juan Antonio** para la comunidad hispanohablante de hacking y
ciberseguridad. Licencia MIT. Atribuciones de metodología de terceros en
[docs/THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md).

Soporte y novedades: https://hackingteamoficcial.uk

🚀 Si te mola la ciberseguridad y quieres subir de nivel rodeado de gente que está en lo mismo que tú… este es tu sitio.

🌐 Página Web:
https://www.hackingteamoficcial.uk/

💻 GitHub:
https://github.com/HackingTeamOficial

📲 Telegram:
https://t.me/PlantillasNucleiHackingTeam
https://t.me/HackingTeamGrupoOfficial
https://t.me/+0hHSaKO7eI9mNWY8 (Difusión)
https://t.me/+llcmNGzz6JIyMmI0 (Biblioteca)
https://t.me/TermuxHackingTeam

🐦 X (Twitter):
@HackingTeam77

🦋 Bluesky:
https://bsky.app/profile/hackingteam.bsky.social

💬 Discord:
https://discord.gg/V4nPFbQX

📘 Facebook:
https://www.facebook.com/groups/hackingteam2022/?ref=share
https://www.facebook.com/groups/HackingTeamCyber/?ref=share

🎥 YouTube:
https://www.youtube.com/@HackingTeamOficial/videos

🎵 TikTok:
https://www.tiktok.com/@hackingteamprohackers
https://www.tiktok.com/@hacking.kdea?_t=ZS-8vTtlaQrDTL&_r=1
