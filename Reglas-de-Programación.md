# Reglas de Programación - UrbanHub

En este documento se definen las reglas que deben seguirse al escribir código en el proyecto **UrbanHub**. Estas reglas están categorizadas por controladores (vistas), modelos, plantillas y rutas. Es importante seguir estas reglas para mantener la coherencia y calidad del código en todo el proyecto.

## 1. Reglas para Vistas (Controladores)

- **Uso de vistas basadas en clases (Class-Based Views)**: Siempre que sea posible, se deben usar las vistas genéricas de Django como `ListView`, `DetailView`, `CreateView`, etc., para evitar la duplicación de código.

- **Nombramiento claro de vistas**: Las clases de vistas deben tener nombres descriptivos y seguir el formato **`NombreModeloAccionView`** (ejemplo: `ProductListView` o `ProductCreateView`).

- **Extender de `base.html`**: Toda vista que devuelva un HTML debe asegurarse de que las plantillas extiendan de la plantilla base `base.html`.

- **Método `get_context_data`**: En las vistas basadas en clases, usa el método `get_context_data` para pasar datos adicionales al contexto de las plantillas.

```python
def get_context_data(self, **kwargs):
    context = super().get_context_data(**kwargs)
    context['title'] = 'Products - UrbanHub'
    return context
```
- **Uso de `get_object_or_404`**: Siempre que sea necesario obtener un objeto de la base de datos en una vista, usa `get_object_or_404` para manejar correctamente las excepciones de objetos no encontrados.

```python
product = get_object_or_404(Product, pk=product_id)