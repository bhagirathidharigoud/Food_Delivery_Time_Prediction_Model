FROM python:3.11-slim

WORKDIR /food

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "food.py", "--server.address=0.0.0.0", "--server.port=8501"]