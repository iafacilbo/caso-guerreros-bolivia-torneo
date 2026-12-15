🇺🇸 English | 🇪🇸 [Español](README.es.md)

# Guerreros Bolivia Case Study: Martial Arts Tournament Platform

> Case study — tournament management platform for a Bolivian grappling/BJJ event: athlete registration with payment receipts, weigh-in, dynamic brackets, mat schedule, live results, admin panel and an event assistant (Next.js 14, Tailwind, Supabase Auth/RLS/Storage, Netlify).

**A web platform to run the Guerreros Bolivia tournament (Gi · NoGi · Grappling): registration with payment receipt, weigh-in, dynamic brackets, schedule per combat area, live results, an admin panel and an event assistant.**

![Next.js 14](https://img.shields.io/badge/Next.js%2014-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)

> **Note:** project developed for the event's organization. This repository documents the case without source code or athletes' personal data.

![Event logo](docs/imagenes/logo.png)

---

## Problem

Local tournaments were organized with loose forms, spreadsheets and WhatsApp groups: registrations and payments that were hard to verify, hand-built brackets that broke when an athlete missed weight, and schedules that nobody knew for certain on the day of the event.

## Solution

- **Athlete registration** in three steps (personal data, technical data by discipline/category/weight, payment receipt) with their own account and a mobile profile.
- **Registration approval** by the committee from the `/admin` panel, with administrator roles.
- **Dynamic brackets** that regenerate as athletes join; generation of official brackets before weigh-in.
- **Weigh-in** with removal of athletes outside tolerance and **automatic propagation** through the brackets.
- **Schedule with times per combat area** and **live results recording**.
- **Event assistant** to answer frequent questions from athletes and the public.
- Operating guides for the committee (tournament-day flow, support, backup and free-plan limits).

## Architecture

```mermaid
flowchart LR
    AT["Athlete (mobile)"] --> WEB["Next.js 14 + Tailwind<br/>(Netlify)"]
    PUB["Public"] --> WEB
    ADM["Committee / admin"] --> WEB
    WEB --> AUTH["Supabase Auth<br/>roles"]
    WEB --> DB[("Postgres + RLS<br/>athletes · brackets · matches")]
    WEB --> ST["Supabase Storage<br/>private photos and receipts"]
    DB --> BR["Dynamic brackets<br/>weigh-in → propagation"]
    BR --> CR["Schedule per area<br/>live results"]
```

## Screenshots

Event venue (general image, no personal data):

![Tournament venue](docs/imagenes/sede.jpg)

*App screenshots with athlete lists are not published because they contain personal data.*

## Results

- **First edition: 110 registered athletes and 166 matches** managed with the platform.
- Second edition in preparation on the same platform.

## My role

Complete design and development of the platform, data model and security rules in Supabase, deployment and operating guides for the committee (through IA FACIL BOLIVIA).

## Stack

Next.js 14 · React 18 · TypeScript · Tailwind CSS · Supabase (Auth, Postgres with RLS, Storage, RPC) · Netlify

## Rights

© 2026 Ivan Fabricio Pedraza Araujo. **All rights reserved.** This repository is a documentary case study: it contains no source code, credentials or client data.
