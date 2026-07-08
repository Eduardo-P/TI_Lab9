# Lab 09 - Agentes de Inteligencia Artificial (I)

Tecnologías de Información · 2026-A · Universidad Nacional de San Agustín

Implementación de dos agentes conversacionales básicos usando **Flowise** (Conversational Retrieval QA Chain) con modelos locales vía **Ollama** (`gemma2:9b` + `nomic-embed-text`), aplicando RAG sobre una base de conocimiento en JSON.

## Casos de estudio

### 1. Andes Logistics SAC
Agente de atención al cliente para consultas de seguimiento de pedidos, horarios de entrega por distrito y políticas de devolución.

### 2. SaludPlus Perú
Agente conversacional para consultas de horarios médicos, coberturas de seguros y disponibilidad de especialidades en 25 clínicas, con derivación a personal humano en casos complejos.

## Estructura del repositorio

```
├── andes-logistics/
│   ├── Andes_Logistics_Chatflow.json      # Chatflow de Flowise
│   ├── andes_logistics_kb.json            # Base de conocimiento (35 registros)
│   └── arquitectura_andes_logistics.mermaid
│
├── saludplus/
│   ├── TI_LAB_09_Chatflow_mejorado.json   # Chatflow de Flowise
│   ├── saludplus_kb.json                  # Base de conocimiento (100 registros)
│   ├── arquitectura_chatflow_saludplus.mermaid
│   └── flujo_conversacional_chatflow_saludplus.mermaid
│
└── README.md
```

## Requisitos

- [Flowise](https://github.com/FlowiseAI/Flowise) instalado localmente
- [Ollama](https://ollama.com) con los modelos `gemma2:9b` y `nomic-embed-text` descargados
  ```bash
  ollama pull gemma2:9b
  ollama pull nomic-embed-text
  ```

## Cómo ejecutar

1. Levantar Ollama: `ollama serve`
2. Iniciar Flowise e importar el `Chatflow.json` del caso deseado (**Add New** → **Import**)
3. Abrir el nodo **Json File** y subir el archivo `*_kb.json` correspondiente
4. Guardar el chatflow y probar en la ventana de chat

## Arquitectura

Ambos agentes siguen el patrón: **Percepción** (mensaje del usuario) → **Procesamiento** (LLM + Retrieval QA Chain) → **Memoria** (Buffer Memory + Vector Store) → **Acción** (respuesta o derivación a humano). Diagramas detallados en los archivos `.mermaid` de cada carpeta.