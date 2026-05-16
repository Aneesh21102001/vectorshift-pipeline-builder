# VectorShift Pipeline Builder

A drag-and-drop pipeline builder built with ReactFlow and FastAPI.

## Features

- Node-based pipeline editor
- Reusable BaseNode abstraction
- Dynamic Text node with variable parsing ({{input}})
- Backend integration with FastAPI
- DAG validation using topological sort

## Tech Stack

- React
- ReactFlow
- Zustand
- FastAPI (Python)

## Setup

### Frontend

cd frontend  
npm install  
npm start  

### Backend

cd backend  
pip install fastapi uvicorn  
uvicorn main:app --reload  

## Demo

- Create nodes
- Connect edges
- Click submit to see:
  - Node count
  - Edge count
  - DAG validation

## Notes

- DAG detection implemented using Kahn’s Algorithm
- Text node dynamically generates input handles from variables
