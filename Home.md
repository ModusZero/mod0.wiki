# 🛸 Mod0: Mind-to-Action IDE

Bienvenido a la documentación técnica de **Mod0**, un IDE agéntico diseñado en **Tauri + Svelte 5 + Rust**. 

## 🗺 Roadmap de Desarrollo
El proyecto se divide en 5 hitos críticos:
* **M1: Code Editor** - Estructura base y motor de edición (Actual).
* **M2: UI Features** - Interfaz de Blueprint y Kanban.
* **M3: AI Bridge** - Conexión agnóstica con LLMs y protocolo MCP.
* **M4: Source Control** - Flujos de trabajo con Git y ramas agénticas.
* **M5: Dogfooding** - Refinado y uso del propio sistema para su mejora.

## 🛠 Arquitectura Técnica
* **Backend:** Rust (Tauri) para gestión de archivos, procesos LSP y seguridad.
* **Frontend:** Svelte 5 (Runes) para una UI reactiva de alto rendimiento.
* **Comunicación:** Bridge JSON-RPC para comandos y eventos asíncronos.

## 🔗 Enlaces Rápidos
- [Guía de Configuración Local](Instalacion)
- [Estándares de Código](Estilos)
- [Protocolo de Comunicación Rust-Svelte](Bridge)