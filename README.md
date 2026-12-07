# SIGA13-IA — Microservicio PLN / Inteligencia Artificial

> **Proyecto:** SIGA13 — Sistema de Información para la Gestión de Taller Mecánico y Venta de Repuestos (**Auto 2013 C.A.**, Barquisimeto, Estado Lara)  
> **Institución:** UPTAEB — PNFI Trayecto III (Proyecto 2027)

## Propósito del Repositorio

Microservicio desacoplado en **Python 3.11+ (FastAPI + scikit-learn)** inspirado en la arquitectura de **Mar-ia (SICGOV)** y adaptado al dominio automotriz:
- Consultas ejecutivas en lenguaje natural (*ej. órdenes activas, repuestos bajo stock mínimo, comparativas bimoneda USD/Bs, historial por placa*).
- Clasificación de intenciones y generación automatizada de reportes sin acoplar lógica ML dentro del núcleo PHP (`siga13-web`).

## Estado Actual

- **Fase 1 (Levantamiento y Diseño):** Repositorio inicializado en estado de planificación (`main` / `dev`). No se inicia codificación hasta validar el Cuadro de Procesos tras la visita al taller.

## Flujo de Ramas del Equipo

Ver [CONTRIBUTING.md](CONTRIBUTING.md):
- Ramas personales: `jorge-dev`, `abraham-dev`, `elioc-dev`.
- Integración por PR aprobado: `<miembro>-dev -> dev -> main`.
