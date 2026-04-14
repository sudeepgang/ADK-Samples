FROM ghcr.io/astral-sh/uv:python3.11-bookworm-slim

WORKDIR /app

# Copy into /app/expense_agent/ to maintain the ADK package structure.
# The ADK scans agents_dir (= /app/) for subdirectories with agent.py.
COPY . ./expense_agent/

RUN cd expense_agent && uv sync --frozen --no-dev

EXPOSE 8080

CMD ["sh", "-c", "cd expense_agent && uv run python fast_api_app.py"]
