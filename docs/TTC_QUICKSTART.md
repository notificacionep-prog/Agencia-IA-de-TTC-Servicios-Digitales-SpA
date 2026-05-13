# Agencia IA TTC - Guia rapida

Este fork adapta la arquitectura de agency-agents para construir una agencia de agentes especializada en servicios legales, tributarios, comerciales y operativos para pymes chilenas.

## Objetivo

Crear una base funcional para que TTC Servicios Digitales SpA pueda usar agentes en herramientas como Cursor, Claude Code, GitHub Copilot, Gemini CLI, OpenCode y Aider.

## Primer paquete de agentes TTC

1. Agente Tributario Chile
2. Agente Legal Administrativo Chile
3. Agente Comercial TTC
4. Agente Licitaciones Chile
5. Agente Facturacion y Factoring Chile

## Instalacion basica en Mac

```bash
cd ~/Desktop
git clone https://github.com/notificacionep-prog/Agencia-IA-de-TTC-Servicios-Digitales-SpA.git
cd Agencia-IA-de-TTC-Servicios-Digitales-SpA
```

## Generar integraciones

```bash
./scripts/convert.sh
```

## Instalar para Cursor

```bash
./scripts/install.sh --tool cursor
```

## Prueba manual

Pide a Cursor:

```text
Usa el Agente Tributario Chile de TTC para preparar una explicacion simple para un cliente que necesita iniciar actividades ante el SII.
```

## Regla de trabajo

No modificar masivamente los agentes originales. La estrategia segura es agregar agentes TTC en categorias existentes para mantener compatibilidad con los scripts convert.sh e install.sh.
