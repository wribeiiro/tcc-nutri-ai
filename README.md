# Nutri AI Backend & Frontend MVP

Objetivo geral:
Desenvolver um sistema de apoio a decisão baseado em técnicas de Machine Learning e regras heurísticas, capaz de identificar padrões alimentares de risco e prever possíveis deficiências nutricionais a partir de dados coletados por meio de questionários estruturados.

Projeto possui os seguintes recursos:
- FastAPI no backend
- Modelo de classificação supervisionada (Random Forest) para predição nutricional
- Importador de CSV do Google Forms
- Frontend em React simples para demonstração

## Estrutura

```text
app/
  main.py
  schemas.py
  services/
  ml/
  scripts/
  requirements.txt
frontend/
requirements.txt
```

## 1. Instalar e subir o back

```bash
$ python3 -m venv venv
$ source venv/bin/activate
$ pip install -r requirements.txt
```

## 2. Treinar com base de exemplo (mais abaixo o exemplo com dados do forms)

```bash
$ python -m app.ml.train
```

## 3. Subir a API

```bash
$ source venv/bin/activate
$ uvicorn app.main:app --reload
```

Acesse a documentação em:

```text
http://127.0.0.1:8000/docs
```

## 4. Instalar e subir o front

```bash
$ cd frontend
$ npm install
$ npm run dev
```

## 5. Importar CSV do Google Forms

O importador está alinhado com o formulário revisado:
- Consumo alimentar: frequência semanal
- Comportamento alimentar: frequência semanal
- Sintomas: escala simples
- Regularidade de horários: escala qualitativa

### Exemplo

```bash
$ python -m app.scripts.import_google_forms --input "respostas_forms.csv" --output "app/ml/processed_data.csv"
$ python -m app.ml.train --data "app/ml/processed_data.csv"
```

## Campos esperados do formulário

### Perfil
- Faixa etária
- Sexo
- Peso (kg)
- Altura (cm)

### Consumo alimentar (semanal)
- Frutas
- Verduras/Legumes
- Carne
- Feijão/leguminosas
- Fast food
- Refrigerante
- Doces

### Comportamento alimentar (semanal)
- Quantas vezes por semana você pula refeições?
- Quantas vezes por semana você come após o jantar (ex: beliscos, doces, refeições extras)?
- Quantas vezes por semana você faz várias refeições em curto intervalo (ex: come repetidamente em poucas horas)?
- Com que frequência você mantém horários regulares para as refeições?

### Sintomas e sinais
- Com que frequência você sente cansaço ou fadiga?
- Com que frequência você sente baixa energia durante o dia?
- Quantas vezes por semana você sente desejo por doces?
- Quantas vezes por semana você sente fome à noite (após o jantar)?
- Já teve diagnóstico de anemia?

## Mapeamentos usados

### Frequência semanal
- Nunca = 0
- 1–2x por semana = 1
- 3–4x por semana = 2
- 5+ vezes por semana = 3

### Sintomas
- Nunca = 0
- As vezes = 1
- Frequentemente = 2

### Regularidade
- Nunca = 0
- Raramente = 1
- Na maioria das vezes = 2
- Sempre = 3
