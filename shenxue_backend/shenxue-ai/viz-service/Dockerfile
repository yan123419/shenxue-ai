FROM python:3.11.7-slim

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
       libfreetype6-dev \
       libpng-dev \
       pkg-config \
       fonts-noto-cjk \
       fontconfig \
    && fc-cache -fv \
    && rm -rf /var/lib/apt/lists/*

COPY viz-service/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY viz-service/app/ ./app/
COPY shared/ ./shared/

RUN mkdir -p /app/static/images /app/static/uploads \
    && useradd -m -u 1000 appuser \
    && chown -R appuser:appuser /app

USER appuser

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8001/health || exit 1

EXPOSE 8001

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8001"]
