# YouTube Content Creation Agent

StoryForge uses Tavily to research a topic and Gemini to generate short-form video scripts. The project includes a Streamlit interface, a Flask interface, and an MCP server.

## Run locally

Use Python 3.13. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` and `TAVILY_API_KEY`.

| Interface | Command |
| --- | --- |
| Streamlit | `uv run streamlit run app.py` |
| Flask | Install `requirements.txt`, then run `python flask_app.py` |
| MCP development | `uv run mcp dev mcp_server.py` |

The [project write-up](project_draft.md) describes the workflow. The editable diagrams are in [architecture.excalidraw](architecture.excalidraw) and [demo.excalidraw](demo.excalidraw).

The utility demos and notebooks cover Pydantic, query validation, logging, and Mem0. Install `requirements-utilities.txt` and set `OPENAI_API_KEY` to run the Mem0 example with `python utilities_demo.py`.
