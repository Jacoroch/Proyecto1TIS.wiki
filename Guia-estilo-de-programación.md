# Guía de Estilo de Programación - UrbanHub

Esta guía de estilo establece las reglas que deben seguirse para garantizar un código limpio, mantenible y coherente en el proyecto **UrbanHub**. Todos los miembros del equipo deben seguir estas pautas al desarrollar.

## 1. Estructura General del Código

- **PEP8**: Todo el código Python debe seguir las convenciones establecidas por PEP8.
  - Indentación de 4 espacios.
  - Longitud máxima de línea: 79 caracteres.
  - Usa nombres de variables descriptivos y significativos.
  
- **Comentarios**:
  - Usa comentarios para explicar partes complejas del código.
  - Comentar solo donde sea necesario, no abuses de los comentarios obvios.
  - Para comentarios de bloques usa `"""` y para comentarios de línea única usa `#`.

```python
# Ejemplo de comentario de línea
def funcion_ejemplo():
    """
    Este es un ejemplo de función que realiza x acción.
    """
    pass