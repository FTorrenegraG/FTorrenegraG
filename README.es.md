# Felix A. Torrenegra Gamarra
## Ingeniero Senior de Software | Ruby on Rails y Sistemas de IA · Colombia (Remoto)

**Idioma / Language:** Español (este archivo) | [English](./README.md)  
**Enlaces:** [LinkedIn](https://www.linkedin.com/in/felix-a-t-46b80a123/) | [Ankora (En Producción)](https://ankorafinance.com) | [Formulario de contacto](https://forms.gle/b7iDE7fTMTki6ciy9)  
**CV Web:** [CV (ES)](https://ftorrenegrag.github.io/FTorrenegraG/cv/es/) | [CV (EN)](https://ftorrenegrag.github.io/FTorrenegraG/cv/en/)

---

### Perfil

Ingeniero Senior de Software y Backend (Ruby on Rails) con más de 9 años diseñando, modernizando y escalando sistemas en producción. Tengo experiencia comprobada liderando modernizaciones de Rails legacy sin tiempo de inactividad (cuatro actualizaciones mayores de Ruby/Rails en microservicios de producción), optimizando cargas de alto volumen en PostgreSQL y SQL, y ejerciendo como Tech Lead en la recuperación de un equipo — mentoreando a un desarrollador hacia un rol de Tech Lead. Diseño y opero de forma independiente una plataforma en producción con Rails 8 e IA (Cloudflare Workers AI, apps nativas iOS/Android y CI/CD automatizado).

---

### Experiencia

1. **Ingeniero Senior de Ruby on Rails — Lone Wolf Technologies** · *Ene 2023 – Presente · Remoto*
   - Asumo la propiedad técnica end-to-end, code review y entrega autónoma de funcionalidades en un portafolio de microservicios Rails en producción, actuando como responsable principal y tomador de decisiones de arquitectura en los tres servicios de mayor actividad dentro de un equipo reducido de microservicios.
   - Lideré cuatro actualizaciones mayores de Ruby/Rails en producción (2023–2026), migrando microservicios legacy de Ruby 2.x y Rails 5.x a Ruby 3.x y Rails 7 con migraciones completas de ActiveRecord y cero tiempo de inactividad.
   - Refactoricé rutas de SQL y procesamiento de datos de alto volumen — eliminando consultas N+1 y reemplazando consultas masivas `IN(...)` por joins — reduciendo la carga de base de datos y el consumo de memoria.
   - Construyo y mantengo background jobs con Sidekiq para cargas de eventos y campañas; gestiono CI/CD, monitoreo en Heroku, guardias on-call y estándares de RuboCop en cinco microservicios.
   - *Stack:* Ruby, Ruby on Rails, Sinatra, Elixir, PostgreSQL, SQL, Sidekiq, Redis, Salesforce (Restforce), Heroku.

2. **Tech Lead (Asesoría Part-Time) — Skydropx** · *Jul 2025 – Mar 2026 · Remoto*
   - Lideré una asesoría part-time para un equipo de 5 ingenieros, asumiendo la dirección técnica, ejecución de ingeniería y cadencia Agile/Scrum para recuperar entregas inconsistentes hacia un ritmo predecible.
   - Colaboré con Engineering Managers en diseño de sistemas y decisiones de roadmap, alineando la arquitectura con las prioridades del negocio.
   - Mentoreé a un desarrollador del equipo que posteriormente ascendió a rol de Tech Lead.
   - Introduje flujos de trabajo asistidos por IA para documentación técnica, generación de pruebas unitarias y resolución de RuboCop/Sorbet.
   - *Stack:* Ruby on Rails, PostgreSQL (multi-tenant), ViewComponent, TypeScript, Vite, Docker, Kafka (Karafka), Message Queues, Redis, Sidekiq, Sorbet, AWS, Semaphore CI.

3. **Ingeniero Full-Stack (Ruby on Rails y Vue.js) — BairesDev** · *Oct 2021 – Oct 2022 · Remoto*
   - Lideré la entrega end-to-end desde requisitos del PO hasta lanzamiento para una plataforma de seguros de vida que vendió sus primeras pólizas durante mi gestión, incluyendo integraciones con proveedores externos.
   - *Stack:* Ruby on Rails, Vue 3, Tailwind CSS, RSpec, Capybara, FactoryBot, Sidekiq, Redis, ActiveAdmin, Storybook.

4. **Ingeniero Full-Stack (Mid-Level) — Teravision Technologies** · *May 2021 – Oct 2021 · Remoto*
   - Modernicé la plataforma legacy en Ruby on Rails ARC de Versapay, mejorando su confiabilidad y mantenibilidad.
   - *Stack:* Ruby on Rails, RSpec, Docker, JavaScript.

5. **Ingeniero Backend (Mid-Level, Ruby on Rails) — TEAM International** · *Sep 2020 – May 2021 · Remoto*
   - Fui responsable del desarrollo backend de IndigoAg, optimizando APIs en producción e integrando AWS, Docker y CircleCI en los pipelines de despliegue.
   - *Stack:* Ruby on Rails, PostgreSQL, AWS, Docker, CircleCI.

6. **Desarrollador Backend — Koombea** · *Jun 2018 – Sep 2020 · Barranquilla, Colombia*
   - Diseñé y entregué backends en Rails para múltiples clientes, destacando el e-commerce de una mueblería líder en Colombia con operación en las principales ciudades del país.
   - *Stack:* Ruby on Rails, Sidekiq, Pundit, JWT, Devise, AASM, Shopify, ActionCable.

7. **Experiencia Anterior y Asesoría** · *Ene 2015 – Dic 2022 · Remoto y Colombia*
   - **Líder de Desarrollo Web y Asesor Técnico Externo — Secretaría de Cultura, Patrimonio y Turismo de Barranquilla** (*Ene 2017 – Jun 2018 Tiempo Completo; Jul 2018 – Dic 2022 Contratista Externo vía fundaciones aliadas*): Construí y mantuve una plataforma administrativa y educativa en Rails (~150.000 usuarios desde 2017) y un portal de becas culturales; como asesor, contraté y mentoreé a un ingeniero in situ mientras lideraba el levantamiento de requerimientos técnicos y la revisión de lanzamientos.
   - **Desarrollador Web — Universidad del Norte y Freelance** (*Ene 2015 – Dic 2016*): Desarrollé aplicaciones web educativas en Rails para docentes universitarios.

---

### Proyectos

**Ankora — Finanzas Personales e Ingesta con IA ([ankorafinance.com](https://ankorafinance.com))** · *En Producción · 2026 – Presente*  
*Plataforma Multi-Tenant de autoría propia · Web/PWA, iOS y Android*

- Diseñé y opero en producción una plataforma multi-tenant en Rails 8.1 / Ruby 4.0 (preview interactivo en landing y beta privada) en 4 superficies desplegables (Web/PWA, Cloudflare Worker, iOS en App Store y APK firmado en Android), aplicando PostgreSQL Row-Level Security forzado en **35+ tablas**, **70+ columnas cifradas con AES-256-GCM** (HKDF-SHA256), digests HMAC con clave, OAuth 2.0 / WebAuthn Passkeys / MFA (TOTP), revocación/revinculación por dispositivo y rate limiting.
- Construí un pipeline resiliente de ingesta de 5 canales con soporte para **10+ emisores financieros y billeteras** (push nativo iOS/Android, atajos de iOS, Gmail, Telegram y extractos PDF) con un **presupuesto determinista L1 de 50 ms** y **Cloudflare Workers** como frontera de seguridad en el borde (peticiones firmadas HMAC, nonces anti-replay en KV y rotación de credenciales en dos fases sin downtime).
- Implementé extracción multimodal con LLMs y reconocimiento adaptativo de patrones multibancarios en **Cloudflare Workers AI** (Whisper speech-to-text, Llama Vision OCR y extracción JSON estructurada) con anonimización fail-closed de PII antes de inferencia, detección determinista de conflictos de emisor, deduplicación entre canales y colas human-in-the-loop.
- Respaldé la operación en producción con **más de 7.500 pruebas automatizadas** en el monorepo (Minitest en Rails, Cloudflare Worker, iOS y Android), monitoreo en Sentry, Architecture Decision Records (ADRs), pruebas de sistema móviles con Chrome DevTools Protocol (CDP), compuertas automáticas de privacidad/clasificación en CI y runners propios de CI/CD con despliegues web continuos y lanzamientos móviles automatizados (App Store y APK firmado).
- *Stack:* Ruby 4.0, Rails 8.1, PostgreSQL (RLS), Solid Queue, Hotwire, Tailwind CSS v4, Cloudflare Workers y Workers AI, R2, Heroku, Sentry, Minitest, GitHub Actions, REST `/api/v1`.

---

### Tecnologías Principales

- **Backend y Datos:** Ruby, Ruby on Rails, Sinatra, Elixir, PostgreSQL (RLS, optimización SQL), Sidekiq, Solid Queue, Background Jobs, Redis, Kafka (Karafka), Message Queues, APIs REST, Sorbet, Salesforce (Restforce).
- **IA y Automatización:** Cloudflare Workers AI, extracción estructurada con LLMs, Whisper speech-to-text, Vision OCR, PII redaction, guardrails deterministas, flujos human-in-the-loop, flujos multiagente asistidos por IA (Claude Code, Gemini / Antigravity), sincronización de contexto agnóstica y revisión cruzada entre modelos.
- **Frontend y Móvil:** Hotwire (Turbo/Stimulus), ViewComponent, TypeScript, Vue.js, Tailwind CSS, integración API iOS/Android.
- **Infraestructura, Seguridad y Calidad:** Docker, AWS, Heroku, Cloudflare Workers/R2, GitHub Actions, Semaphore CI, Compuertas Automáticas de Privacidad/Calidad en CI, Sentry, RSpec, Minitest, Capybara, FactoryBot, RuboCop, Brakeman, OAuth 2.0, MFA, WebAuthn/TOTP, Rate Limiting, Code Review, Agile/Scrum, Jira.

---

### Educación e Idiomas

- **Ingeniería de Sistemas** — Universidad del Norte, Barranquilla, Colombia (*2012 – 2016*)
- **Idiomas:** Español (Nativo) · Inglés (Profesional / Uso laboral diario)
