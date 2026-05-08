# Portafolio Profesional

Portafolio profesional creado con Flask y Bootstrap 5.

## Requisitos

- Python 3.10+

## Configuración

```bash
# Crear entorno virtual
python -m venv .venv

# Activar entorno virtual (Windows)
.venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar
python app.py
```

Abrir [http://127.0.0.1:5000](http://127.0.0.1:5000) en el navegador.

## Estructura

```
Portfolio/
├── app.py                  # Aplicación Flask
├── static/
│   └── img/
│       └── profile.jpg    # Tu foto (coloca tu imagen aquí)
├── templates/
│   └── index.html         # Página principal del CV
├── requirements.txt
└── .gitignore
```

## Personalización

1. Reemplaza los datos de ejemplo en `templates/index.html` con tu información real.
2. Coloca tu foto en `static/img/profile.jpg`.
3. Actualiza las URLs de los proyectos con tus repositorios de GitHub.