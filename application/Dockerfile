FROM python:3.14.11-alpine3.24@sha256:648478d95d4e8bc6962522ad90027fbef3ffce2cfe17f964138dfab8f2c5b6c7 AS base

RUN apk add --no-cache \
    'busybox>=1.37.0-r35' \
    'busybox-binsh>=1.37.0-r35' \
    'sqlite-libs>=3.54.1-r1' \
    'ssl_client>=1.37.0-r35' \
    'zlib>=1.3.2-r1'

FROM base AS builder

WORKDIR /build

COPY requirements.txt ./

RUN python -m venv /opt/venv \
    && /opt/venv/bin/python -m pip install --no-cache-dir --disable-pip-version-check --require-hashes -r requirements.txt \
    && /opt/venv/bin/python -m pip uninstall --yes pip setuptools \
    && rm -rf /opt/venv/lib/python3.14/site-packages/pip* \
        /opt/venv/lib/python3.14/site-packages/setuptools*

FROM base

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /app

RUN python -m pip uninstall --yes pip setuptools \
    && rm -rf /usr/local/lib/python3.14/ensurepip \
        /usr/local/lib/python3.14/site-packages/pip* \
        /usr/local/lib/python3.14/site-packages/setuptools* \
    && addgroup -g 10001 -S appgroup \
    && adduser -u 10001 -S -D -H -G appgroup -s /sbin/nologin appuser

COPY --from=builder /opt/venv /opt/venv
COPY --chown=appuser:appgroup app/ ./app/

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2).close()"]

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
