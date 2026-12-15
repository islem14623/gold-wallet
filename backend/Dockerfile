FROM python:3.12-slim

WORKDIR /app 

RUN apt-get update \
    && apt-get install -y --only-upgrade \
       zlib1g libzstd1 libc6 libc-bin libssl3t64 openssl openssl-provider-legacy \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt 

COPY app ./app
COPY alembic.ini .
COPY alembic ./alembic

RUN useradd --create-home appuser 
USER appuser 

EXPOSE 8000 

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

