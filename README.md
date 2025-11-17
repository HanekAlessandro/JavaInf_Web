# JavaInfo - Página Web Informativa sobre Java

Una página web completa y responsiva que proporciona información detallada sobre el lenguaje de programación Java, incluyendo conceptos fundamentales, métodos de ordenamiento y búsqueda, y mejores prácticas.

## Características

### Funcionalidades Principales
- **Información Completa sobre Java**: Conceptos, importancia, bibliotecas, métodos, ciclos
- **Algoritmos de Ordenamiento**: Burbuja, Selección, Inserción, Mergesort, Quicksort, Heapsort, Shellsort
- **Métodos de Búsqueda**: Búsqueda Binaria y Lineal
- **Diseño Responsivo**: Adaptable a dispositivos móviles y tablets
- **Navegación Intuitiva**: Menú desplegable y sistema de pestañas
- **Ejemplos de Código**: Implementaciones en Java para cada algoritmo

### Tecnologías Utilizadas
- **HTML5**: Estructura semántica y accesible
- **CSS3**: Diseño moderno con Grid, Flexbox y variables CSS
- **JavaScript**: Interactividad y funcionalidades dinámicas
- **Font Awesome**: Iconografía profesional
- **Google Fonts**: Tipografía moderna y legible

## Estructura del Proyecto
proyecto-java/
│
├── index.html # Página principal
├── css/
│ ├── style.css # Estilos principales
│ └── responsive.css # Estilos responsivos
├── js/
│ └── script.js # Funcionalidades JavaScript
└── README.md # Este archivo

text

## Secciones de la Página

### 1. Hero Section
- Presentación atractiva de Java
- Llamada a la acción para explorar contenido

### 2. Contenido Principal
- **Concepto de Java**: Fundamentos y características
- **Importancia**: Relevancia en el desarrollo moderno
- **Bibliotecas**: Frameworks y herramientas populares
- **Métodos**: Tipos y ejemplos de métodos en Java
- **Ciclos**: Estructuras de control y bucles
- **Ventajas/Desventajas**: Análisis comparativo
- **Cuándo Usar Java**: Casos de uso recomendados

### 3. Búsqueda y Ordenamiento
#### Métodos de Ordenamiento
- **Bubble Sort**: Ordenamiento por burbuja
- **Selection Sort**: Ordenamiento por selección
- **Insertion Sort**: Ordenamiento por inserción

#### Ordenamiento Rápido
- **Mergesort**: Ordenación por mezcla
- **Quicksort**: Ordenación rápida
- **Heapsort**: Ordenación por montículo
- **Shellsort**: Ordenación por incrementos

#### Métodos de Búsqueda
- **Búsqueda Binaria**: Para listas ordenadas
- **Búsqueda Lineal**: Para listas no ordenadas

### 4. 👣 Footer
- Información de contacto
- Enlaces a redes sociales
- Derechos de autor

## 🚀 Instalación y Uso

### Requisitos Previos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Servidor web local (opcional, para desarrollo)

### Pasos de Instalación
1. **Clonar o Descargar el Proyecto**
   ```bash
   git clone <repository-url>
O descargar el ZIP y extraer los archivos

Estructura de Carpetas

Asegurarse de que la estructura de archivos sea:

text
proyecto-java/
├── index.html
├── css/
│   ├── style.css
│   └── responsive.css
├── js/
│   └── script.js
Abrir en Navegador

Abrir index.html en cualquier navegador web

Para mejor experiencia, usar servidor local:

bash
# Con Python
python -m http.server 8000

# Con Node.js
npx http-server

# Con PHP
php -S localhost:8000
📱 Diseño Responsivo
La página está optimizada para:

💻 Escritorio: 1200px+

📱 Tabletas: 768px - 1199px

📲 Móviles: 320px - 767px

Características Responsivas
Menú hamburguesa en dispositivos móviles

Grid adaptable para tarjetas y contenido

Texto y espaciado optimizados

Navegación táctil mejorada

Características de UX/UI
Experiencia de Usuario
Navegación Fluida: Scroll suave entre secciones

Feedback Visual: Efectos hover y transiciones

Carga Rápida: Optimización de recursos

Accesibilidad: Contraste adecuado y estructura semántica

Interfaz de Usuario
Paleta de Colores Profesional:

Primario: #f89820 (Naranja Java)

Secundario: #5382a1 (Azul Java)

Oscuro: #2c3e50 (Azul oscuro)

Tipografía Legible: Segoe UI system font stack

Iconografía Consistente: Font Awesome icons

Espaciado Armonioso: Sistema de márgenes y padding

Personalización
Variables CSS Principales
css
:root {
    --primary-color: #f89820;
    --secondary-color: #5382a1;
    --dark-color: #2c3e50;
    --light-color: #ecf0f1;
    --success-color: #27ae60;
    --warning-color: #e74c3c;
    --transition: all 0.3s ease;
    --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    --border-radius: 8px;
}
Modificar Contenido
Editar Texto: Modificar contenido en index.html

Actualizar Estilos: Ajustar colores y diseño en css/style.css

Agregar Funcionalidades: Extender JavaScript en js/script.js

Algoritmos Implementados
Complejidad de Ordenamiento
Algoritmo	Mejor Caso	Caso Promedio	Peor Caso	Estable
Bubble Sort	O(n)	O(n²)	O(n²)	✅
Selection Sort	O(n²)	O(n²)	O(n²)	❌
Insertion Sort	O(n)	O(n²)	O(n²)	✅
Mergesort	O(n log n)	O(n log n)	O(n log n)	✅
Quicksort	O(n log n)	O(n log n)	O(n²)	❌
Heapsort	O(n log n)	O(n log n)	O(n log n)	❌
Shellsort	O(n log n)	O(n^(3/2))	O(n²)	❌
Complejidad de Búsqueda
Algoritmo	Mejor Caso	Caso Promedio	Peor Caso	Requiere Ordenado
Búsqueda Lineal	O(1)	O(n)	O(n)	❌
Búsqueda Binaria	O(1)	O(log n)	O(log n)	✅

Compatibilidad
Navegadores Soportados
✅ Chrome 90+

✅ Firefox 88+

✅ Safari 14+

✅ Edge 90+

✅ Opera 76+

Funcionalidades Requeridas
CSS Grid y Flexbox

ES6+ JavaScript

Scroll Behavior

Intersection Observer API

Contribuciones
Las contribuciones son bienvenidas. Para contribuir:

Fork el proyecto

Crear una rama para tu feature (git checkout -b feature/AmazingFeature)

Commit tus cambios (git commit -m 'Add some AmazingFeature')

Push a la rama (git push origin feature/AmazingFeature)

Abrir un Pull Request

📝 Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE para detalles.

👨‍💻 Autor
JavaInfo Team

Diseño y desarrollo de contenido educativo sobre Java

Reportar Issues

🆘 Soporte
Si encuentras algún problema o tienes preguntas:

Revisa la documentación

Abre un issue en GitHub

Contacta al equipo de desarrollo

<div align="center">