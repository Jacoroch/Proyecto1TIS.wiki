# Entregable

## 1. Logo del equipo
<img width="830" alt="Captura de pantalla 2024-09-24 a la(s) 11 32 39 p  m" src="https://github.com/user-attachments/assets/00c0c0b0-0f2b-44ea-86b5-9bef54fa8ca7">
### **Logo del Producto**

![WhatsApp Image 2024-09-24 at 18 56 23](https://github.com/user-attachments/assets/752885da-4626-4e10-b60a-35f3cce425c0)


## 2. Modelo Verbal Definitivo

### **Descripción del Proyecto:**
UrbanHub es una innovadora plataforma de ecommerce diseñada para redefinir la experiencia de compra en línea, enfocándose en productos de moda urbana y lujo. La plataforma ofrece una amplia gama de sneakers, fragancias y hoodies de marcas prestigiosas como Nike, Adidas, Chanel, H&M, entre otras. UrbanHub proporciona a los usuarios una experiencia de compra fluida y atractiva, permitiéndoles explorar productos, agregarlos al carrito y completar el proceso de compra con facilidad.

### **Alcance del Proyecto:**
El proyecto busca posicionarse como un referente en el mercado de la moda online, combinando tecnología avanzada y una interfaz intuitiva para ofrecer una experiencia de usuario impecable. UrbanHub no solo se limitará a la venta de productos de moda, sino que también tendrá la capacidad de expandirse a nuevas categorías de productos de lujo en el futuro, ofreciendo a los usuarios recomendaciones personalizadas y una navegación altamente optimizada.

### **Actores Involucrados:**
- **Desarrolladores de software**: Encargados de la creación y mantenimiento de la plataforma, así como la integración de nuevas funcionalidades.
- **Proveedores y marcas**: Marcas de moda y lujo que ofrecen sus productos a través de la plataforma.
- **Usuarios finales**: Compradores en línea interesados en productos exclusivos y de alta calidad.

### **Beneficio de la Propuesta:**
UrbanHub no solo facilitará la compra de productos de lujo de una manera eficiente y sin fricciones, sino que también proporcionará a las marcas un canal de venta exclusivo y dirigido a un público especializado. Los usuarios podrán disfrutar de una plataforma que combina estilo, tecnología y conveniencia, mejorando significativamente su experiencia de compra en línea.

## 3. Diagrama de Clases
<img width="760" alt="Captura de pantalla 2024-09-24 a la(s) 10 15 01 p  m" src="https://github.com/user-attachments/assets/c0788d99-e6d5-40ec-a42f-79f23933f6e4">


### Descripción del Diagrama de Clases

Este diagrama de clases representa los principales componentes del sistema de ecommerce, mostrando las relaciones entre **Customer**, **ShoppingCart**, **Item**, **Order**, y **OrderItem**.


#### Relaciones Principales:
- **Customer** tiene una relación 1:1 con **ShoppingCart** y 1:* con **Order**.
- **ShoppingCart** contiene una lista de **OrderItem**.
- **Order** contiene una lista de **OrderItem** que representa los ítems comprados.
- **OrderItem** conecta a **Item** con las órdenes, almacenando la cantidad y el precio del ítem en el momento de la compra.
- **Customer** puede escribir una **Review** sobre un **Item**.


## 4. Diagrama de Arquitectura MVT

<img width="1033" alt="Captura de pantalla 2024-09-24 a la(s) 8 45 43 p  m" src="https://github.com/user-attachments/assets/2409741e-57dd-421d-8c50-5ca9a9314fa6">

### Descripción del Diagrama MVT en Django

Este diagrama ilustra el flujo de trabajo en una aplicación Django basada en el patrón MVT (Model-View-Template). El flujo comienza cuando el **navegador (Web Browser)** realiza una **solicitud HTTP GET/POST** al servidor Django, y termina cuando el navegador recibe una **respuesta HTML (HTML Response)** generada por una plantilla.

#### Flujo de trabajo:
1. El **navegador (Web Browser)** realiza una solicitud HTTP a través de una URL.
2. La **Vista (View)** recibe la solicitud, gestiona la lógica y puede consultar los **Modelos (Models)** si es necesario obtener o modificar datos.
3. Los **Modelos (Models)** interactúan con la **Base de Datos (sqlite3)** para recuperar o almacenar información.
4. Una vez que la **Vista** tiene todos los datos necesarios, selecciona una **Plantilla (Template)**.
5. La **Plantilla** genera el **HTML** con los datos proporcionados por la **Vista**.
6. Finalmente, la **Vista** envía el **HTML Response** de vuelta al **navegador**, donde el usuario verá el contenido.

#### Roles de los componentes:
- **Models**: Gestionan la interacción con la base de datos y representan la estructura de los datos.
- **Views**: Controlan la lógica de la aplicación y deciden qué plantilla usar para generar la respuesta.
- **Templates**: Son responsables de generar la interfaz de usuario en formato HTML.
- **Base de Datos (sqlite3)**: Almacena y gestiona los datos.

#### Tipos de Solicitudes:
- **HTTP GET**: Para recuperar datos o páginas.
- **HTTP POST**: Para enviar datos al servidor, como los formularios.

#### Respuesta final:
El navegador recibe el **HTML Response** por la plantilla y lo muestra como una página web interactiva para el usuario.

