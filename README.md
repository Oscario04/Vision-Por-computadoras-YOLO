# Conteo de objetos en tiempo real con YOLO 👁️

Detecta y cuenta objetos que cruzan una línea en el video del celular, en tiempo real, y graba el resultado.
Sirve, por ejemplo, para contar personas en una entrada, autos en una calle o productos en una banda.

![Detección con YOLO](deteccion.jpg)

## Qué hace

- **Recibe el video del celular por Wi-Fi** con la app IP Webcam, sin cables ni cámaras especiales.
- **Detecta objetos con YOLO** (modelo `yolo26n`, ligero y rápido) usando Ultralytics.
- **Cuenta entradas y salidas** cuando un objeto cruza una línea virtual, que puede ser horizontal o vertical. También da el conteo por tipo de objeto.
- **Graba dos videos:** uno con las detecciones y el contador dibujados, y otro original para comparar.
- **Muestra los FPS en consola** para ajustar el rendimiento.

## Resultados

| Archivo | Qué muestra |
|---|---|
| `conteo_*.mp4` | Video con cajas de detección, línea de conteo y contador IN/OUT |
| `raw_*.mp4` | El mismo video sin anotar |
| `snapshot.jpg` / `deteccion.jpg` | Una captura del video y la misma captura con sus detecciones |

## Cómo usarlo

```bash
pip install ultralytics opencv-python
```

1. Instala **IP Webcam** en tu celular Android, inicia el servidor y anota la IP que muestra.
2. En `conteo_celular.py`, cambia `IP` por la de tu celular. Si quieres, ajusta:
   - `OBJETOS`: deja `[]` para contar todo, o escribe por ejemplo `["person", "car"]`.
   - `LINEA`: `"horizontal"` o `"vertical"`.
3. Prueba que la conexión funcione con una sola captura:
   ```bash
   python probar_deteccion.py
   ```
4. Corre el conteo en vivo y presiona `q` para terminar:
   ```bash
   python conteo_celular.py
   ```

## Tecnologías

`Python` · `YOLO (Ultralytics)` · `OpenCV` · `ObjectCounter`

## Siguientes pasos

- Filtrar por zonas (polígonos) en lugar de una sola línea.
- Guardar los conteos en una base de datos y mostrarlos en un panel.
- Exportar el modelo a ONNX para correrlo en equipos más modestos.

---

Hecho por [Oscar Guzmán](https://github.com/Oscario04) · ¿Necesitas algo parecido para tu negocio? [Escríbeme por LinkedIn](https://www.linkedin.com/in/oscar-guzman-496329280).
