FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY agent/service/requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY agent/service/*.py ./
# Step 4 knowledge: the how-to notes and the franchise curriculum library (no personal data).
COPY agent/knowledge/ /app/knowledge/
COPY backend/src/main/resources/curriculum/mgps/ /app/knowledge/curriculum/
# Step 6: the eval set and its runner (run with docker exec; see agent/README.md).
COPY agent/evals/ /app/evals/
RUN useradd --system --uid 10001 agent
USER agent
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=4)"
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000", "--no-access-log"]
