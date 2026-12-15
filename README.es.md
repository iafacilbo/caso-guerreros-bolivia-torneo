🇺🇸 [English](README.md) | 🇪🇸 Español

# Caso Guerreros Bolivia: plataforma para torneos de artes marciales

> *EN: Case study — tournament management platform for a Bolivian grappling/BJJ event: athlete registration with payment receipts, weigh-in, dynamic brackets, mat schedule, live results, admin panel and an event assistant (Next.js 14, Tailwind, Supabase Auth/RLS/Storage, Netlify).*

**Plataforma web para organizar el torneo Guerreros Bolivia (Gi · NoGi · Grappling): inscripciones con comprobante de pago, pesaje, llaves dinámicas, cronograma por áreas de combate, resultados en vivo, panel de administración y asistente del evento.**

![Next.js 14](https://img.shields.io/badge/Next.js%2014-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)

> **Nota:** proyecto desarrollado para la organización del evento. Este repositorio documenta el caso sin código fuente ni datos personales de atletas.

![Logo del evento](docs/imagenes/logo.png)

---

## Problema

Los torneos locales se organizaban con formularios sueltos, planillas y grupos de WhatsApp: inscripciones y pagos difíciles de verificar, llaves armadas a mano que se rompían cuando un atleta no daba el peso, y horarios que nadie conocía con certeza el día del evento.

## Solución

- **Registro de atletas** en tres pasos (datos personales, datos técnicos por disciplina/categoría/peso, comprobante de pago) con cuenta propia y perfil móvil.
- **Aprobación de inscripciones** por el comité desde el panel `/admin`, con roles de administrador.
- **Llaves (brackets) dinámicas** que se regeneran a medida que entran atletas; generación de llaves oficiales antes del pesaje.
- **Pesaje** con eliminación de atletas fuera de tolerancia y **propagación automática** en las llaves.
- **Cronograma con horas por área de combate** y **registro de resultados en vivo**.
- **Asistente del evento** para responder dudas frecuentes de atletas y público.
- Guías operativas para el comité (flujo del día del torneo, soporte, respaldo y límites del plan gratuito).

## Arquitectura

```mermaid
flowchart LR
    AT["Atleta (móvil)"] --> WEB["Next.js 14 + Tailwind<br/>(Netlify)"]
    PUB["Público"] --> WEB
    ADM["Comité / admin"] --> WEB
    WEB --> AUTH["Supabase Auth<br/>roles"]
    WEB --> DB[("Postgres + RLS<br/>atletas · llaves · combates")]
    WEB --> ST["Supabase Storage<br/>fotos y comprobantes privados"]
    DB --> BR["Llaves dinámicas<br/>pesaje → propagación"]
    BR --> CR["Cronograma por área<br/>resultados en vivo"]
```

## Capturas

Sede del evento (imagen general, sin datos personales):

![Sede del torneo](docs/imagenes/sede.jpg)

*Las capturas de la app con listas de atletas no se publican porque contienen datos personales.*

## Resultados

- **Primera edición: 110 atletas registrados y 166 combates** gestionados con la plataforma.
- Segunda edición en preparación con la misma plataforma.

## Mi rol

Diseño y desarrollo completo de la plataforma, modelo de datos y reglas de seguridad en Supabase, despliegue y guías operativas para el comité (a través de IA FACIL BOLIVIA).

## Stack

Next.js 14 · React 18 · TypeScript · Tailwind CSS · Supabase (Auth, Postgres con RLS, Storage, RPC) · Netlify

## Derechos

© 2026 Ivan Fabricio Pedraza Araujo. **Todos los derechos reservados.** Este repositorio es un caso de estudio documental: no contiene código fuente, credenciales ni datos del cliente.
