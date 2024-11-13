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
**Método**: `test_product_detail_view`

```python
def test_product_detail_view(self):
    self.client.force_login(self.user)
    url = reverse('product-detail', args=[self.product.id])
    response = self.client.get(url)
    self.assertEqual(response.status_code, 200)
'''

### Ejecución de las Pruebas
Para ejecutar las pruebas, utiliza el siguiente comando en la terminal:
```bash
python manage.py test
```
Django ejecutará todas las pruebas en el proyecto y mostrará los resultados en la terminal. Las pruebas unitarias en este proyecto ayudan a garantizar la integridad y el correcto funcionamiento de las funcionalidades principales, como la creación de productos y el acceso a sus detalles.

### Resultados
Al ejecutar las pruebas unitarias, se obtuvieron los siguientes resultados:

Ambas pruebas (`test_product_creation` y `test_product_detail_view`) pasaron satisfactoriamente sin errores.
El código de estado devuelto en la vista de detalles del producto fue 200, indicando que la página es accesible y está protegida correctamente por autenticación.
La prueba de creación de producto verificó que los datos del producto coincidan con los valores esperados en la base de datos.
Estos resultados confirman que las funcionalidades principales están operando según lo esperado.
