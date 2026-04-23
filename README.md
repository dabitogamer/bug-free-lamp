# bug-free-lamp
from fastapi import FastAPI  app = FastAPI()  ordenes = []  @app.get("/") def home():     return {"status": "online 🚀"}  @app.post("/orden") def recibir_orden(data: dict):     ordenes.append(data)     return {"ok": True}  @app.get("/ordenes") def ver_ordenes():     return ordenes[::-1]
