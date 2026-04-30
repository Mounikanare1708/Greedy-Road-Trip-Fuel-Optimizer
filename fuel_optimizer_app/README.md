# 🚗 Greedy Road Trip Fuel Optimizer

A Streamlit web application that uses a greedy algorithm to minimize total fuel cost on road trips by making locally optimal decisions at each gas station.

## Features

- **Greedy Algorithm**: Mathematically proven approach to minimize fuel costs
- **Interactive UI**: Add gas stations, configure trip parameters, and visualize results
- **Real-time Optimization**: Get fuel purchase recommendations and cost analysis
- **Cost Breakdown**: Detailed reasoning for each decision

## Prerequisites

- Python 3.11+
- Docker (optional, for containerized deployment)

## Local Installation

1. **Clone or download the repository**
```bash
cd fuel_optimizer_app
```

2. **Create a virtual environment** (optional but recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Run the application**
```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`

## Docker Deployment

### Build the image
```bash
docker build -t fuel-optimizer .
```

### Run with Docker
```bash
docker run -p 8501:8501 fuel-optimizer
```

### Run with Docker Compose
```bash
docker-compose up
```

Access the app at `http://localhost:8501`

## Streamlit Cloud Deployment

1. **Push to GitHub**
   - Create a GitHub repository with your code
   - Push the code to main branch

2. **Deploy on Streamlit Cloud**
   - Go to [streamlit.io/cloud](https://streamlit.io/cloud)
   - Click "New app"
   - Select your repository, branch, and main file (`app.py`)
   - Deploy!

## Cloud Platform Deployment

### AWS Elastic Container Service (ECS)
- Push Docker image to ECR
- Create ECS task definition
- Deploy using Fargate

### Google Cloud Run
```bash
gcloud run deploy fuel-optimizer \
  --source . \
  --platform managed \
  --region us-central1
```

### Azure Container Instances
- Push to Azure Container Registry (ACR)
- Deploy using Azure CLI

## Application Usage

1. **Configure Trip Settings**
   - Set total distance
   - Enter tank capacity
   - Input starting fuel amount
   - Specify vehicle mileage

2. **Add Gas Stations**
   - Input distance from start (km)
   - Enter fuel price (Rs./liter)
   - Click "Add Station"

3. **View Results**
   - See the optimized fuel purchase plan
   - Get total cost and fuel savings
   - Understand the reasoning behind each decision

## Algorithm Explanation

The greedy algorithm follows these rules:
1. **Check Reachability**: Can we reach the destination? If yes, buy nothing!
2. **Look Ahead**: Find the next cheaper station within tank range
3. **Cheaper Station Found?**: Buy just enough to reach it
4. **No Cheaper Station?**: Fill the tank to maximum (it's the cheapest available)

## Project Structure

```
fuel_optimizer_app/
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── Dockerfile            # Docker configuration
├── docker-compose.yml    # Docker Compose setup
├── README.md             # This file
├── .gitignore           # Git ignore file
├── .streamlit/
│   └── config.toml      # Streamlit configuration
└── core/
    ├── __init__.py
    ├── models.py        # Data models (Station, PurchasePlan)
    └── optimizer.py     # Core optimization algorithm
```

## Requirements

See `requirements.txt` for specific versions:
- streamlit
- pandas
- altair

## License

MIT

## Support

For issues or questions, please open an issue in the repository.
