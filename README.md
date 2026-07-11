# Tortas Bonitas — Proyecto Flask

Aplicación web básica desarrollada con **Python y Flask**, como parte del
Taller 2 del programa Tecnólogo en Análisis y Desarrollo de Software (SENA).
El sitio simula la página de una repostería artesanal, con navegación entre
varias secciones utilizando plantillas reutilizables (herencia con Jinja2)
y estilos con CSS propio y Bootstrap.

## Tecnologías usadas

- Python 3
- Flask
- Jinja2 (motor de plantillas)
- HTML5
- CSS3
- Bootstrap 5 (vía CDN)

## Estructura del proyecto

```
app_flask/
│
├── app.py
├── requirements.txt
│
├── templates/
│   ├── layout.html
│   ├── home.html
│   ├── about.html
│   ├── services.html
│   ├── products.html
│   └── contact.html
│
├── static/
│   ├── css/
│   │   └── styles.css
│   └── img/
│
└── README.md
```

## Rutas disponibles

| Ruta        | Descripción                          |
|-------------|---------------------------------------|
| `/`         | Página de inicio con carrusel         |
| `/about`    | Información sobre la empresa          |
| `/services` | Servicios ofrecidos                   |
| `/products` | Catálogo de productos y precios       |
| `/contact`  | Formulario de contacto                |

## Cómo ejecutar la aplicación

1. Clonar o descomprimir el proyecto.
2. Crear y activar un entorno virtual:

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Ejecutar la aplicación:

   ```bash
   python app.py
   ```

5. Abrir el navegador en [http://127.0.0.1:5000](http://127.0.0.1:5000)

## Autor

Proyecto elaborado como evidencia de aprendizaje para el Taller 2 — Flask.
