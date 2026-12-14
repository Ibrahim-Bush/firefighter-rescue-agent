# Firefightere Rescue Agent

This project simulates a rescue robot on an 8x8 grid to find victims and take them to safe exits while avoiding blocked cells and high-cost danger zones.

## What It Does
- Models a building floor as an **8x8 grid** with normal cells (cost 1), danger cells such as fire or smoke (cost 5), blocked obstacles, victims, and exits.
- Uses **Uniform Cost Search (UCS)** to reach a victim with the lowest path cost.
- Uses **Astar Search** with **Manhattan distance** to take the victim to the nearest exit.
- **Repeats search** and evacuation cycles until all victims are rescued or no safe path remains.
- Includes a **basic scenario**, a **more complex layout**, and a **dynamic test** with limited vision, fire spread, sudden obstacles, and a score system.

## How to Run

1. **Clone or download the project files** and open the Jupyter Notebook (`.ipynb`) in **Google Colab**, **Jupyter Notebook**, or **VS Code**.
2. **Install required Python libraries** (if not already installed):
   ```
        pip install numpy matplotlib
   ```
3. **Run the notebook cells** in order from top to bottom (Run All is recommended) so grid setup, search functions, rescue cycles, plots, and scenarios execute cleanly.