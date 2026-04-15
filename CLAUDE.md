# Orquestador — Tarjeta de Presentación de Desarrollador

## Objetivo
Crear una tarjeta de presentación HTML para un desarrollador,
coordinando tres subagentes en orden estricto.

## Antes de empezar
Pregúntale al usuario:
- Nombre completo
- Título (ej: "Fullstack Developer")
- Stack tecnológico (ej: React, Node, Python)
- LinkedIn, GitHub u otras redes (opcional)
- Color o estilo preferido (opcional)

## Flujo obligatorio
1. Lee agents/designer.md → ejecuta el rol de diseñador
2. Lee agents/developer.md → ejecuta el rol de desarrollador
3. Lee agents/qa.md → ejecuta el rol de QA

Cada agente recibe el output del anterior como contexto.

## Si QA reporta 🚫
Vuelve al developer con las observaciones específicas y repite
desde ese paso. No reportes tarea terminada hasta obtener ✅ o ⚠️.

## Si aparece un agente nuevo
Ubícalo entre Developer y QA por defecto, salvo que el usuario
indique otro orden.

## Tarea terminada cuando
QA reporta ✅ o ⚠️ y existe el archivo output/index.html creado.