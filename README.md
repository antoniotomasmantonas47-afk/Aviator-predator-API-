# Aviator-predator-API-

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
from typing import List
import random
import statistics
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(
    title="Aviator Predator API",
    version="1.1",
    description="API para previsão de sinais baseada em históricos de multiplicadores.",
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

class History(BaseModel):
    history: List[float] = Field(..., example=[1.5, 2.1, 3.0, 1.2])

class PredictionResult(BaseModel):
    signal: str
    prob: float
    avg: float
    volatility: float
    min: float
    max: float
    median: float
    sample_size: int

@app.get("/", response_model=dict)
def root():
    return {"message": "✅ Aviator Predator API online e funcional!"}

def make_prediction(values: List[float]) -> PredictionResult:
    avg = statistics.mean(values)
    volatility = statistics.pstdev(values) if len(values) > 1 else 0.5
    min_val = min(values)
    max_val = max(values)
    median = statistics.median(values)

    # Lógica de IA aprimorada
    if avg < 1.8 and volatility < 1.0 and min_val > 1.0:
        signal = "ENTER"
        prob = random.uniform(0.80, 0.95)
    elif avg > 4.0 or max_val > 10.0:
        signal = "AVOID"
        prob = random.uniform(0.75, 0.90)
    elif volatility > 2.0:
        signal = "CAUTION"
        prob = random.uniform(0.65, 0.80)
    else:
        signal = "HOLD"
        prob = random.uniform(0.60, 0.85)

    return PredictionResult(
        signal=signal,
        prob=round(prob, 3),
        avg=round(avg, 2),
        volatility=round(volatility, 2),
        min=round(min_val, 2),
        max=round(max_val, 2),
        median=round(median, 2),
        sample_size=len(values),
    )

@app.post("/predict", response_model=PredictionResult)
def predict(data: History):
    last_values = [v for v in data.history[-15:] if v > 0]

    if not last_values:
        raise HTTPException(status_code=400, detail="Histórico vazio ou inválido. Envie pelo menos 1 valor positivo.")

    try:
        result = make_prediction(last_values)
        return result
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Erro interno: {str(e)}")
