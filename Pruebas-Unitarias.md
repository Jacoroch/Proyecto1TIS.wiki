# Pruebas Unitarias en Django

En este proyecto, hemos implementado dos pruebas unitarias para garantizar que las funcionalidades clave de la aplicación funcionen correctamente. Estas pruebas verifican la creación de productos y el acceso a la vista de detalles de cada producto.

## Descripción de las Pruebas

### 1. Prueba de Creación de Producto

Esta prueba verifica que un producto se pueda crear correctamente en la base de datos con los valores esperados. Se crea un producto con un nombre, precio y descripción, y luego la prueba verifica que estos datos se hayan guardado correctamente.

**Método**: `test_product_creation`

```python
def test_product_creation(self):
    product = Product.objects.get(name="Producto de Prueba")
    self.assertEqual(product.price, 100.00)
    self.assertEqual(product.description, "Descripción del producto de prueba")
```
### 2. Prueba de Vista de Detalles del Producto
Esta prueba verifica que la vista de detalles de un producto responda con un código de estado 200 (OK) cuando se accede a ella. Dado que esta vista requiere autenticación, la prueba utiliza el método `force_login` para autenticar al usuario de prueba antes de realizar la solicitud.