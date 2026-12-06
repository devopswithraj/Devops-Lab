FROM python:3.14-slim

WORKDIR /app

COPY src/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY src/ .

EXPOSE 8000

RUN chmod +x run.sh

CMD ["./run.sh"]
