# blistartunivers

[![BLIST Version](https://img.shields.io/badge/BLIST-v12.1%20'Nexus'-purple)]()
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Android-green)]()
[![License](https://img.shields.io/badge/License-MIT-blue)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

**Blog personal y portal del ecosistema BLIST** — Herramientas de automatización, IA local y desarrollo móvil en Termux/Android.

---

## ¿Qué es BLIST?
BLIST es un ecosistema de agentes y utilidades que corren nativamente en **Termux (Android)**, diseñados para:
- **Automatización inteligente** de tareas repetitivas
- **IA local** sin depender de la nube (modelos ligeros, embeddings, RAG)
- **Gestión de recursos** (RAM, batería, procesos) en dispositivos móviles
- **Desarrollo asistido** con agentes especializados (código, seguridad, análisis)

## 📦 Componentes del ecosistema
| Repo | Descripción | Stack |
|------|-------------|-------|
| [`motor-imaginacion`](https://github.com/blistartunivers-afk/motor-imaginacion) | Generador CPPN/NEAT, paletas, parallax 3D, WASM | TypeScript, Python |
| [`agentes`](https://github.com/blistartunivers-afk/agentes) | 6+ agentes especializados (Kaizen, Oracle, Learning, CyberSentinel, Compressor, InfoSync) | Python |
| `blist-core` | Núcleo v12.1, loop autónomo, memoria episódica/vectorial, SARA | Python |

## 🚀 Inicio rápido
```bash
# En Termux
pkg install git python nodejs
cd ~ && git clone https://github.com/blistartunivers-afk/blistartunivers
cd blistartunivers
python -m pip install -r requirements.txt
python blist/core/blistv12.py
```

## 📊 Métricas del sistema (v12.1 'Nexus')
- **RAM base:** ~380 MB
- **Modelos locales:** qwen2.5-coder:0.5b, all-MiniLM-L6-v2
- **Latencia SARA (offline):** < 800 ms
- **Uptime objetivo:** 72h+ sin reinicio
- **Arquitectura:** Modular, asíncrona, RAM-aware (SIGSTOP/SIGCONT)

## Estado actual
- **Versión:** BLIST v12.1 'Nexus' (sept 2026)
- **Plataforma:** Termux / Android 12+
- **Licencia:** MIT

## Enlaces útiles
- 🎨 [Motor de Imaginación (demo)](https://blistartunivers-afk.github.io/motor-imaginacion/)
- 🤖 [Repositorio de agentes](https://github.com/blistartunivers-afk/agentes)
- 📖 Documentación técnica → *próximamente en `/docs`*

---
> Desarrollado por **EstivenBArt** · Activo desde **2026-05-20**