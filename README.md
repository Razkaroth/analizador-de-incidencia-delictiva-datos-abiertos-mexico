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

# Open Data Explorer for Mexico's Crime Incidence

This is a Marimo app that allows you to explore open data from Mexico's crime incidence.

It uses uv to manage dependencies and bootstraps a marimo multi-page app via FastAPI + Docker.

You can run the app locally or deploy it to Hugging Face Spaces or other cloud services that support docker.

## Motivation

As part of my work, I've had to work with open data from Mexico's crime incidence. Which is not really great in how it is organized. It is published monthly as a ~350mb excel file and is organized in a way that makes it unusable in a direct way for most purposes.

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
