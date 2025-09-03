---
title: Analizador de Incidencia Delictiva Datos Abiertos
emoji: 🔫
colorFrom: red
colorTo: black
sdk: docker
pinned: true
license: mit
short_description: Explorador de datos abiertos de Mexico
---


# Analizador de Incidencia Delictiva Datos Abiertos

Esta es una aplicación Marimo que te permite explorar datos abiertos de la incidencia delictiva de México.

Utiliza uv para gestionar dependencias e inicializa una aplicación marimo multi-página a través de FastAPI + Docker.

Puedes ejecutar la aplicación localmente o desplegarla en Hugging Face Spaces u otros servicios en la nube que soporten docker.

## Motivación

Como parte de mi trabajo, he tenido que trabajar con los datos abiertos de incidencia delictiva de México. Los cuales no están realmente bien organizados. Se publican mensualmente como un archivo excel de ~350mb y están estructurados de una manera que los hace inutilizables de forma directa para la mayoría de propósitos.

Era tan problemático trabajar con ellos que creé una aplicación basada en streamlit que permite explorar los datos de una manera más usable. Esta es una reescritura/mejora de esa aplicación usando marimo.

## Características

- Aplicación marimo multi-página cuando está contenerizada (ver [Despliegue](#despliegue))
- Python 3.13
- uv para gestión de dependencias
- Nix flake para entorno de desarrollo - Crédito al flake de JupyterLab de [Miklevin](https://github.com/miklevin/python_nix_flake).

## Comenzando

1. Clona el repositorio

```bash
git clone https://github.com/Razkaroth/analizador-de-incidencia-delictiva-datos-abiertos-mexico.git --depth 1 
```

2. Entra al entorno

```bash
nix develop
```

Alternativamente, puedes usar uv con tu sistema para evitar la gestión de dependencias de nix.

```bash
uv pip install -r requirements.txt
```

3. Ejecuta la aplicación

Simplemente ejecuta marimo edit directamente.

```bash
marimo edit
```

## Despliegue

Esto funciona sirviendo una aplicación asgi a través de fastapi. `main.py` es el punto de entrada para la aplicación.

### Hugging Face Spaces

Probablemente la forma más fácil de desplegar es usando Hugging Face Spaces.

1. Crea un Hugging Face Space y vinculalo.

Una vez que hayas creado un Hugging Face Space, debes agregar el repo como un remoto a tu repo git local.

```bash
git remote add hf https://huggingface.co/spaces/<username>/<repo-name>
```

2. Simplemente empuja tus cambios al remoto.

```bash
git push hf main
```

Usualmente pongo tanto github como hugging face en el mismo remoto para poder empujar a ambos en el mismo comando.

### Docker

También puedes construir y ejecutar el contenedor localmente y empujarlo a un servicio en la nube basado en contenedores.

1. Registra páginas en `main.py`

```python
.with_app(path="", root="./pages/index.py")
.with_app(path="/dashboard", root="./pages/dashboard.py")
```

2. Construye el contenedor

```bash
docker build -t marimo-nix-starter .
```

3. Ejecuta el contenedor

```bash
docker run -p 8000:8000 marimo-nix-starter
```

4. ????

5. ¡Ganancia!

---

# Open Data Explorer for Mexico's Crime Incidence

This is a Marimo app that allows you to explore open data from Mexico's crime incidence.

It uses uv to manage dependencies and bootstraps a marimo multi-page app via FastAPI + Docker.

You can run the app locally or deploy it to Hugging Face Spaces or other cloud services that support docker.

## Motivation

As part of my work, I've had to work with open data from Mexico's crime incidence. Which is not really great in how it is organized. It is published monthly as a ~350mb excel file and it is structured in a way that makes it unusable in a direct way for most purposes.

It was such a pain to work with that I created a streamlit app that allows you to explore the data in a more usable way. This is a rewrite/improvement of that app using marimo.

## Features

- Multi-page marimo app when containerized (see [Deploying](#deploying))
- Python 3.13
- uv for dependency management
- Nix flake for development environment - Credit to [Miklevin](https://github.com/miklevin/python_nix_flake)'s JupyterLab flake.

## Getting Started

1. Clone the repository

```bash
git clone https://github.com/Razkaroth/analizador-de-incidencia-delictiva-datos-abiertos-mexico.git --depth 1 
```

2. Enter the environment

```bash
nix develop
```

Alternatively, you can use uv with your system to avoid the nix dependency management.

```bash
uv pip install -r requirements.txt
```

3. Run the app

Simply run marimo edit directly.

```bash
marimo edit
```

## Deploying

This works by serving a asgi app via fastapi. `main.py` is the entrypoint for the app.

### Hugging Face Spaces

Probably the easiest way to deploy is to use Hugging Face Spaces.

1. Create a Hugging Face Space and link it.

Once you have created a Hugging Face Space, you must add the repo as a remote to your local git repo.

```bash
git remote add hf https://huggingface.co/spaces/<username>/<repo-name>
```

                                                        h
2. Simply push your changes to the remote.

```bash
git push hf main
```

I ussually put both github and hugging face on the same remote so I can push to both on the same command.

### Docker

You can also build and run the container locally and push it to a container based cloud service.

1. Register pages in `main.py`

```python
.with_app(path="", root="./pages/index.py")
.with_app(path="/dashboard", root="./pages/dashboard.py")
```

2. Build the container

```bash
docker build -t marimo-nix-starter .
```

3. Run the container

```bash
docker run -p 8000:8000 marimo-nix-starter
```

4. ????

5. Profit
