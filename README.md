# tbdg_proyecto
Plataforma Big Data geoespacial para la monitorización en tiempo real y el análisis del transporte ferroviario. Proyecto TBDG — Máster en Inteligencia Geoespacial, UPM.


# Renfe GeoMonitor

Proyecto de la asignatura Tecnologías para Big Data Geoespacial
y Geoprocesamiento Remoto (TBDG).

Máster Universitario en Inteligencia Geoespacial - UPM.
Curso 2026-2027.

## 1. Objetivo

Desarrollo de una prueba de concepto para la monitorización
en tiempo casi real y el análisis histórico del transporte
ferroviario mediante datos abiertos de Renfe.

## 2. Arquitectura tecnológica prevista

- Docker y Docker Compose: despliegue de servicios.
- Python 3.11: desarrollo de aplicaciones.
- Apache Kafka: ingesta y procesamiento en streaming.
- MongoDB: almacenamiento histórico.
- PySpark y H3: procesamiento paralelo y análisis espacial.
- Elasticsearch: indexación y consultas geoespaciales.
- Kibana: visualización, mapas y cuadros de mando.

## 3. Requisitos previos para el desarrollo

- Git.
- Python 3.11.
- Docker Desktop.
- Docker Compose.
- Visual Studio Code (recomendado).

## 4. Configuración del entorno de desarrollo

### 4.1. Clonar el repositorio

```powershell
git clone https://github.com/canocnig/tbdg_proyecto.git
cd tbdg_proyecto
```

### 4.2. Crear el entorno virtual Python

```powershell
py -3.11 -m venv .venv
```

### 4.3. Activar el entorno virtual en Windows

```powershell
.\.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la activación:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Volver a ejecutar el comando de activación.

### 4.4. Instalar las dependencias

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4.5. Verificar el entorno

```powershell
python --version
python -c "import sys; print(sys.executable)"
python -m pip list
docker --version
docker compose version
```

En Visual Studio Code, seleccionar como intérprete:

.venv\Scripts\python.exe

### 4.6. Desactivar el entorno virtual

```powershell
deactivate
```

## 5. Organización del desarrollo

La rama main contendrá la versión estable del proyecto.

Las nuevas funcionalidades se desarrollarán en ramas feature
y se integrarán mediante Pull Requests.

Antes de comenzar una nueva funcionalidad:

```powershell
git switch main
git pull origin main
git switch -c feature/nombre-funcionalidad
```

## 6. Fuentes de datos

- Renfe Open Data: https://data.renfe.com/
- Proyecto de referencia: https://github.com/ComputingVictor/Renfetraso

## 7. Estado del proyecto

Proyecto en fase inicial de desarrollo.

El objetivo final es proporcionar un despliegue reproducible
mediante Docker Compose, sin necesidad de instalar Python
ni las bases de datos directamente en el equipo anfitrión.

