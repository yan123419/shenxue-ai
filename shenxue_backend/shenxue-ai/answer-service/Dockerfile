FROM python:3.11.7-slim

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

COPY answer-service/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY answer-service/app/ ./app/
COPY shared/ ./shared/

RUN mkdir -p /app/static/uploads /app/static/images \
    && useradd -m -u 1000 appuser \
    && chown -R appuser:appuser /app

USER appuser

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
