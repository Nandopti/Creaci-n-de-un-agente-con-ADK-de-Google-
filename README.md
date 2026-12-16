# 🤖 Mi primer agente de IA con Google ADK y Ollama local

Este es mi primer agente de inteligencia artificial. Lo construí con **Google ADK** (*Agent Development Kit*, kit de desarrollo de agentes) mientras tomaba un curso de creación de agentes en DataCamp, y lo adapté para que **corra por completo en mi computadora**, con un modelo de lenguaje local y sin pagar ninguna API key (clave de acceso a un servicio).

El agente es sencillo: saluda con educación a quien le escribe. Pero armar todo el recorrido (agente, sesión, *Runner* y modelo local) me sirvió para entender cómo funciona un agente por dentro.

---

## 📌 Qué hace este proyecto

- Define un agente (`LlmAgent`) con nombre, descripción e instrucciones.
- Usa **Ollama** para ejecutar el modelo `llama3.2` en mi propio equipo.
- Conecta el modelo a ADK mediante **LiteLLM**, una librería que traduce distintos proveedores de modelos a un mismo formato.
- Crea una sesión para que el agente tenga contexto de la conversación.
- Usa un **Runner** (ejecutor) que orquesta el ciclo completo: usuario → agente → modelo → respuesta.
- Recibe la respuesta de forma **asíncrona** (sin bloquear el programa mientras el modelo piensa).

```
Usuario ──► Runner ──► Agente ──► LLM (llama3.2 en Ollama)
              │
              └──► Servicio de sesiones (memoria de la conversación)
```

---

## 🧰 Tecnologías

| Herramienta | Para qué la uso |
|---|---|
| **Google ADK** | Crear el agente, la sesión y el Runner |
| **LiteLLM** | Conectar ADK con Ollama |
| **Ollama** | Ejecutar el modelo de lenguaje en mi computadora |
| **llama3.2** | Modelo de lenguaje (LLM, *Large Language Model*) de 3 mil millones de parámetros |
| **Jupyter / VS Code** | Escribir y ejecutar el notebook |
| **Python 3.14** | Lenguaje de programación |

---

## 📂 Contenido del repositorio

```
agente-adk-ollama/
├── AgenteADKGoogle_DataCamp_Ollama_local.ipynb   # El notebook con todo el proyecto
├── requirements.txt                               # Librerías necesarias
├── .gitignore                                     # Archivos que Git debe ignorar
└── README.md                                      # Este archivo
```

---

## 🚀 Cómo ejecutarlo

Lo desarrollé en **Ubuntu**. Estos son los pasos que sigo.

### 1. Instalar Ollama y descargar el modelo

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2
curl http://localhost:11434        # debe responder: Ollama is running
```

### 2. Clonar el repositorio y crear un entorno virtual

Un **entorno virtual** (*virtual environment*) es una carpeta aislada con sus propias librerías. En Ubuntu reciente es obligatorio, porque el sistema protege su Python.

```bash
git clone https://github.com/<tu_usuario>/agente-adk-ollama.git
cd agente-adk-ollama

sudo apt install python3-full python3-venv
python3 -m venv ~/venv-adk
source ~/venv-adk/bin/activate
pip install notebook ipykernel -r requirements.txt
```

### 3. Abrir el notebook

**Opción A: VS Code (la más sencilla)**

1. Abro el `.ipynb` en VS Code.
2. Elijo el *kernel* (el motor que ejecuta el código): **Select Kernel → Python Environments → Enter interpreter path...** y escribo `/home/<mi_usuario>/venv-adk/bin/python`.
3. Ejecuto las celdas de arriba hacia abajo.

**Opción B: Colab conectado a mi computadora**

```bash
source ~/venv-adk/bin/activate
jupyter notebook \
  --NotebookApp.allow_origin='https://colab.research.google.com' \
  --port=8888 \
  --NotebookApp.port_retries=0 \
  --NotebookApp.allow_credentials=True
```

Después, en Colab: flecha junto a **Conectar** → **Conectarse a un entorno de ejecución local** → pego la URL con el *token* que imprime la terminal.

> ⚠️ El notebook **debe ejecutarse en mi computadora**. Si el kernel corre en la nube (DataLab, Colab hospedado), `localhost` no es mi equipo y no encuentra Ollama.

### 4. Resultado esperado

Al ejecutar la última celda, el agente responde algo parecido a:

```
>>> User Query: Hola causas, ¿cómo están?
<<< Agent Response: (saludo educado generado por llama3.2)
```

---

## 🧠 Lo que aprendí

- **Sesión y Runner:** la sesión guarda el contexto de la conversación y el Runner coordina todo el ciclo del agente.
- **Código asíncrono:** hablar con un modelo toma tiempo, así que se usa `async`/`await`.
- **Modelos locales:** con Ollama puedo practicar sin costo, y sin enviar mis datos a internet.
- **Entornos:** gran parte del trabajo real fue entender *dónde* se ejecuta el código y con *qué* librerías.

---

## 🛠️ Problemas que resolví

La parte más valiosa del proyecto fue depurar errores de entorno. Estos fueron los principales:

| Error | Qué estaba pasando | Cómo lo resolví |
|---|---|---|
| `Missing credentials` | El notebook original pedía una API key de OpenAI | Cambié a Ollama, que no necesita clave |
| `Cannot connect to host localhost:11434` | El notebook corría en la nube y ahí `localhost` no es mi computadora | Lo ejecuté con un kernel local |
| `externally-managed-environment` | Ubuntu protege el Python del sistema | Creé un entorno virtual |
| Kernel equivocado en VS Code | El entorno `venv-adk` no aparecía en la lista | Indiqué la ruta del intérprete a mano |
| `Timeout should be used inside a task` | `nest_asyncio` rompía el temporizador de red en Python 3.14 | Lo quité: Jupyter ya permite `await` directo |

El notebook incluye una **guía final** que explica cada uno con más detalle.

---

## 🔮 Próximos pasos

- [ ] Agregar **herramientas** (*tools*) para que el agente pueda ejecutar acciones.
- [ ] Probar otros modelos de Ollama y compararlos.
- [ ] Guardar las sesiones en una base de datos para conservar la memoria.
- [ ] Construir un sistema con **varios agentes** que colaboren.
- [ ] Probar el mismo agente con Gemini como alternativa en la nube.

---

## 📚 Créditos

Basado en el curso de creación de agentes de IA con Google ADK de **DataCamp**. Adapté el código para ejecutarlo con Ollama local y documenté el proceso de depuración.

---

## 📬 Contacto

Soy **Nando**. Si tienes comentarios o sugerencias, abre un *issue* en este repositorio o escríbeme por GitHub.
