# ia-abierta

Notebook de Colab para chatear con modelos de lenguaje de pesos abiertos, cargados con Transformers y cuantizados a 4 bits para correr en una GPU T4.

## Uso

1. Abre `ia_abierta_colab.ipynb` en Colab (Archivo > Subir notebook).
2. Activa la GPU: Entorno de ejecución > Cambiar tipo > T4 GPU.
3. Ejecuta las celdas en orden. La interfaz de Gradio genera un enlace público temporal.

## Modelo por defecto

`Qwen/Qwen2.5-7B-Instruct` (licencia Apache 2.0). Cambia `MODEL_ID` en la celda de configuración para probar otro.

## Notas

- Los modelos no se pueden dejar precargados dentro del notebook: pesan varios GB y Colab borra los archivos al cerrar la sesión. La primera ejecución descarga el modelo.
- Se usan los modelos tal como se publican. Este proyecto no incluye técnicas para quitar sus filtros de seguridad.
- Para LoRA, carga un adaptador compatible con la misma base (`LORA_PATH`).
