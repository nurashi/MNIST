# MNIST - ML Service

This project is a simple **Machine Learning service** built with **Python, gRPC, and TensorFlow/Keras**.  
It trains a neural network on the MNIST dataset (handwritten digits recognition) and exposes it as a gRPC service for predictions.  

---

## Features
- Train and save a Keras model on the MNIST dataset (`train.py`).
- Serve the trained model via **gRPC** (`server.py`).
- Make predictions using a gRPC **client** (`client.py`).
- Example test script (`test.py`) for quick validation.
- Modular design with `.proto` definitions for gRPC.
- Dockerized for easy deployment.

---
## Installation

Clone the repository and install dependencies:

```bash
git clone git@github.com:nurashi/MNIST.git
cd ./MNIST
python3 -m venv .venv
source .venv/bin/activate   
pip install -r requirements.txt


// use at pacakge proto 

python -m grpc_tools.protoc -I=. \
    --python_out=. \
    --grpc_python_out=. \
    ml.proto

// run train.py 

python train.py 

// grpc server run 

python server.py

// to be sure that everything is works 

python client.py 

