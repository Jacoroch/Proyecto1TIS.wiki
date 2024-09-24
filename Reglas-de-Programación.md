# Reglas de Programación - UrbanHub

En este documento se definen las reglas que deben seguirse al escribir código en el proyecto **UrbanHub**. Estas reglas están categorizadas por controladores (vistas), modelos, plantillas y rutas. Es importante seguir estas reglas para mantener la coherencia y calidad del código en todo el proyecto.

## 1. Reglas para Vistas (Controladores)

- **Uso de vistas basadas en clases (Class-Based Views)**: Siempre que sea posible, se deben usar las vistas genéricas de Django como `ListView`, `DetailView`, `CreateView`, etc., para evitar la duplicación de código.

- **Nombramiento claro de vistas**: Las clases de vistas deben tener nombres descriptivos y seguir el formato **`NombreModeloAccionView`** (ejemplo: `ProductListView` o `ProductCreateView`).

- **Extender de `base.html`**: Toda vista que devuelva un HTML debe asegurarse de que las plantillas extiendan de la plantilla base `base.html`. En caso de que no se extienda se debe justificar el por qué.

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
```
## 2. Reglas para Modelos

- **Nombres de modelos en PascalCase**: Los nombres de los modelos deben seguir la convención `PascalCase`. Ejemplo: `Product`, `Category`.

- **Uso de tipos de campo adecuados**: Selecciona el tipo de campo adecuado para cada atributo. Usa `CharField` para cadenas de texto, `DecimalField` para precios, `DateTimeField` para fechas, etc.

```python
class Product(models.Model):
    name = models.CharField(max_length=255)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    description = models.TextField()
```
- **Creación de relaciones**: Usa `ForeignKey` o `ManyToManyField` según corresponda para definir relaciones entre modelos. Siempre definir correctamente la opción `on_delete` en los campos de tipo clave foránea.

```python
category = models.ForeignKey(Category, on_delete=models.CASCADE)
```

## 3. Reglas para Plantillas

- **Herencia de plantillas**: Todas las plantillas deberían extenderse de `base.html` para garantizar un diseño y estilo coherente en toda la aplicación. En caso de que no se use se debe de justificar.

```html
{% extends 'urbanApp/base.html' %}
```
- **Nombres de bloques estándar**: Usa bloques estándar como `{% block content %}`, `{% block title %}` y `{% block scripts %}` para mantener una estructura uniforme en las plantillas.

```html
{% block title %}Products - UrbanHub{% endblock %}
```

- **Carga de archivos estáticos**: Usa `{% load static %}` en las plantillas para cargar archivos estáticos como CSS, JavaScript o imágenes.

```html
<link rel="stylesheet" href="{% static 'urbanApp/style.css' %}">
```
- **Estructura limpia y lógica mínima**: No se debe incluir lógica compleja en las plantillas. Solo se deben usar las estructuras básicas como `{% if %}`, `{% for %}` y `{% include %}`.

## 4. Reglas para Rutas (URLs)

- **Nombres de rutas descriptivos**: Todas las rutas deben tener un nombre único y descriptivo, siguiendo el formato `nombre_modelo_accion`. Ejemplo: `product-list`, `product-detail`, `product-create`.

```python
urlpatterns = [
    path('products/', ProductListView.as_view(), name='product-list'),
]
```

- **Organización por aplicaciones**: Cada aplicación debe tener su propio archivo `urls.py` donde se definan las rutas de esa sección específica de la aplicación.

- **Uso de `include()` para rutas de aplicaciones**: En el archivo `urls.py` del proyecto principal, usa la función `include()` para delegar la gestión de rutas a las aplicaciones correspondientes.

```python
urlpatterns = [
    path('products/', include('urbanApp.urls')),
]
```
## 5. Manejo de Errores

- **Páginas de error personalizadas**: Implementar páginas de error personalizadas para manejar los errores `404`, `500` y otros códigos de estado.

- **Validaciones en formularios**: Validar correctamente los datos en los formularios de creación o edición de objetos, mostrando mensajes de error apropiados.

## 6. Reglas de Estilo de Código

- **PEP8**: Todo el código Python debe seguir las convenciones de estilo de PEP8, incluyendo:
  - Uso de 4 espacios para la indentación.
  - Líneas de código de hasta 79 caracteres.
  - Nombres de variables y funciones en snake_case.
  - Uso de comentarios donde sea necesario para aclarar el propósito de secciones complejas de código.

```python
# Comentario explicando la funcionalidad de la siguiente sección
def calcular_precio_total(productos):
    total = 0
    for producto in productos:
        total += producto.precio
    return total
```
## 7. Buenas Prácticas Generales

- **DRY (Don’t Repeat Yourself)**: Evita la duplicación de código. Usa herencia de plantillas y vistas genéricas cuando sea posible.

- **ETC (Easy to Change)**: El código debe ser fácil de modificar y extender sin afectar otras partes del sistema.

- **Commit y Pull Requests**: Todos los commits deben ser pequeños y contener mensajes descriptivos. Usa pull requests para revisión de código antes de fusionar a la rama principal.

```bash
git commit -m "Added product creation feature"
```
- **Nombres de Ramas**: Usa un esquema claro para nombrar ramas, por ejemplo:
  - `feature/nombre-descriptivo` para nuevas funcionalidades.
  - `fix/nombre-descriptivo` para correcciones de errores.

```bash
git checkout -b feature/product-listing