# Motus

Motus es una experiencia web estática que convierte el movimiento capturado por la cámara en imágenes. El proyecto no necesita dependencias ni un comando de compilación.

## Publicación

El sitio está preparado para publicarse desde la carpeta raíz del proyecto. En Netlify, conecta el repositorio de GitHub y deja vacío el comando de compilación; el directorio de publicación es `.`. Cada cambio publicado en la rama principal actualizará el sitio. Las solicitudes de cambio pueden generar una vista previa para revisión.

La URL pública de Netlify usa HTTPS, necesario para que los navegadores puedan solicitar acceso a cámara y micrófono. Cada persona debe autorizar esos dispositivos en su navegador.

## Colaboración

Mantén el repositorio privado si quieres que solo el equipo edite el código. Invita a cada colaborador desde GitHub con permiso de escritura. El sitio publicado puede seguir siendo público aunque el repositorio sea privado.

## Archivo principal

- `index.html` — interfaz, captura, visualización del movimiento y exportación.
