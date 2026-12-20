FROM python:3.12-slim

RUN apt-get update && \
    apt-get upgrade -y && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .
RUN groupadd -g 10001 banking && \
    useradd -u 10001 -g 10001 banking

USER 10001:10001
EXPOSE 8080

CMD ["python", "app.py"]
