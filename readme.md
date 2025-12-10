# Pre-entrega Proyecto Final - Automatización de Testing

Este proyecto se centra en implementar una automatización de pruebas de UI y de API para el sitio web de comercio electrónico SauceDemo (https://www.saucedemo.com), utilizando Selenium WebDriver y Python.

## 🎯 Propósito del Proyecto
El objetivo es automatizar los siguientes flujos en la aplicación SauceDemo:
- Login con credenciales válidas.
- Navegación y verificación del catálogo de productos y de elementos esenciales de la interfaz.
- Interacción con el carrito de compras (añadir productos y verificar su contenido).
Aplicando prácticas como Page Object Model, manejo de datos externos, generación de reportes HTML, logging y captura automática de pantalla.

## 🛠️ Tecnologías Utilizadas
- Python: Lenguaje de programación principal
- Pytest: Framework de testing para estructurar y ejecutar pruebas
- Selenium WebDriver: Para la automatización de la interfaz web en el navegador
- Git/GitHub: Para control de versiones y compartir el repositorio
- WebDriver Manager: Gestión automática de los drivers del navegador (ej. ChromeDriver).
- Logging: Implementación de registros detallados de eventos y errores durante las pruebas, lo que facilita la trazabilidad y depuración.
- Faker: Generación de datos falsos para pruebas de carga, validación de datos y pruebas dinámicas.
- CSV / JSON: Manejo de datos estructurados para entrada/salida de pruebas y procesamiento de datos de APIs.
- Request: Consumo y validación de APIs REST, incluyendo pruebas de integración con servicios backend.

## 📁 Estructura del Proyecto

 	pre-entrega-automation-testing-denise-rozenblum
    	├── datos/
		│     ├── datos_login.csv          # Datos de Usuarios Válidos e Inválidos
		│     └── productos.json           # Datos de Productos para Validación
    	├── pages/
		│     ├── cart_page.py            # Clase para acciones relacionadas con el Carrito
        │     ├── inventory_page.py       # Clase para acciones relacionadas con la página de Inventario
		│     └── login_page.py           # Clase para acciones relacionadas con la página de Login
    	├── logs/
		│     └── suite.log               # Log detallado de todo lo que ocurre
        ├── reports\screens               # Capturas de pantalla de pruebas fallidas
		├── tests/
		│     ├── test_login.py            # Pruebas relacionadas con el Login
		│     ├── test_login_faker.py      # Pruebas relacionadas con login datos aleatorios
        │     ├── test_inventory.py        # Pruebas de Inventario y Elementos de navegación
        │     ├── test_api_reqres.py.py    # Pruebas de API
        │     ├── test_cart_json.py        # Pruebas de Carrito de Compra con datos de productos JSON
		│     └── test_cart.py             # Pruebas de Carrito de Compra y Flujo de Productos
		│
		├── run_tests.py            # Archivo para la ejecución de todos los tests
		├── conftest.py             # Hooks de Pytest, fixtures
		├── report.html             # Reporte HTML final generado por pytest
		├── README.md               # Descripción del proyecto
		└── utils                   # Funciones reutilizables
              ├── datos.py          # Función para leer los datos en csv
              ├── lector_json.py    # Función para leer datos en JSON
		      └── logger.py         # Función para crear log detallado

## ⚙️ Instalación de Dependencias
Asegurarse de tener Python instalado.
Instala las dependencias necesarias:

	pip install selenium
	pip install pytest
	pip install pytest-html
	pip install webdriver-manager
    pip install faker
    pip install requests

Asegurarse de que el WebDriver esté en tu PATH o especifica su ubicación en el código.

## ▶️ Ejecución de las Pruebas
Para ejecutar todas las pruebas y generar el reporte HTML:  
```bash
python -m run_test.py
```

## ✅ Funcionalidades Implementadas

- Automatización de Login Caso de éxito con credenciales válidas y Login Caso Fallido.
- Login exitoso y fallido usando faker.
- Verificación de redirección a página de inventario

- Verificación del Catálogo y comprobación del título de la página
- Verificación de presencia de productos visibles
- Validación de elementos de la interfaz (menú, filtros, etc.)

- Interacción con el Carrito 
- Añadir producto al carrito
- Verificar que el contador se incremente
- Navegar al carrito
- Comprobar que el producto añadido aparezca correctamente

- API (Reqres): GET users, POST create user, DELETE user, validaciones de codigos HTTP, validaciones de estructura JSON

## 📋 Manejo de datos de prueba
- En la carpeta `datos` se incluyen archivos como:
    - `data_login.csv` -> datos de usuarios válidos o inválidos
    - `productos.json` -> datos de productos para validación

## 📈 Reportes y Logs

El proyecto genera tres tipos principales de resultados durante la ejecucion de las pruebas: **reporte HTML**, **capturas de pantalla** y **archivo de logs**

### Reporte HTML
Se genera un reporte HTML detallado con el nombre de ```reporte.hmtl``` en la **carpeta raíz** del proyecto

### Logs de ejecución
Tambien, se genera un log con información detallada de toda la ejecución de las pruebas en la siguiente ubicacion: ```logs/suite.log```

### Capturas de pantalla
Se realizan capturas de pantalla por cada test que haya fallado y se encuentran en la siguiente ubicacion: ```reports/screens/```

### ¿Cómo interpretar los reportes?
- Al finalizar la ejecución de `run_test.py`, se genera un archivo HTML en la carpeta raiz.
- El reporte incluye:
    - Lista completa de casos ejecutados
    - Resultados de cada prueba (passed/failed)
    - Tiempos de ejecución
    - Capturas de pantalla en caso de error, prueba fallida (si corresponde)


## 💡 Conclusión
Este proyecto ofrece una estructura organizada y escalable para automatizar pruebas de API, utilizando Python y Pytest. Incluye un flujo simple de ejecución mediante `run_test.py`, generación automática de reporte HTML, facilitando el análisis de las pruebas.

La arquitectura del proyecto está pensada para agregar nuevos casos de prueba y configuraciones sin modificar el núcleo del proyecto, manteniendo buenas prácticas y permitiendo su escalabilidad en el tiempo.

👤 **Autora:** Denise Agostina Rozenblum

📝 **Notas:** Este proyecto fue desarrollado como pre-entrega para el curso de Automatización de Testing de Talento Tech. 