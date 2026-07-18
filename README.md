# Cricket Game Decision Workflow using LangGraph

## Overview
A small, beginner-friendly project for learning LangGraph by building a graph-based workflow with plain Python logic, no LLM involved. The graph simulates a cricket game planning system where decisions are made based on weather and field conditions. The workflow determines whether the cricket game should proceed or be cancelled.

The graph models a simple daily decision: whether a cricket game goes ahead, based on two conditions.
-Is it raining?, if answer is yes then cancel the game, if not raining, move on to check the field.
-Is the field waterlogged? if answer is yes, cancel the game, and if the field is clear, let's proceed with the game.
Each step in this decision is a node in a StateGraph, and the yes/no branches are handled with LangGraph's conditional edges.

This started as a hands-on exercise to understand the core building blocks of LangGraph:
-Defining a shared State (a TypedDict) that flows through the graph
-Writing node functions that read and update that state
-Writing separate routing functions that decide which node runs next
-Wiring it all together with add_node, add_edge, and add_conditional_edges
-Compiling and running the graph with different inputs


## Architecture
START
|
v
Start Play
|
v
Check Rain
|
|---- Rain ----> Cancel Game
|
|---- No Rain --> Check Field
|
|---- Waterlogged --> Cancel Game
|
|---- Clear -------> Proceed Game


## Technologies Used
- Python
- LangGraph
- LangChain Core
- Jupyter Notebook


## Project Structure
Cricket_Game_LangGraph/
│── cricket_graph.ipynb  #jupyter notebook with full workflow
│── requirements.txt  #for python dependencies
│── README.md
│── .gitignore

## Setup
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux
pip install -r requirements.txt       # Installing python dependencies