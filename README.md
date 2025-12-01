# 🚜 Agricultural & Logistics Optimization Models

This project implements mathematical optimization techniques to solve complex resource allocation and scheduling problems in an agricultural context. It combines data processing with algorithmic decision-making.

## 📄 Project Overview

The repository contains solutions for two main optimization challenges:

1.  **Crop Planning Optimization:** Determining the optimal planting strategy based on crop characteristics and constraints.
2.  **Task Scheduling (Logistics):** Managing operational tasks with strict constraints such as:
    * Resource capacities
    * Task dependencies (precedence)
    * Deadlines and delay penalties
    * Processing times

## 🛠️ Technologies Used

* **Python:** Main programming language.
* **Pandas:** For data manipulation and loading CSV datasets.
* **Optimization Libraries:** (Scipy / Gurobi / PuLP) *[Note: Check which library you used in the notebook and keep only that one here]*
* **Jupyter Notebook:** Interactive environment for analysis and modeling.

## 📂 Dataset Structure

The project relies on the following datasets:

| File Name | Description |
| :--- | :--- |
| `crops_data.csv` | Attributes and requirements for different crop types. |
| `task_dependencies.csv` | Defines the precedence order (Task A must finish before Task B). |
| `resource_capacities.csv` | Limits on available machinery or labor per time unit. |
| `task_deadlines.csv` | Hard deadlines for critical operational tasks. |
| `operational_costs.csv` | Cost analysis associated with task execution. |

## 🚀 How to Run

1.  Clone the repository.
2.  Ensure you have the required libraries installed (`pandas`, `numpy`, etc.).
3.  Open `hw2.ipynb` in Jupyter Notebook or VS Code.
4.  Run all cells to see the optimization results and analysis.

---
*This project was developed as part of the Data Science & Engineering coursework at UC3M.*
