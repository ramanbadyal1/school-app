FROM python

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 5003

CMD ["python", "app.py"]