# Informe técnico — Caracterización inicial del modelo local (AA1)

| Dato | Cómo obtenerlo | Valor |
| :--- | :--- | :--- |
| Perfil de hardware | Sección 2 / Anexo A de la guía | Perfil C (4 GB de RAM en WSL2, ~3.8 GiB disponibles) |
| RAM total del equipo | `free -h` | ~4.0 GiB asignados en WSL2 (~3.8 GiB disponibles) |
| Modelo y etiqueta | `ollama list` | `qwen2.5:0.5b` |
| Tamaño en disco | `ollama list` | 397 MB |
| Latencia de 5 ejecuciones (ms) | `time curl` cinco veces | 227 ms, 144 ms, 141 ms, 920 ms, 348 ms |
| Latencia promedio | Promedio de las cinco | 356 ms (~0.36 s) |
| RAM usada durante la inferencia | `free -h` mientras responde | ~553 MiB usados en la medición de diagnóstico |
| Calidad percibida (1 a 5) | Criterio y justificación | 4/5: responde rápido y cumple tareas cortas simples, aunque en prompts más complejos o fuera de clasificación puede ser limitado por su tamaño pequeño. |
