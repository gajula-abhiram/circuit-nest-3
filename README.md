# Circuit Nest

A project-first learning space for AI & Robotics.

## Approach

**Learn by building.** Each topic is driven by a hands-on project. Theory is introduced as needed to complete the project.

## Tracks

### Foundations
Start here. Required for most tracks.

| Project | Skills |
|---------|--------|
| [Python](foundations/python/) | Core Python, data structures, OOP |
| [TypeScript](foundations/typescript/) | Types, interfaces, generics |

### Frontend
Build modern web interfaces.

| Project | Skills | Prereq |
|---------|--------|--------|
| [React](frontend/react/) | Components, hooks, state | TypeScript |
| [Next.js](frontend/nextjs/) | SSR, routing, API routes | React |

### Backend
Build services and infrastructure.

| Project | Skills | Prereq |
|---------|--------|--------|
| [Django REST API](backend/django/) | REST, databases, auth | Python |
| [Docker](backend/docker/) | Containers, images, volumes | Python |
| [Docker Compose](backend/docker-compose/) | Multi-container orchestration | Docker |

### ML & DL
Machine learning and deep learning fundamentals.

| Project | Skills | Prereq |
|---------|--------|--------|
| [ML Fundamentals](ml-dl/ml-fundamentals/) | Scikit-learn, classical ML | Python |
| [DL & PyTorch](ml-dl/dl-pytorch/) | Neural networks, PyTorch | ML Fundamentals |
| [RL Game Agent](ml-dl/rl-game-agent/) | Reinforcement learning, DQN | DL & PyTorch |

### Agents & LLMs
Build AI agents and work with language models.

| Project | Skills | Prereq |
|---------|--------|--------|
| [Agent Fundamentals](agents/agent-fundamentals/) | ReAct, tool use, Ollama | Python |
| [Multi-Agent](agents/multi-agent/) | Agent coordination | Agent Fundamentals |
| [HuggingFace](agents/huggingface/) | Transformers, NLP | Python |

### Vision
Computer vision and visual AI.

| Project | Skills | Prereq |
|---------|--------|--------|
| [OpenCV & YOLO](vision/opencv-yolo/) | Object detection, video | Python |
| [VLMs](vision/vlm/) | CLIP, LLaVA, multimodal | DL & PyTorch |

### Robotics
Robot systems and autonomous navigation.

| Project | Skills | Prereq |
|---------|--------|--------|
| [ROS2 Basics](robotics/ros2/) | Nodes, topics, services | Python |
| [Simulation](robotics/simulation/) | Gazebo/PyBullet, URDF | ROS2 |
| [Path Planning](robotics/path-planning/) | A*, RRT, navigation | Python |
| [SLAM](robotics/slam/) | Mapping, localization | ROS2, Path Planning |

## Learning Paths

**Web Developer:**
```
TypeScript → React → Next.js → (Backend optional)
```

**ML Engineer:**
```
Python → ML Fundamentals → DL & PyTorch → (RL or Vision)
```

**AI/Agents:**
```
Python → Agent Fundamentals → Multi-Agent → HuggingFace
```

**Robotics Engineer:**
```
Python → ROS2 → Simulation → Path Planning → SLAM
```

**Full Stack AI:**
```
Python → ML → DL → Agents → Vision → Robotics
```

## Getting Started

1. Pick a track based on your interests
2. Start with the first project in the track
3. Each project folder contains setup instructions and goals
4. Theory is introduced as needed - focus on building

## Project Structure

Each project follows the same format:
- **Goal** - What you'll build and learn
- **Learning Objectives** - Specific concepts covered
- **Core Reading** - Books (for fundamentals) or docs (for frameworks)
- **Project** - Hands-on implementation
- **Checklist** - Step-by-step tasks
- **Next** - Where to go after
