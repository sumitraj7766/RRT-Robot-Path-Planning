# 🤖 RRT-Based Robot Path Planning in 2D

A Python-based robotics project implementing the **Rapidly-exploring Random Tree (RRT)** algorithm for autonomous robot path planning in a 2D environment with obstacles.

The project demonstrates how a robot can explore an unknown configuration space, avoid obstacles, and find a collision-free path from a starting position to a target position.

## 🚀 Project Overview

Path planning is a fundamental problem in robotics. A robot needs to determine a safe route from its initial position to a destination while avoiding obstacles.

This project implements the RRT algorithm, a sampling-based motion planning technique that efficiently explores continuous spaces using randomly generated points.

## ✨ Key Features

- 2D environment simulation
- Random configuration-space sampling
- Nearest-node search
- Steering towards sampled points
- Collision detection and obstacle avoidance
- Incremental tree expansion
- Start-to-goal path generation
- Path visualization using Matplotlib

## 🧠 RRT Algorithm Workflow

1. Initialize the tree with the starting position.
2. Generate a random point in the environment.
3. Find the nearest existing node.
4. Steer towards the random point by a fixed step size.
5. Check whether the new movement collides with an obstacle.
6. Add the new node if the movement is collision-free.
7. Repeat until the goal is reached or the iteration limit is exceeded.
8. Extract and visualize the final path.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Algorithm implementation |
| NumPy | Mathematical computations |
| Matplotlib | Environment and path visualization |
| Google Colab | Development and execution |

## 📂 Project Structure

```text
RRT-Robot-Path-Planning/
│
├── RRT_Robot_Path_Planning.ipynb
├── README.md
└── assets/
    └── rrt_path_visualization.png
```

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/RRT-Robot-Path-Planning.git
```

2. Open the notebook in Google Colab.

3. Install the required libraries if needed:

```python
!pip install numpy matplotlib
```

4. Run all notebook cells sequentially.

5. Experiment with different start positions, goal positions, obstacles, and RRT parameters.

## ⚙️ RRT Parameters

| Parameter | Description |
|---|---|
| `STEP_SIZE` | Maximum distance for each tree expansion |
| `MAX_ITERATIONS` | Maximum number of exploration attempts |
| `GOAL_THRESHOLD` | Distance threshold for reaching the goal |
| `GOAL_SAMPLE_RATE` | Probability of sampling the goal directly |

## 📚 Robotics Concepts Practiced

- Autonomous robot navigation
- Sampling-based motion planning
- Configuration space exploration
- Collision checking
- Graph and tree data structures
- Path planning and optimization

## 🔮 Future Improvements

- Implement RRT* for path optimization.
- Compare RRT with A* and Dijkstra's algorithms.
- Add dynamic obstacles.
- Introduce robot dimensions and configuration space.
- Implement 3D path planning.
- Integrate the planner with ROS 2 and RViz.
- Test the algorithm in a simulated robotic environment.

## 🎯 Learning Outcomes

Through this project, I explored how sampling-based planning algorithms work and how a robot can generate collision-free paths in an environment containing obstacles.

This project is part of my learning journey in **Robotics, Autonomous Navigation, and Motion Planning**.

## 👨‍💻 Author

**Sumit Kumar**

Electrical and Electronics Engineering Student  
Interested in Robotics, Embedded Systems, and Autonomous Systems.

GitHub: [@sumitraj7766](https://github.com/sumitraj7766)

---

⭐ If you find this project interesting, consider giving it a star!
