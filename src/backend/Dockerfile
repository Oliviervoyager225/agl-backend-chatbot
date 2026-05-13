FROM python:3.12-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app

COPY pyproject.toml uv.lock .python-version ./
RUN uv sync --frozen --no-dev --no-install-project

COPY src/ src/

ENV PYTHONPATH=/app/src

EXPOSE 7860

CMD ["uv", "run", "--no-sync", "python", "-m", "backend.gradio"]
