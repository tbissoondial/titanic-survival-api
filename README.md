# Titanic Survival Prediction API

A machine learning API that predicts passenger survival on the Titanic using a Random Forest classifier.


## Quick Start

### Run the API locally

```bash
docker pull tbissoondial09/titanic-survival-api:latest
docker run -p 8000:8000 tbissoondial09/titanic-survival-api:latest
```

### Use the API

Visit http://localhost:8000/docs for interactive documentation.

#### Example prediction

```bash
curl -X POST "http://localhost:8000/predict" \
     -H "Content-Type: application/json" \
     -d '{
       "Pclass": 1,
       "Sex": "female",
       "Age": 30.0,
       "SibSp": 0,
       "Parch": 0,
       "Fare": 50.0,
       "Embarked": "S"
     }'
```

#### Response

```json
{
  "survived": 1,
  "survival_probability": 0.9152319739084446,
  "prediction_confidence": "High",
  "passenger_profile": {
    "class": "Class 1",
    "gender": "female",
    "age_group": "Adult",
    "family_size": 1,
    "traveling_alone": true,
    "fare_level": "High",
    "embarkation_port": "Southampton"
  }
}
```

## Model Performance

- Algorithm: Random Forest Classifier
- Accuracy: 81.6% on a held-out test set of 179 passengers
- Features: passenger class, sex, age, family size, fare, embarkation port, and features derived from them (title, age group, fare group)

## API Endpoints

- `GET /` - Health check
- `POST /predict` - Single passenger prediction
- `POST /predict-batch` - Multiple passenger predictions
- `GET /model-info` - Model metadata

## Input Parameters

| Parameter | Type  | Description               | Example  |
|-----------|-------|---------------------------|----------|
| Pclass    | int   | Passenger class (1, 2, 3) | 1        |
| Sex       | str   | 'male' or 'female'        | 'female' |
| Age       | float | Age in years              | 30.0     |
| SibSp     | int   | Siblings/spouses aboard   | 0        |
| Parch     | int   | Parents/children aboard   | 0        |
| Fare      | float | Ticket fare               | 50.0     |
| Embarked  | str   | Port ('S', 'C', 'Q')      | 'S'      |

Any other value for `Pclass`, `Sex` or `Embarked` returns a 422 error.

## Development

### Training Environment

```bash
cd training
docker build --platform linux/amd64 -t titanic-training .
docker run -d --platform linux/amd64 --name titanic-trainer -p 8888:8888 -v "$(pwd):/home/jovyan/work" titanic-training
docker exec titanic-trainer python train_model.py
cd ..
cp training/models/* serving/models/
```

### Serving Container

```bash
cd serving
docker build --platform linux/amd64 -t titanic-survival-api .
docker run --name titanic-api -p 8000:8000 titanic-survival-api
```

### Local Development

Requires Python 3.11.

```bash
cd serving
pip install -r requirements.txt
python app.py
```

## License

This project is for educational purposes.
