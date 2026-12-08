# Chat with PDFs (LangChain)

Notebook de laboratorio para conversar con documentos PDF usando [LangChain](https://python.langchain.com/): carga los documentos, los divide en fragmentos, construye un índice de embeddings y responde preguntas sobre su contenido.

## Qué hace

- Extrae texto de PDFs con `textract`.
- Divide los documentos en chunks con los splitters de LangChain.
- Genera embeddings y los guarda en un almacén vectorial.
- Responde preguntas con un LLM y muestra la conversación en un widget de `ipywidgets`.
- Incluye un modo de "conocimiento personalizado" para añadir documentos propios.

## Notebook

| Notebook | Contenido |
|---|---|
| [`notebooks/chat_with_pdfs.ipynb`](notebooks/chat_with_pdfs.ipynb) | Pipeline completo: carga, chunking, embeddings y chat |

## Instalación

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`textract` necesita dependencias del sistema para leer PDFs. En Debian/Ubuntu:

```bash
sudo apt-get install -y antiword poppler-utils
```

## Uso

```bash
jupyter lab notebooks/chat_with_pdfs.ipynb
```

Coloca tus PDFs en `data/` (ignorado por Git) y ejecuta las celdas en orden. Si usas un LLM de OpenAI, define `OPENAI_API_KEY` en el entorno; no la escribas en el notebook.

## Estructura

```
├── notebooks/chat_with_pdfs.ipynb
├── .github/dependabot.yml
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Limitaciones

- Es un notebook de experimentación, no una aplicación lista para producción.
- La calidad de las respuestas depende del modelo y de la calidad del texto extraído del PDF.
- No incluye evaluación automática de respuestas ni control de costes por tokens.

## Licencia

MIT. Ver [`LICENSE`](LICENSE).
