# Informe Técnico - Caracterización del Modelo (AA1)

| Dato | Cómo obtenerlo | Valor |
| :--- | :--- | :--- |
| Perfil de hardware | Sección 2 de la guía | Perfil B (8 GB RAM equipo / 4 GB WSL2) |
| RAM total del equipo | `free -h` / Windows | 8 GB total (3.8 GiB en WSL2) |
| Modelo y etiqueta | `ollama list` | qwen2.5:0.5b |
| Tamaño en disco | `ollama list` | ~397 MB |
| Latencia de 5 ejecuciones (ms) | `time curl` cinco veces | Anotar tiempos de las 5 ejecuciones |
| Latencia promedio | Promedio de las cinco | Calcular promedio |
| RAM usada durante la inferencia | `free -h` mientras responde | Anotar uso observado |
| Calidad percibida (1 a 5) | Criterio + justificación | Ej. 4/5: responde rápido y claro en tareas simples |
