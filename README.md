<h2 align="center">Spatial Intelligence: Foundations, Architectures,<br>Methodologies, Applications and Challenges</h2>
<div align="center">

[![arXiv](https://img.shields.io/badge/arXiv-2612.31362-b31b1b?style=plastic&logo=arxiv)](https://arxiv.org/abs/2612.31362)
[![Web Page](https://img.shields.io/badge/Web%20Page-Handbook-1f6feb?style=plastic&logo=googlechrome&logoColor=white)](https://spatial-agi.github.io/)
[![Maintenance](https://img.shields.io/badge/Maintenance-FF9800?style=plastic&logo=maintenance&logoColor=white)](https://github.com/spatial-agi/awesome-spatial-intelligence/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=plastic&logo=github)](CONTRIBUTING.md)

</div>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <img src="assets/cover.jpg" width="72%" alt="Map of the five parts of the Spatial Intelligence handbook">
</p>

# 🎇 Introduction

A reading list for the [Spatial Intelligence handbook](https://spatial-agi.github.io/), organized by chapter and topic.

---

### News

> **2026-12-14** · Updated the chapter list, figures, spatial reasoning benchmarks and book citation.
>
> **2026-11-12** · Released the initial reading list.

---

# 📕 Table of Contents

- [🏛 Part I · Introduction and Background](#sec-P1)
  - [1. Spatial Intelligence: A Rising AI Paradigm](#sec-1)
    - [1.1. Why Spatial Intelligence? Why Now?](#sec-1-1)
    - [1.2. Historical Evolution and Milestones](#sec-1-2)
      - [1.2.1. Era 1: Symbolic and Cognitive Spatial Computing (1950s–1980s)](#sec-1-2-1)
      - [1.2.2. Era 2: Geometric and Probabilistic Spatial Modeling (1980s–2012)](#sec-1-2-2)
      - [1.2.3. Era 3: Learning-based Spatial Modeling (2012–2019)](#sec-1-2-3)
      - [1.2.4. Era 4: Large Foundation Spatial Modeling (2019–2023)](#sec-1-2-4)
      - [1.2.5. Era 5: World-Centered Spatial Intelligence (2023–Present)](#sec-1-2-5)
  - [2. A Definition in Motion: Revisiting Spatial Intelligence](#sec-2)
    - [2.1. The Landscape of Spatial Intelligence](#sec-2-1)
    - [2.2. Defining A Spatial Intelligence Framework](#sec-2-2)
- [🧱 Part II · Spatially Aware Representation: Building Blocks of Space](#sec-P2)
  - [4. Single-Modal Spatial Representation](#sec-4)
    - [4.1. 2D](#sec-4-1)
    - [4.2. 3D](#sec-4-2)
      - [4.2.1–4.2.4. RGB-D Images, Voxel Grids, Point Clouds and Meshes](#sec-4-2-1)
      - [4.2.5–4.2.8. Implicit Representations, Neural Radiance Fields, 3D Gaussian Splatting and Hybrid Methods](#sec-4-2-5)
    - [4.3. 4D](#sec-4-3)
    - [4.4. Language](#sec-4-4)
    - [4.5. Audio](#sec-4-5)
    - [4.6. Domain-Specific Representations](#sec-4-6)
  - [5. Cross-Modal Spatial Representation](#sec-5)
    - [5.1. Overview](#sec-5-1)
    - [5.2. 2D-text](#sec-5-2)
    - [5.3. 3D-text](#sec-5-3)
    - [5.4. Audio-text](#sec-5-4)
    - [5.5. Vision-vision](#sec-5-5)
- [🧠 Part III · Spatial Intelligence: From Perception to Generation](#sec-P3)
  - [6. Spatial Perception](#sec-6)
    - [6.1. Spatial Entity Recognition](#sec-6-1)
      - [6.1.1. Object Detection](#sec-6-1-1)
      - [6.1.2. Segmentation](#sec-6-1-2)
      - [6.1.3. Keypoint and Landmark Detection](#sec-6-1-3)
      - [6.1.4. Scene Classification](#sec-6-1-4)
    - [6.2. Spatial Localization and Position Estimation](#sec-6-2)
      - [6.2.1. Depth Estimation](#sec-6-2-1)
      - [6.2.2. Surface Normal Estimation](#sec-6-2-2)
      - [6.2.3. Height and Distance Estimation](#sec-6-2-3)
      - [6.2.4. Visual Odometry and Camera Pose Estimation](#sec-6-2-4)
      - [6.2.5. Pose Estimation](#sec-6-2-5)
    - [6.3. Spatial Structure Construction](#sec-6-3)
      - [6.3.1. Spatial Relation Extraction](#sec-6-3-1)
      - [6.3.2. Scene Graph Generation](#sec-6-3-2)
      - [6.3.3. Layout Estimation and Room Parsing](#sec-6-3-3)
      - [6.3.4. Action Detection](#sec-6-3-4)
      - [6.3.5. Mapping and SLAM](#sec-6-3-5)
    - [6.4. Spatio-Temporal Perception](#sec-6-4)
      - [6.4.1. Scene Flow Estimation](#sec-6-4-1)
      - [6.4.2. Object Tracking](#sec-6-4-2)
      - [6.4.3. Temporal Localization](#sec-6-4-3)
    - [6.5. Multimodal Spatial Perception](#sec-6-5)
      - [6.5.1. Audio-Visual Spatial Localization](#sec-6-5-1)
      - [6.5.2. Vision-Language Grounding](#sec-6-5-2)
  - [7. Spatial Reasoning](#sec-7)
    - [7.1. Rule-based Symbolic Spatial Reasoning](#sec-7-1)
      - [7.1.1. Geometric and Algebraic Reasoning](#sec-7-1-1)
      - [7.1.2. Physical Reasoning](#sec-7-1-2)
      - [7.1.3. Topological and Graph-based Reasoning](#sec-7-1-3)
      - [7.1.4. Constraint-based Spatial Solving](#sec-7-1-4)
      - [7.1.5. Rule-based and Programmatic Reasoning](#sec-7-1-5)
      - [7.1.6. Causal Reasoning](#sec-7-1-6)
    - [7.2. Learning-based Spatial Reasoning](#sec-7-2)
      - [7.2.1. Implicit Neural Spatial Reasoning](#sec-7-2-1)
      - [7.2.2. Explicit Structured Neural Reasoning](#sec-7-2-2)
      - [7.2.3. Geometry-aware Neural Spatial Reasoning](#sec-7-2-3)
      - [7.2.4. Differentiable Optimization Layers for Spatial Reasoning](#sec-7-2-4)
      - [7.2.5. Reinforcement Learning with Spatial Inductive Biases](#sec-7-2-5)
      - [7.2.6. Multi-agent Spatial Reasoning](#sec-7-2-6)
    - [7.3. Foundation Model-driven Spatial Reasoning](#sec-7-3)
      - [7.3.1. LLM/VLM-centric Spatial Reasoning](#sec-7-3-1)
      - [7.3.2. VLA-based Spatial Reasoning](#sec-7-3-2)
      - [7.3.3. Chain-of-Thought for Spatial Reasoning](#sec-7-3-3)
      - [7.3.4. Code/DSL Generation for Spatial Reasoning](#sec-7-3-4)
      - [7.3.5. Tool-augmented Reasoning](#sec-7-3-5)
      - [7.3.6. Retrieval- & Memory-augmented Spatial Reasoning](#sec-7-3-6)
      - [7.3.7. Agentic Spatial Reasoning](#sec-7-3-7)
      - [7.3.8. World-Model-based Spatial Reasoning](#sec-7-3-8)
    - [7.4. Hybrid Spatial Reasoning](#sec-7-4)
    - [7.5. Spatial Reasoning Benchmarks](#sec-7-5)
  - [8. Spatial Reconstruction and Generation](#sec-8)
    - [8.1. 2D Spatial Generation](#sec-8-1)
      - [8.1.1. Text-to-image Generation](#sec-8-1-1)
      - [8.1.2. 2D Spatial-aware Image Generation](#sec-8-1-2)
      - [8.1.3. 2D Spatial Inpainting & Editing](#sec-8-1-3)
    - [8.2. 3D Spatial Reconstruction and Generation](#sec-8-2)
      - [8.2.1. 3D Object Synthesis](#sec-8-2-1)
      - [8.2.2. 3D Scene Synthesis](#sec-8-2-2)
      - [8.2.3. 3D Scene Reconstruction](#sec-8-2-3)
      - [8.2.4. 3D Panorama Synthesis](#sec-8-2-4)
      - [8.2.5. 3D Scene Editing](#sec-8-2-5)
    - [8.3. Video Spatial Generation](#sec-8-3)
      - [8.3.1. Text-to-Video Generation](#sec-8-3-1)
      - [8.3.2. Spatial Controlled Video Generation](#sec-8-3-2)
      - [8.3.3. Temporal Controlled Video Generation](#sec-8-3-3)
      - [8.3.4. Other Controlled Video Generation](#sec-8-3-4)
      - [8.3.5. Video Editing](#sec-8-3-5)
    - [8.4. Motion Generation](#sec-8-4)
      - [8.4.1. Human Motion Generation](#sec-8-4-1)
      - [8.4.2. Animal Motion Generation](#sec-8-4-2)
      - [8.4.3. Vehicle Motion Planning](#sec-8-4-3)
      - [8.4.4. Motion Editing](#sec-8-4-4)
    - [8.5. 4D Spatial Generation](#sec-8-5)
      - [8.5.1. Text-to-4D Generation](#sec-8-5-1)
      - [8.5.2. Image-to-4D Generation](#sec-8-5-2)
      - [8.5.3. Video-to-4D Generation](#sec-8-5-3)
      - [8.5.4. 3D-to-4D Generation](#sec-8-5-4)
      - [8.5.5. Multi-conditional 4D Generation](#sec-8-5-5)
    - [8.6. World Modeling](#sec-8-6)
      - [8.6.1. Representation World Model](#sec-8-6-1)
      - [8.6.2. Generative World Model](#sec-8-6-2)
      - [8.6.3. Mental World Modeling](#sec-8-6-3)
    - [8.7. Programmatic and Symbolic Spatial Generation](#sec-8-7)
- [🤖 Part IV · Applications](#sec-P4)
  - [9. Spatial Intelligence for Embodied Systems](#sec-9)
    - [9.1. Robotic Manipulation](#sec-9-1)
    - [9.2. Autonomous Driving](#sec-9-2)
    - [9.3. Wearable AI System](#sec-9-3)
    - [9.4. Aerial Agents](#sec-9-4)
    - [9.5. Warehouse and Industrial Logistics](#sec-9-5)
  - [10. Spatial Intelligence for Virtual Realities](#sec-10)
    - [10.1. AR/VR/XR](#sec-10-1)
    - [10.2. Entertainment](#sec-10-2)
  - [11. Spatial Intelligence for Geo-spatial Systems](#sec-11)
    - [11.1. Digital Twins](#sec-11-1)
    - [11.2. GeoAI](#sec-11-2)
    - [11.3. Aerospace Engineering](#sec-11-3)
  - [12. Spatial Intelligence for Biomedicine and Natural Sciences](#sec-12)
    - [12.1. Medicine and Clinical Healthcare](#sec-12-1)
    - [12.2. Natural Science](#sec-12-2)
  - [13. Spatial Intelligence for Intelligent Assistance](#sec-13)
    - [13.2. System Overview](#sec-13-2)
    - [13.3. Pivotal Task-1: Managing the Physical Environment](#sec-13-3)
    - [13.4. Pivotal Task-2: Co-habiting and Collaborating](#sec-13-4)
    - [13.5. Pivotal Task-3: Empowering Vulnerable Users](#sec-13-5)
    - [13.7. Challenges](#sec-13-7)
  - [14. Spatial Intelligence for Others](#sec-14)
    - [14.1. Architecture, Engineering, and Construction](#sec-14-1)
    - [14.2. Sports Analytics and Performance](#sec-14-2)
    - [14.3. Cultural Heritage and Archaeology](#sec-14-3)
    - [14.4. Marine and Underwater Systems](#sec-14-4)
    - [14.5. Retail and Smart Spaces](#sec-14-5)
- [🔮 Part V · Discussions and Futures](#sec-P5)
  - [15. Foundations: What Spatial Intelligence Requires](#sec-15)
    - [15.1. Spatial Observability and Identifiability](#sec-15-1)
    - [15.2. Representation and State Sufficiency](#sec-15-2)
    - [15.3. Persistent World States and Belief Updating](#sec-15-3)
    - [15.4. Predictive Validity and Physical Grounding](#sec-15-4)
    - [15.5. Situated and Interactive Spatial Intelligence](#sec-15-5)
  - [16. Research Gaps and Future Directions](#sec-16)
    - [16.1. Research Gaps along the Loop](#sec-16-1)
    - [16.2. Benchmarking Gaps](#sec-16-2)
    - [16.3. Deployment Bottlenecks](#sec-16-3)
    - [16.4. Future Directions](#sec-16-4)
- [🚀 Useful Links](#sec-links)
- [❤️ Citation](#sec-citation)

---

<a name="sec-P1"></a>

# 🏛 Part I · Introduction and Background

<p align="center">
  <img src="assets/part1.jpg" width="90%" alt="Five eras of spatial representation, from symbolic maps to world models.">
</p>
<p align="center"><sub><b>Figure I.</b> Five eras of spatial representation, from symbolic maps to world models.</sub></p>

<a name="sec-1"></a>

## 1. Spatial Intelligence: A Rising AI Paradigm

[Read Chapter 1](https://spatial-agi.github.io/read/chapter-1/) · [Chapter references](bib/chapters/01.md) · [本章中文清单](README.zh-CN.md#sec-1)

<a name="sec-1-1"></a>

### 1.1. Why Spatial Intelligence? Why Now?

<p align="center">
  <img src="assets/shifts.jpg" width="88%" alt="Figure 1.1 — Four shifts behind spatial intelligence">
</p>
<p align="center"><sub><b>Figure 1.1.</b> Four shifts behind spatial intelligence. Work on world models, learning methods and multimodal sensing now draws on a shared set of questions from vision, robotics and spatial cognition.</sub></p>

**2025**

- [**From Words to Worlds: Spatial Intelligence is AI’s Next Frontier** ![Paper][venue-paper]](https://drfeifei.substack.com/p/from-words-to-worlds-spatial-intelligence) <!-- 25 -->
- [**Welcome to the Era of Experience. Google DeepMind.(2025)** ![Paper][venue-paper]](https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf) <!-- 25 -->

**2020**

- [**Language Models are Few-Shot Learners** ![Paper][venue-neurips]](https://arxiv.org/abs/2005.14165) <!-- 05-20 -->

**Before 2020**

- [**ViLBERT: Pretraining Task-Agnostic Visiolinguistic Representations for Vision-and-Language Tasks** ![Paper][venue-neurips]](https://arxiv.org/abs/1908.02265) <!-- 08-19 -->
- [**BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding** ![Paper][venue-acl]](https://arxiv.org/abs/1810.04805) <!-- 10-18 -->
- [**World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/1803.10122) <!-- 03-18 -->
- [**Deep Learning** ![Paper][venue-book]](https://www.deeplearningbook.org/) <!-- 16 -->
- [**Deep Residual Learning for Image Recognition** ![Paper][venue-cvpr]](https://arxiv.org/abs/1512.03385) <!-- 12-15 -->
- [**Manhattan World: compass direction from a single image by Bayesian inference** ![Paper][venue-iccv]](https://doi.org/10.1109/iccv.1999.790349) <!-- 99 -->

<a name="sec-1-2"></a>

### 1.2. Historical Evolution and Milestones

<p align="center">
  <img src="assets/five-eras.jpg" width="90%" alt="Five eras of spatial intelligence from symbolic representations to executable world models">
</p>
<p align="center"><sub><b>Figure 1.2.</b> Five eras of spatial intelligence, from symbolic representations to executable world models.</sub></p>

<p align="center"><sub><b>Table 1.1.</b> Spatial representations, tasks and methods across the five eras.</sub></p>

| | **I. Symbolic and cognitive**<br>1950s–1980s | **II. Geometric and probabilistic**<br>1980s–2012 | **III. Learning-based**<br>2012–2019 | **IV. Foundation models**<br>2019–2023 | **V. World-centered**<br>2023– |
|:--|:--|:--|:--|:--|:--|
| **Space treated as** | discrete symbols and relations | metric geometry under uncertainty | learned, task-specific features | shared latent priors | an executable, persistent world state |
| **Core representations** | cognitive maps, topological graphs, predicates | occupancy grids, landmark maps, pose graphs | feature maps, depth and flow maps, point and voxel features | pretrained embeddings, cross-modal alignment, neural fields | world models, action-conditioned dynamics, spatial memory |
| **What it is for** | planning and inference by symbol manipulation | a consistent pose and map from noisy sensing | perception objectives: detection, depth, motion | transfer across tasks, modalities, and environments | long-horizon prediction, planning, and interaction |
| **Characteristic methods** | heuristic search, rule-based planning, logic | Bayesian filtering, nonlinear least squares, multi-view geometry | supervised and self-supervised deep networks | large-scale pretraining, contrastive alignment, instruction tuning | action-conditioned prediction, memory, closed-loop learning |
| **Main fields** | cognitive science, classical AI, early robotics | robotics, photogrammetry and vision, GIS | computer vision, autonomous driving | multimodal AI, neural rendering, embodied AI | embodied AI, simulation and digital twins, AR/VR |
| **Left unsolved** | meaning asserted by rules, not inferred from noisy sensing | features and pipelines engineered by hand | one model per task; no persistent world model | no persistent state that action updates | open: long-horizon consistency under motion and partial observability |

**2026**

- [**Beyond Pixel Histories: World Models with Persistent 3D State** ![Paper][venue-arxiv]](https://arxiv.org/abs/2603.03482) <!-- 03-26 -->

**2025**

- [**World Simulation with Video Foundation Models for Physical AI** ![Paper][venue-arxiv]](https://arxiv.org/abs/2511.00062) <!-- 10-25 -->

<a name="sec-1-2-1"></a>

#### 1.2.1. Era 1: Symbolic and Cognitive Spatial Computing (1950s–1980s)

| Year | Milestone | Field | Reference |
|:--:|:--|:--|:--|
| 1948 | cognitive maps | Cognition & symbolic AI | [Cognitive maps in rats and men.](https://doi.org/10.1037/h0061626) |
| 1956 | Dartmouth workshop | Cognition & symbolic AI | [A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence](https://www-formal.stanford.edu/jmc/history/dartmouth/dartmouth.html) |
| 1959 | Dijkstra | Cognition & symbolic AI | [A note on two problems in connexion with graphs](https://doi.org/10.1007/BF01386390) |
| 1966 | Shakey (1966–72) | Robotics & mapping | [Shakey the robot](https://www.sri.com/wp-content/uploads/2021/12/629.pdf) |
| 1968 | A* search | Cognition & symbolic AI | [A Formal Basis for the Heuristic Determination of Minimum Cost Paths](https://doi.org/10.1109/TSSC.1968.300136) |
| 1971 | mental rotation | Cognition & symbolic AI | [Mental Rotation of Three-Dimensional Objects](https://doi.org/10.1126/science.171.3972.701) |
| 1971 | STRIPS | Cognition & symbolic AI | [STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving](https://doi.org/10.1016/0004-3702%2871%2990010-5) |
| 1972 | SHRDLU | Cognition & symbolic AI | [Understanding natural language](https://doi.org/10.1016/0010-0285%2872%2990002-3) |
| 1974 | frames | Cognition & symbolic AI | [A Framework for Representing Knowledge](https://dspace.mit.edu/entities/publication/0eca0164-cb5f-42de-8c86-43f54b23306d) |
| 1978 | TOUR model | Cognition & symbolic AI | [Modeling Spatial Knowledge\*](https://doi.org/10.1207/s15516709cog0202_3) |
| 1978 | hippocampal map | Cognition & symbolic AI | [The Hippocampus as a Cognitive Map](https://books.google.com.sg/books?id=trR-AAAAIAAJ) |

<a name="sec-1-2-2"></a>

#### 1.2.2. Era 2: Geometric and Probabilistic Spatial Modeling (1980s–2012)

| Year | Milestone | Field | Reference |
|:--:|:--|:--|:--|
| 1981 | RANSAC | Geometry & 3D vision | [Random Sample Consensus: A Paradigm for Model Fitting with Applications to Image Analysis and Automated Cartography](https://doi.org/10.1145/358669.358692) |
| 1981 | 8-point algorithm | Geometry & 3D vision | [A computer algorithm for reconstructing a scene from two projections](https://doi.org/10.1038/293133a0) |
| 1982 | Lucas–Kanade | Geometry & 3D vision | [An Iterative Image Registration Technique with an Application to Stereo Vision](https://ijcai.org/Proceedings/81-2/Papers/017.pdf) |
| 1982 | Marr, Vision | Geometry & 3D vision | [Vision: A Computational Investigation into the Human Representation and Processing of Visual Information](https://doi.org/10.7551/mitpress/9780262514620.001.0001) |
| 1983 | interval algebra | Cognition & symbolic AI | [Maintaining knowledge about temporal intervals](https://doi.org/10.1145/182.358434) |
| 1983 | Frames of Mind | Cognition & symbolic AI | [Frames of Mind: The Theory of Multiple Intelligences](https://books.google.com/books?vid=ISBN9780465024339) |
| 1985 | occupancy grids | Robotics & mapping | [High resolution maps from wide angle sonar](https://doi.org/10.1109/ROBOT.1985.1087316) |
| 1986 | stochastic map | Robotics & mapping | [On the Representation and Estimation of Spatial Uncertainty](https://doi.org/10.1177/027836498600500404) |
| 1986 | subsumption | Robotics & mapping | [A robust layered control system for a mobile robot](https://doi.org/10.1109/JRA.1986.1087032) |
| 1987 | marching cubes | Geometry & 3D vision | [Marching cubes: a high resolution 3D surface construction algorithm](https://doi.org/10.1145/280811.281026) |
| 1992 | ICP | Geometry & 3D vision | [A method for registration of 3-D shapes](https://doi.org/10.1109/34.121791) |
| 1992 | RCC | Cognition & symbolic AI | [A Spatial Logic based on Regions and Connection](https://openalex.org/W852874) |
| 1992 | Tomasi–Kanade | Geometry & 3D vision | [Shape and motion from image streams under orthography: a factorization method](https://doi.org/10.1007/BF00129684) |
| 1993 | GIScience | Geometry & 3D vision | [Geographical information science](https://doi.org/10.1080/02693799208901893) |
| 1996 | volumetric fusion | Geometry & 3D vision | [A Volumetric Method for Building Complex Models from Range Images](https://doi.org/10.1145/237170.237269) |
| 1997 | pose graphs | Robotics & mapping | [Globally Consistent Range Scan Alignment for Environment Mapping](https://doi.org/10.1023/A:1008854305733) |
| 1999 | MCL | Robotics & mapping | [Monte Carlo localization for mobile robots](https://doi.org/10.1109/ROBOT.1999.772544) |
| 1999 | bundle adjustment | Geometry & 3D vision | [Bundle Adjustment — A Modern Synthesis](https://doi.org/10.1007/3-540-44480-7_21) |
| 1999 | SIFT | Geometry & 3D vision | [Distinctive Image Features from Scale-Invariant Keypoints](https://doi.org/10.1023/B:VISI.0000029664.99615.94) |
| 2000 | multi-view geometry | Geometry & 3D vision | [Multiple View Geometry in Computer Vision](https://doi.org/10.1017/cbo9780511811685) |
| 2002 | FastSLAM | Robotics & mapping | [FastSLAM: A Factored Solution to the Simultaneous Localization and Mapping Problem](https://www.aaai.org/Library/AAAI/2002/aaai02-089.php) |
| 2005 | Stanley | Robotics & mapping | [Stanley: The robot that won the DARPA Grand Challenge](https://doi.org/10.1002/rob.20147) |
| 2005 | grid cells | Cognition & symbolic AI | [Microstructure of a spatial map in the entorhinal cortex](https://doi.org/10.1038/nature03721) |
| 2006 | GraphSLAM | Robotics & mapping | [The Graph SLAM Algorithm with Applications to Large-Scale Mapping of Urban Structures](https://doi.org/10.1177/0278364906065387) |
| 2006 | Photo Tourism | Geometry & 3D vision | [Photo tourism: exploring photo collections in 3D](https://doi.org/10.1145/1141911.1141964) |
| 2007 | MonoSLAM | Robotics & mapping | [MonoSLAM: Real-Time Single Camera SLAM](https://doi.org/10.1109/TPAMI.2007.1049) |
| 2007 | PTAM | Robotics & mapping | [Parallel Tracking and Mapping for Small AR Workspaces](https://doi.org/10.1109/ISMAR.2007.4538852) |
| 2009 | ImageNet | Learned perception | [ImageNet: A large-scale hierarchical image database](https://doi.org/10.1109/CVPR.2009.5206848) |
| 2011 | KinectFusion | Geometry & 3D vision | [KinectFusion: Real-time dense surface mapping and tracking](https://doi.org/10.1109/ISMAR.2011.6092378) |

<a name="sec-1-2-3"></a>

#### 1.2.3. Era 3: Learning-based Spatial Modeling (2012–2019)

| Year | Milestone | Field | Reference |
|:--:|:--|:--|:--|
| 2012 | AlexNet | Learned perception | [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) |
| 2013 | OctoMap | Robotics & mapping | [OctoMap: an efficient probabilistic 3D mapping framework based on octrees](https://doi.org/10.1007/s10514-012-9321-0) |
| 2014 | LOAM | Robotics & mapping | [LOAM: Lidar Odometry and Mapping in Real-time](https://doi.org/10.15607/RSS.2014.X.007) |
| 2014 | R-CNN | Learned perception | [Rich feature hierarchies for accurate object detection and semantic segmentation](https://arxiv.org/abs/1311.2524) |
| 2014 | monocular depth | Learned perception | [Depth Map Prediction from a Single Image using a Multi-Scale Deep Network](https://arxiv.org/abs/1406.2283) |
| 2015 | FCN | Learned perception | [Fully convolutional networks for semantic segmentation](https://arxiv.org/abs/1411.4038) |
| 2015 | ORB-SLAM | Robotics & mapping | [ORB-SLAM: a Versatile and Accurate Monocular SLAM System](https://arxiv.org/abs/1502.00956) |
| 2015 | ResNet | Learned perception | [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) |
| 2016 | FlowNet | Learned perception | [FlowNet: Learning Optical Flow with Convolutional Networks](https://arxiv.org/abs/1504.06852) |
| 2016 | Faster R-CNN | Learned perception | [Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks](https://arxiv.org/abs/1506.01497) |
| 2016 | COLMAP | Geometry & 3D vision | [Structure-from-Motion Revisited](https://doi.org/10.1109/CVPR.2016.445) |
| 2016 | Cartographer | Robotics & mapping | [Real-time loop closure in 2D LIDAR SLAM](https://doi.org/10.1109/ICRA.2016.7487258) |
| 2016 | YOLO | Learned perception | [You Only Look Once: Unified, Real-Time Object Detection](https://arxiv.org/abs/1506.02640) |
| 2017 | Mask R-CNN | Learned perception | [Mask R-CNN](https://arxiv.org/abs/1703.06870) |
| 2017 | Transformer | Foundation & multimodal | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) |
| 2017 | PointNet | Learned perception | [PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation](https://arxiv.org/abs/1612.00593) |
| 2017 | SfMLearner | Learned perception | [Unsupervised Learning of Depth and Ego-Motion from Video](https://arxiv.org/abs/1704.07813) |
| 2018 | DeepVO | Learned perception | [DeepVO: Towards End-to-End Visual Odometry with Deep Recurrent Convolutional Neural Networks](https://arxiv.org/abs/1709.08429) |
| 2018 | BERT | Foundation & multimodal | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805) |
| 2018 | Gibson | Robotics & mapping | [Gibson Env: Real-World Perception for Embodied Agents](https://arxiv.org/abs/1808.10654) |
| 2018 | MVSNet | Geometry & 3D vision | [MVSNet: Depth Inference for Unstructured Multi-view Stereo](https://arxiv.org/abs/1804.02505) |
| 2018 | VoxelNet | Learned perception | [VoxelNet: End-to-End Learning for Point Cloud Based 3D Object Detection](https://arxiv.org/abs/1711.06396) |
| 2018 | World Models | Agents & world models | [World Models](https://arxiv.org/abs/1803.10122) |

<a name="sec-1-2-4"></a>

#### 1.2.4. Era 4: Large Foundation Spatial Modeling (2019–2023)

| Year | Milestone | Field | Reference |
|:--:|:--|:--|:--|
| 2019 | DeepSDF | Geometry & 3D vision | [DeepSDF: Learning Continuous Signed Distance Functions for Shape Representation](https://arxiv.org/abs/1901.05103) |
| 2019 | Dreamer | Agents & world models | [Dream to Control: Learning Behaviors by Latent Imagination](https://arxiv.org/abs/1912.01603) |
| 2019 | Habitat | Robotics & mapping | [Habitat: A Platform for Embodied AI Research](https://arxiv.org/abs/1904.01201) |
| 2019 | OccNet | Geometry & 3D vision | [Occupancy Networks: Learning 3D Reconstruction in Function Space](https://arxiv.org/abs/1812.03828) |
| 2020 | DETR | Learned perception | [End-to-End Object Detection with Transformers](https://arxiv.org/abs/2005.12872) |
| 2020 | GPT-3 | Foundation & multimodal | [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) |
| 2020 | MuZero | Agents & world models | [Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model](https://arxiv.org/abs/1911.08265) |
| 2020 | NeRF | Geometry & 3D vision | [NeRF: representing scenes as neural radiance fields for view synthesis](https://arxiv.org/abs/2003.08934) |
| 2020 | LSS | Learned perception | [Lift, Splat, Shoot: Encoding Images from Arbitrary Camera Rigs by Implicitly Unprojecting to 3D](https://arxiv.org/abs/2008.05711) |
| 2020 | ViT | Foundation & multimodal | [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) |
| 2021 | CLIP | Foundation & multimodal | [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) |
| 2021 | DROID-SLAM | Robotics & mapping | [DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras](https://arxiv.org/abs/2108.10869) |
| 2022 | CoT prompting | Cognition & symbolic AI | [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) |
| 2022 | Flamingo | Foundation & multimodal | [Flamingo: a Visual Language Model for Few-Shot Learning](https://arxiv.org/abs/2204.14198) |
| 2022 | Gato | Agents & world models | [A Generalist Agent](https://arxiv.org/abs/2205.06175) |
| 2022 | Instant-NGP | Geometry & 3D vision | [Instant neural graphics primitives with a multiresolution hash encoding](https://arxiv.org/abs/2201.05989) |
| 2022 | RT-1 | Robotics & mapping | [RT-1: Robotics Transformer for Real-World Control at Scale](https://arxiv.org/abs/2212.06817) |
| 2022 | ReAct | Cognition & symbolic AI | [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) |

<a name="sec-1-2-5"></a>

#### 1.2.5. Era 5: World-Centered Spatial Intelligence (2023–Present)

| Year | Milestone | Field | Reference |
|:--:|:--|:--|:--|
| 2023 | 3DGS | Geometry & 3D vision | [3D Gaussian Splatting for Real-Time Radiance Field Rendering](https://arxiv.org/abs/2308.04079) |
| 2023 | GPT-4 | Foundation & multimodal | [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774) |
| 2023 | PaLM-E | Robotics & mapping | [PaLM-E: An Embodied Multimodal Language Model](https://arxiv.org/abs/2303.03378) |
| 2023 | SAM | Learned perception | [Segment Anything](https://arxiv.org/abs/2304.02643) |
| 2023 | Voyager | Agents & world models | [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) |
| 2023 | I-JEPA | Agents & world models | [Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture](https://arxiv.org/abs/2301.08243) |
| 2023 | RT-2 | Robotics & mapping | [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818) |
| 2023 | DINOv2 | Learned perception | [DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193) |
| 2023 | LLaVA | Foundation & multimodal | [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) |
| 2024 | DreamerV3 | Agents & world models | [Mastering Diverse Domains through World Models](https://arxiv.org/abs/2301.04104) |
| 2024 | Habitat 3.0 | Robotics & mapping | [Habitat 3.0: A Co-Habitat for Humans, Avatars and Robots](https://arxiv.org/abs/2310.13724) |
| 2024 | DUSt3R | Geometry & 3D vision | [DUSt3R: Geometric 3D Vision Made Easy](https://arxiv.org/abs/2312.14132) |
| 2024 | Depth Anything | Learned perception | [Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data](https://arxiv.org/abs/2401.10891) |
| 2024 | Genie | Agents & world models | [Genie: Generative Interactive Environments](https://arxiv.org/abs/2402.15391) |
| 2024 | OpenVLA | Robotics & mapping | [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246) |
| 2024 | SpatialVLM | Foundation & multimodal | [SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities](https://arxiv.org/abs/2401.12168) |
| 2024 | $_0$ | Robotics & mapping | [π₀: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) |
| 2024 | Sora | Agents & world models | [Video generation models as world simulators](https://openai.com/index/video-generation-models-as-world-simulators/) |
| 2025 | V-JEPA 2 | Agents & world models | [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985) |
| 2025 | VGGT | Geometry & 3D vision | [VGGT: Visual Geometry Grounded Transformer](https://arxiv.org/abs/2503.11651) |
| 2025 | Cosmos | Agents & world models | [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575) |
| 2026 | Genie 3 | Agents & world models | [Genie 3: A New Frontier for World Models](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) |
| 2026 | Marble | Agents & world models | [Marble: A Multimodal World Model](https://worldlabs.ai/blog/marble-world-model) |

<a name="sec-2"></a>

## 2. A Definition in Motion: Revisiting Spatial Intelligence

[Read Chapter 2](https://spatial-agi.github.io/read/chapter-2/) · [Chapter references](bib/chapters/02.md) · [本章中文清单](README.zh-CN.md#sec-2)

<a name="sec-2-1"></a>

### 2.1. The Landscape of Spatial Intelligence

<p align="center"><sub><b>Table 2.1.</b> How different disciplines characterize spatial intelligence: primary focus, representations, canonical tasks, and evaluation emphasis.</sub></p>

| Discipline | Primary focus | Representations | Canonical tasks | Evaluation emphasis |
|:--|:--|:--|:--|:--|
| **Computer Vision & Graphics** | Geometry recovery and view-consistent scene appearance | Depth maps, multi-view geometry, meshes, neural fields (NeRF), 3D Gaussian representations | Depth/pose estimation, 3D reconstruction, neural rendering, scene synthesis | Geometric consistency, rendering fidelity, view synthesis quality |
| **Robotics & Embodied AI** | Perception–action coupling under physical constraints | Occupancy grids, semantic maps, pose graphs, affordance maps, world models for planning | SLAM, navigation, manipulation, motion planning, closed-loop control | Task success, robustness, real-time performance, generalization in dynamic environments |
| **GIS & Large-scale Spatial Modeling** | Global-scale spatial abstraction, querying, and planning | Geodetic coordinate systems, map layers, spatial graphs, spatial databases | Route optimization, spatial analytics, trajectory analysis, urban-scale simulation | Global consistency, query accuracy, scalability, long-horizon planning utility |
| **Psychology & Psychometrics** | Measurement of individual spatial abilities and their training | Factor models of spatial ability (rotation, visualization, orientation), standardized test batteries | Mental rotation tests, paper folding, perspective taking, spatial visualization assessment | Test reliability and validity, individual differences, malleability and transfer |
| **Cognitive Science & Neuroscience** | Mechanisms of human spatial cognition and internal representations | Cognitive maps, mental imagery, spatial memory representations, neural coding hypotheses | Mental rotation, navigation studies, spatial memory and attention experiments | Behavioral validity, explanatory power, neural plausibility |
| **Linguistics & Spatial Language** | How language encodes, schematizes, and constrains spatial relations | Spatial prepositions and closed-class relations, frames of reference (intrinsic, relative, absolute) | Spatial reference resolution, cross-linguistic comparison, grounded instruction understanding | Descriptive adequacy, cross-linguistic coverage, grounding fidelity |
| **Social & Human-centered Perspectives** | Spatial behavior in social contexts and shared environments | Proxemics, social space schemas, spatial cues for interaction, situational context models | Human–robot interaction, social navigation, spatial language pragmatics, collaborative tasks | Interaction naturalness, safety, alignment with human norms and intentions |

**2025**

- [**GIScience in the era of Artificial Intelligence: a research agenda towards Autonomous GIS** ![Paper][venue-annals-of-gis]](https://arxiv.org/abs/2503.23633) <!-- 03-25 -->

**2024**

- [**Thinking in Space: How Multimodal Large Language Models See, Remember, and Recall Spaces** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.14171) [![Star](https://img.shields.io/github/stars/vision-x-nyu/thinking-in-space.svg?style=social&label=Star)](https://github.com/vision-x-nyu/thinking-in-space) <!-- 12-24 -->
- [**RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins (Early Version)** ![Paper][venue-eccvw]](https://arxiv.org/abs/2409.02920) [![Star](https://img.shields.io/github/stars/RoboTwin-Platform/RoboTwin.svg?style=social&label=Star)](https://github.com/RoboTwin-Platform/RoboTwin/tree/early_version) <!-- 09-24 -->
- [**GPT-4V(ision) is a Human-Aligned Evaluator for Text-to-3D Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.04092) [![Star](https://img.shields.io/github/stars/3DTopia/GPTEval3D.svg?style=social&label=Star)](https://github.com/3DTopia/GPTEval3D) <!-- 01-24 -->
- [**SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12168) <!-- 01-24 -->

**2023**

- [**3D Gaussian Splatting for Real-Time Radiance Field Rendering** ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->
- [**RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control** ![Paper][venue-corl]](https://arxiv.org/abs/2307.15818) <!-- 07-23 -->
- [**PaLM-E: An Embodied Multimodal Language Model** ![Paper][venue-icml]](https://arxiv.org/abs/2303.03378) [![Star](https://img.shields.io/github/stars/kyegomez/PALM-E.svg?style=social&label=Star)](https://github.com/kyegomez/PALM-E) <!-- 03-23 -->

**2022**

- [**RingMo: A Remote Sensing Foundation Model With Masked Image Modeling** ![Paper][venue-tgrs]](https://doi.org/10.1109/TGRS.2022.3194732) <!-- 22 -->
- [**SatMAE: Pre-training Transformers for Temporal and Multi-Spectral Satellite Imagery** ![Paper][venue-neurips]](https://arxiv.org/abs/2207.08051) [![Star](https://img.shields.io/github/stars/sustainlab-group/SatMAE.svg?style=social&label=Star)](https://github.com/sustainlab-group/SatMAE) <!-- 07-22 -->

**2021**

- [**Large Scale Interactive Motion Forecasting for Autonomous Driving : The Waymo Open Motion Dataset** ![Paper][venue-iccv]](https://arxiv.org/abs/2104.10133) <!-- 04-21 -->

**2020**

- [**NeRF: representing scenes as neural radiance fields for view synthesis** ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**Before 2020**

- [**Gibson Env: Real-World Perception for Embodied Agents** ![Paper][venue-cvpr]](https://arxiv.org/abs/1808.10654) [![Star](https://img.shields.io/github/stars/StanfordVL/GibsonEnv.svg?style=social&label=Star)](https://github.com/StanfordVL/GibsonEnv) <!-- 08-18 -->
- [**Probabilistic Robotics** ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780262201629) <!-- 05 -->
- [**The Spatial Semantic Hierarchy** ![Paper][venue-paper]](https://doi.org/10.1016/s0004-3702%2800%2900017-5) <!-- 00 -->
- [**Whence and whither in spatial language and spatial cognition?** ![Paper][venue-paper]](https://doi.org/10.1017/s0140525x00029927) <!-- 93 -->
- [**Geographical information science** ![Paper][venue-ijgis]](https://doi.org/10.1080/02693799208901893) <!-- 92 -->
- [**Mental Rotation of Three-Dimensional Objects** ![Paper][venue-science]](https://doi.org/10.1126/science.171.3972.701) <!-- 71 -->

<a name="sec-2-2"></a>

### 2.2. Defining A Spatial Intelligence Framework

<p align="center">
  <img src="assets/framework.jpg" width="86%" alt="Figure 2.1 — Spatial intelligence as a closed loop between an AI system &lt;i&gt;𝒮&lt;/i&gt; and its environment &lt;i&gt;ℰ&lt;/i&gt;">
</p>
<p align="center"><sub><b>Figure 2.1.</b> Spatial intelligence as a closed loop between an AI system <i>𝒮</i> and its environment <i>ℰ</i>. Perception writes observations into a world-centered spatial representation <i>ℛ</i><sub><i>𝒮</i></sub> maintained inside the system, reasoning elaborates the current state, prediction advances it under a candidate action, and embodied action reads it to act on the environment, whose response is observed in turn. Each module is labeled with its operator from Section 2.2.2.</sub></p>

**2026**

- [**Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

**2025**

- [**Embodied AI: From LLMs to World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.20021) <!-- 09-25 -->

---

<a name="sec-P2"></a>

# 🧱 Part II · Spatially Aware Representation: Building Blocks of Space

<p align="center">
  <img src="assets/part2.jpg" width="90%" alt="Representations of the same object in images, depth maps, point clouds, meshes, voxels, Gaussians, language and audio.">
</p>
<p align="center"><sub><b>Figure II.</b> Representations of the same object in images, depth maps, point clouds, meshes, voxels, Gaussians, language and audio.</sub></p>

<a name="sec-4"></a>

## 4. Single-Modal Spatial Representation

[Read Chapter 4](https://spatial-agi.github.io/read/chapter-4/) · [Chapter references](bib/chapters/04.md) · [本章中文清单](README.zh-CN.md#sec-4)

<a name="sec-4-1"></a>

### 4.1. 2D

<p align="center">
  <img src="assets/figures/fig-4-1.jpg" width="72%" alt="Figure 4.1 — The seven 2D representations of this section, all defined over the image grid Ω ⊂ ℝ&lt;sup&gt;2&lt;/sup&gt;: image/video, segmentation, depth,">
</p>
<p align="center"><sub><b>Figure 4.1.</b> The seven 2D representations of this section, all defined over the image grid Ω ⊂ ℝ<sup>2</sup>: image/video, segmentation, depth, surface normals, edges, optical flow, and keypoints.</sub></p>

**2022**

- [**Computer Vision: Algorithms and Applications, Second Edition** ![Paper][venue-book]](https://doi.org/10.1007/978-3-030-34372-9) <!-- 22 -->
- [**A ConvNet for the 2020s** ![Paper][venue-cvpr]](https://arxiv.org/abs/2201.03545) [![Star](https://img.shields.io/github/stars/facebookresearch/ConvNeXt.svg?style=social&label=Star)](https://github.com/facebookresearch/ConvNeXt) <!-- 01-22 -->

**2021**

- [**Video Swin Transformer** ![Paper][venue-cvpr]](https://arxiv.org/abs/2106.13230) [![Star](https://img.shields.io/github/stars/SwinTransformer/Video-Swin-Transformer.svg?style=social&label=Star)](https://github.com/SwinTransformer/Video-Swin-Transformer) <!-- 06-21 -->
- [**ViViT: A Video Vision Transformer** ![Paper][venue-iccv]](https://arxiv.org/abs/2103.15691) [![Star](https://img.shields.io/github/stars/google-research/scenic.svg?style=social&label=Star)](https://github.com/google-research/scenic) <!-- 03-21 -->

**2020**

- [**URVOS: Unified Referring Video Object Segmentation Network with a Large-Scale Benchmark** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58555-6_13) [![Star](https://img.shields.io/github/stars/skynbe/Refer-Youtube-VOS.svg?style=social&label=Star)](https://github.com/skynbe/Refer-Youtube-VOS) <!-- 20 -->
- [**An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale** ![Paper][venue-iclr]](https://arxiv.org/abs/2010.11929) [![Star](https://img.shields.io/github/stars/google-research/vision_transformer.svg?style=social&label=Star)](https://github.com/google-research/vision_transformer) <!-- 10-20 -->

**Before 2020**

- [**Panoptic Segmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1801.00868) [![Star](https://img.shields.io/github/stars/cocodataset/panopticapi.svg?style=social&label=Star)](https://github.com/cocodataset/panopticapi) <!-- 01-18 -->
- [**Stacked Hourglass Networks for Human Pose Estimation** ![Paper][venue-eccv]](https://arxiv.org/abs/1603.06937) <!-- 03-16 -->
- [**Learning Spatiotemporal Features with 3D Convolutional Networks** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2015.510) <!-- 15 -->
- [**FlowNet: Learning Optical Flow with Convolutional Networks** ![Paper][venue-iccv]](https://arxiv.org/abs/1504.06852) <!-- 04-15 -->
- [**Holistically-Nested Edge Detection** ![Paper][venue-iccv]](https://arxiv.org/abs/1504.06375) [![Star](https://img.shields.io/github/stars/s9xie/hed.svg?style=social&label=Star)](https://github.com/s9xie/hed) <!-- 04-15 -->
- [**Large-Scale Video Classification with Convolutional Neural Networks** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2014.223) <!-- 14 -->
- [**Predicting Depth, Surface Normals and Semantic Labels with a Common Multi-scale Convolutional Architecture** ![Paper][venue-iccv]](https://arxiv.org/abs/1411.4734) <!-- 11-14 -->
- [**Depth Map Prediction from a Single Image using a Multi-Scale Deep Network** ![Paper][venue-neurips]](https://arxiv.org/abs/1406.2283) <!-- 06-14 -->
- [**DeepPose: Human Pose Estimation via Deep Neural Networks** ![Paper][venue-cvpr]](https://arxiv.org/abs/1312.4659) <!-- 12-13 -->
- [**Distinctive Image Features from Scale-Invariant Keypoints** ![Paper][venue-ijcv]](https://doi.org/10.1023/B:VISI.0000029664.99615.94) <!-- 04 -->
- [**High Accuracy Optical Flow Estimation Based on a Theory for Warping** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-540-24673-2_3) <!-- 04 -->
- [**Gradient-based learning applied to document recognition** ![Paper][venue-proc.-ieee]](https://doi.org/10.1109/5.726791) <!-- 98 -->
- [**A Combined Corner and Edge Detector** ![Paper][venue-bmvc]](https://doi.org/10.5244/C.2.23) <!-- 88 -->
- [**A Computational Approach to Edge Detection** ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.1986.4767851) <!-- 86 -->
- [**Determining Optical Flow** ![Paper][venue-aij]](https://doi.org/10.1016/0004-3702%2881%2990024-2) <!-- 81 -->
- [**Photometric Method For Determining Surface Orientation From Multiple Images** ![Paper][venue-optical-engineering]](https://doi.org/10.1117/12.7972479) <!-- 80 -->

<a name="sec-4-2"></a>

### 4.2. 3D

**Before 2020**

- [**Learning Implicit Fields for Generative Shape Modeling** ![Paper][venue-cvpr]](https://arxiv.org/abs/1812.02822) [![Star](https://img.shields.io/github/stars/czq142857/implicit-decoder.svg?style=social&label=Star)](https://github.com/czq142857/implicit-decoder) <!-- 12-18 -->

<a name="sec-4-2-1"></a>

#### 4.2.1–4.2.4. RGB-D Images, Voxel Grids, Point Clouds and Meshes

<p align="center">
  <img src="assets/figures/fig-4-2.jpg" width="82%" alt="Figure 4.2 — Examples of 3D representations: RGB-D image, voxel grid, point cloud, triangle mesh, and a signed distance field (SDF) slice.">
</p>
<p align="center"><sub><b>Figure 4.2.</b> Examples of 3D representations: RGB-D image, voxel grid, point cloud, triangle mesh, and a signed distance field (SDF) slice.</sub></p>

**2025**

- [**Towards Affordance-Aware Robotic Dexterous Grasping with Human-like Priors** ![Paper][venue-aaai]](https://arxiv.org/abs/2508.08896) <!-- 08-25 -->

**Before 2020**

- [**DADA: Depth-Aware Domain Adaptation in Semantic Segmentation** ![Paper][venue-iccv]](https://arxiv.org/abs/1904.01886) [![Star](https://img.shields.io/github/stars/valeoai/DADA.svg?style=social&label=Star)](https://github.com/valeoai/DADA) <!-- 04-19 -->
- [**Lidar System Architectures and Circuits** ![Paper][venue-ieee-commun-mag]](https://doi.org/10.1109/MCOM.2017.1700030) <!-- 17 -->
- [**PointNet++: Deep Hierarchical Feature Learning on Point Sets in a Metric Space** ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2017/hash/d8bf84be3800d12f74d8b05e9b89836f-Abstract.html) [![Star](https://img.shields.io/github/stars/charlesq34/pointnet2.svg?style=social&label=Star)](https://github.com/charlesq34/pointnet2) <!-- 17 -->
- [**3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation** ![Paper][venue-miccai]](https://arxiv.org/abs/1606.06650) <!-- 06-16 -->
- [**R-FCN: Object Detection via Region-based Fully Convolutional Networks** ![Paper][venue-neurips]](https://arxiv.org/abs/1605.06409) [![Star](https://img.shields.io/github/stars/daijifeng001/R-FCN.svg?style=social&label=Star)](https://github.com/daijifeng001/R-FCN) <!-- 05-16 -->
- [**Indoor Semantic Segmentation using depth information** ![Paper][venue-arxiv]](https://arxiv.org/abs/1301.3572) <!-- 01-13 -->
- [**Robotic Grasping of Novel Objects** ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2006/hash/22722a343513ed45f14905eb07621686-Abstract.html) <!-- 06 -->

<a name="sec-4-2-5"></a>

#### 4.2.5–4.2.8. Implicit Representations, Neural Radiance Fields, 3D Gaussian Splatting and Hybrid Methods

<p align="center">
  <img src="assets/figures/fig-4-3.jpg" width="82%" alt="Figure 4.3 — Neural and hybrid 3D representations: (a) NeRF, (b) 3DGS, and (c) hybrid methods (DMTet and Tri-plane).">
</p>
<p align="center"><sub><b>Figure 4.3.</b> Neural and hybrid 3D representations: (a) NeRF, (b) 3DGS, and (c) hybrid methods (DMTet and Tri-plane).</sub></p>

**2023**

- [**Scaffold-GS: Structured 3D Gaussians for View-Adaptive Rendering** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.00109) [![Star](https://img.shields.io/github/stars/city-super/Scaffold-GS.svg?style=social&label=Star)](https://github.com/city-super/Scaffold-GS) <!-- 11-23 -->
- [**3D Gaussian Splatting for Real-Time Radiance Field Rendering** ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->
- [**Zip-NeRF: Anti-Aliased Grid-Based Neural Radiance Fields** ![Paper][venue-iccv]](https://arxiv.org/abs/2304.06706) [![Star](https://img.shields.io/github/stars/jonbarron/camp_zipnerf.svg?style=social&label=Star)](https://github.com/jonbarron/camp_zipnerf) <!-- 04-23 -->

**2022**

- [**Differentiable signed distance function rendering** ![Paper][venue-tog]](https://doi.org/10.1145/3528223.3530139) <!-- 22 -->
- [**MultiNeRF: A Code Release for Mip-NeRF 360, Ref-NeRF, and RawNeRF** ![Paper][venue-paper]](https://github.com/google-research/multinerf) <!-- 22 -->
- [**PointNeXt: Revisiting PointNet++ with Improved Training and Scaling Strategies** ![Paper][venue-neurips]](https://arxiv.org/abs/2206.04670) [![Star](https://img.shields.io/github/stars/guochengqian/PointNeXt.svg?style=social&label=Star)](https://github.com/guochengqian/PointNeXt) <!-- 06-22 -->
- [**Instant neural graphics primitives with a multiresolution hash encoding** ![Paper][venue-tog]](https://arxiv.org/abs/2201.05989) [![Star](https://img.shields.io/github/stars/NVlabs/instant-ngp.svg?style=social&label=Star)](https://github.com/NVlabs/instant-ngp) <!-- 01-22 -->

**2021**

- [**Point Transformer** ![Paper][venue-iccv]](https://doi.org/10.1109/iccv48922.2021.01595) <!-- 21 -->
- [**Efficient Geometry-aware 3D Generative Adversarial Networks** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.07945) [![Star](https://img.shields.io/github/stars/NVlabs/eg3d.svg?style=social&label=Star)](https://github.com/NVlabs/eg3d) <!-- 12-21 -->
- [**Deep Marching Tetrahedra: a Hybrid Representation for High-Resolution 3D Shape Synthesis** ![Paper][venue-neurips]](https://arxiv.org/abs/2111.04276) <!-- 11-21 -->
- [**Mip-NeRF: A Multiscale Representation for Anti-Aliasing Neural Radiance Fields** ![Paper][venue-iccv]](https://arxiv.org/abs/2103.13415) [![Star](https://img.shields.io/github/stars/google/mipnerf.svg?style=social&label=Star)](https://github.com/google/mipnerf) <!-- 03-21 -->

**2020**

- [**NeRF: representing scenes as neural radiance fields for view synthesis** ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**Before 2020**

- [**Soft Rasterizer: A Differentiable Renderer for Image-Based 3D Reasoning** ![Paper][venue-iccv]](https://arxiv.org/abs/1904.01786) [![Star](https://img.shields.io/github/stars/ShichenLiu/SoftRas.svg?style=social&label=Star)](https://github.com/ShichenLiu/SoftRas) <!-- 04-19 -->
- [**DeepSDF: Learning Continuous Signed Distance Functions for Shape Representation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.05103) <!-- 01-19 -->
- [**Occupancy Networks: Learning 3D Reconstruction in Function Space** ![Paper][venue-cvpr]](https://arxiv.org/abs/1812.03828) [![Star](https://img.shields.io/github/stars/autonomousvision/occupancy_networks.svg?style=social&label=Star)](https://github.com/autonomousvision/occupancy_networks) <!-- 12-18 -->
- [**MeshCNN: a network with an edge** ![Paper][venue-tog]](https://arxiv.org/abs/1809.05910) [![Star](https://img.shields.io/github/stars/ranahanocka/MeshCNN.svg?style=social&label=Star)](https://github.com/ranahanocka/MeshCNN) <!-- 09-18 -->
- [**AtlasNet: A Papier-Mâché Approach to Learning 3D Surface Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1802.05384) [![Star](https://img.shields.io/github/stars/ThibaultGROUEIX/AtlasNet.svg?style=social&label=Star)](https://github.com/ThibaultGROUEIX/AtlasNet) <!-- 02-18 -->
- [**Octree Generating Networks: Efficient Convolutional Architectures for High-resolution 3D Outputs** ![Paper][venue-iccv]](https://arxiv.org/abs/1703.09438) [![Star](https://img.shields.io/github/stars/lmb-freiburg/ogn.svg?style=social&label=Star)](https://github.com/lmb-freiburg/ogn) <!-- 03-17 -->
- [**SemanticFusion: Dense 3D semantic mapping with convolutional neural networks** ![Paper][venue-icra]](https://arxiv.org/abs/1609.05130) <!-- 09-16 -->
- [**VoxNet: A 3D Convolutional Neural Network for real-time object recognition** ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2015.7353481) <!-- 15 -->
- [**Marching cubes: a high resolution 3D surface construction algorithm** ![Paper][venue-paper]](https://doi.org/10.1145/280811.281026) <!-- 98 -->

<a name="sec-4-3"></a>

### 4.3. 4D

<p align="center">
  <img src="assets/figures/fig-4-4.jpg" width="82%" alt="Figure 4.4 — Five 4D representations, each a 3D primitive evolving over time: (a) RGBD video, (b) 4D point cloud, (c) deformable mesh, (d) dyna">
</p>
<p align="center"><sub><b>Figure 4.4.</b> Five 4D representations, each a 3D primitive evolving over time: (a) RGBD video, (b) 4D point cloud, (c) deformable mesh, (d) dynamic NeRF, and (e) deformable 3DGS.</sub></p>

**2025**

- [**Gaussian Variation Field Diffusion for High-Fidelity Video-to-4D Synthesis** ![Paper][venue-iccv]](https://arxiv.org/abs/2507.23785) <!-- 07-25 -->
- [**Video Depth Anything: Consistent Depth Estimation for Super-Long Videos** ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.12375) [![Star](https://img.shields.io/github/stars/DepthAnything/Video-Depth-Anything.svg?style=social&label=Star)](https://github.com/DepthAnything/Video-Depth-Anything) <!-- 01-25 -->

**2024**

- [**MegaSaM: Accurate, Fast and Robust Structure and Motion from Casual Dynamic Videos** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.04463) [![Star](https://img.shields.io/github/stars/mega-sam/mega-sam.svg?style=social&label=Star)](https://github.com/mega-sam/mega-sam) <!-- 12-24 -->
- [**DepthCrafter: Generating Consistent Long Depth Sequences for Open-world Videos** ![Paper][venue-cvpr]](https://arxiv.org/abs/2409.02095) [![Star](https://img.shields.io/github/stars/Tencent/DepthCrafter.svg?style=social&label=Star)](https://github.com/Tencent/DepthCrafter) <!-- 09-24 -->
- [**Motion2VecSets: 4D Latent Vector Set Diffusion for Non-Rigid Shape Reconstruction and Tracking** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.06614) <!-- 01-24 -->

**2023**

- [**Neural Video Depth Stabilizer** ![Paper][venue-iccv]](https://openaccess.thecvf.com/content/ICCV2023/html/Wang_Neural_Video_Depth_Stabilizer_ICCV_2023_paper.html) [![Star](https://img.shields.io/github/stars/RaymondWang987/NVDS.svg?style=social&label=Star)](https://github.com/RaymondWang987/NVDS) <!-- 23 -->

**2021**

- [**Dynamic View Synthesis from Dynamic Monocular Video** ![Paper][venue-iccv]](https://arxiv.org/abs/2105.06468) <!-- 05-21 -->

**Before 2020**

- [**Poisson surface reconstruction** ![Paper][venue-sgp]](https://doi.org/10.2312/SGP/SGP06/061-070) <!-- 06 -->

<a name="sec-4-4"></a>

### 4.4. Language

<p align="center">
  <img src="assets/figures/fig-4-5.jpg" width="82%" alt="Figure 4.5 — Spatial information implicit in language-only representations.">
</p>
<p align="center"><sub><b>Figure 4.5.</b> Spatial information implicit in language-only representations.</sub></p>

**2022**

- [**Mapping language models to grounded conceptual spaces** ![Paper][venue-iclr]](https://iclr.cc/virtual/2022/poster/5992) <!-- 22 -->
- [**Probing Classifiers: Promises, Shortcomings, and Advances** ![Paper][venue-cl]](https://doi.org/10.1162/coli_a_00422) <!-- 22 -->
- [**Emergent World Representations: Exploring a Sequence Model Trained on a Synthetic Task** ![Paper][venue-iclr]](https://arxiv.org/abs/2210.13382) [![Star](https://img.shields.io/github/stars/likenneth/othello_world.svg?style=social&label=Star)](https://github.com/likenneth/othello_world) <!-- 10-22 -->
- [**Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models** ![Paper][venue-tmlr]](https://arxiv.org/abs/2206.04615) [![Star](https://img.shields.io/github/stars/google/BIG-bench.svg?style=social&label=Star)](https://github.com/google/BIG-bench) <!-- 06-22 -->

**2021**

- [**Acquisition of Chess Knowledge in AlphaZero** ![Paper][venue-arxiv]](https://arxiv.org/abs/2111.09259) <!-- 11-21 -->
- [**Can Language Models Encode Perceptual Structure Without Grounding? A Case Study in Color** ![Paper][venue-conll]](https://arxiv.org/abs/2109.06129) <!-- 09-21 -->
- [**Implicit Representations of Meaning in Neural Language Models** ![Paper][venue-acl]](https://arxiv.org/abs/2106.00737) [![Star](https://img.shields.io/github/stars/belindal/state-probes.svg?style=social&label=Star)](https://github.com/belindal/state-probes) <!-- 06-21 -->
- [**Chess as a Testbed for Language Model State Tracking** ![Paper][venue-aaai]](https://arxiv.org/abs/2102.13249) [![Star](https://img.shields.io/github/stars/shtoshni/learning-chess-blindfolded.svg?style=social&label=Star)](https://github.com/shtoshni/learning-chess-blindfolded) <!-- 02-21 -->

**Before 2020**

- [**A Structural Probe for Finding Syntax in Word Representations** ![Paper][venue-naacl]](https://aclanthology.org/N19-1419/) [![Star](https://img.shields.io/github/stars/john-hewitt/structural-probes.svg?style=social&label=Star)](https://github.com/john-hewitt/structural-probes) <!-- 19 -->
- [**Language Models are Unsupervised Multitask Learners** ![Paper][venue-paper]](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) <!-- 19 -->
- [**Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer** ![Paper][venue-jmlr]](https://arxiv.org/abs/1910.10683) <!-- 10-19 -->
- [**RoBERTa: A Robustly Optimized BERT Pretraining Approach** ![Paper][venue-arxiv]](https://arxiv.org/abs/1907.11692) [![Star](https://img.shields.io/github/stars/facebookresearch/fairseq.svg?style=social&label=Star)](https://github.com/facebookresearch/fairseq) <!-- 07-19 -->
- [**XLNet: Generalized Autoregressive Pretraining for Language Understanding** ![Paper][venue-neurips]](https://arxiv.org/abs/1906.08237) [![Star](https://img.shields.io/github/stars/zihangdai/xlnet.svg?style=social&label=Star)](https://github.com/zihangdai/xlnet) <!-- 06-19 -->
- [**BERT Rediscovers the Classical NLP Pipeline** ![Paper][venue-acl]](https://arxiv.org/abs/1905.05950) <!-- 05-19 -->
- [**A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play** ![Paper][venue-science]](https://doi.org/10.1126/science.aar6404) <!-- 18 -->
- [**Understanding intermediate layers using linear classifier probes** ![Paper][venue-iclr]](https://arxiv.org/abs/1610.01644) <!-- 10-16 -->

<a name="sec-4-5"></a>

### 4.5. Audio

<p align="center">
  <img src="assets/figures/fig-4-6.jpg" width="82%" alt="Figure 4.6 — Three families of acoustic spatial cues: binaural cues (ITD, ILD), monaural spectral cues (direction-dependent filtering by torso,">
</p>
<p align="center"><sub><b>Figure 4.6.</b> Three families of acoustic spatial cues: binaural cues (ITD, ILD), monaural spectral cues (direction-dependent filtering by torso, head, and pinnae, summarized by the HRTF), and environmental reverberation (room impulse response).</sub></p>

**2025**

- [**OWL : Geometry-Aware Spatial Reasoning for Audio Large Language Models** ![Paper][venue-iclr]](https://arxiv.org/abs/2509.26140) <!-- 09-25 -->
- [**GRAM: Spatial general-purpose audio representation models for real-world applications** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.00934) <!-- 06-25 -->

**2024**

- [**BAT: Learning to Reason about Spatial Sounds with Large Language Models** ![Paper][venue-icml]](https://arxiv.org/abs/2402.01591) <!-- 02-24 -->

**2022**

- [**SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning** ![Paper][venue-neurips]](https://arxiv.org/abs/2206.08312) [![Star](https://img.shields.io/github/stars/facebookresearch/sound-spaces.svg?style=social&label=Star)](https://github.com/facebookresearch/sound-spaces) <!-- 06-22 -->

**2020**

- [**Learning Representations from Audio-Visual Spatial Alignment** ![Paper][venue-neurips]](https://arxiv.org/abs/2011.01819) <!-- 11-20 -->
- [**Self-supervised Learning of Audio-Visual Objects from Video** ![Paper][venue-eccv]](https://arxiv.org/abs/2008.04237) <!-- 08-20 -->

**Before 2020**

- [**Ambisonics: A Practical 3D Audio Theory for Recording, Studio Production, Sound Reinforcement, and Virtual Reality** ![Paper][venue-book]](https://doi.org/10.1007/978-3-030-17207-7) <!-- 19 -->
- [**Room Acoustics** ![Paper][venue-book]](https://doi.org/10.1201/9781315372150) <!-- 16 -->
- [**Listener weighting of cues for lateral angle: The duplex theory of sound localization revisited** ![Paper][venue-paper]](https://doi.org/10.1121/1.1471898) <!-- 02 -->
- [**Spatial Hearing: The Psychophysics of Human Sound Localization** ![Paper][venue-book]](https://doi.org/10.7551/mitpress/6391.001.0001) <!-- 96 -->
- [**Headphone simulation of free-field listening. I: Stimulus synthesis** ![Paper][venue-paper]](https://doi.org/10.1121/1.397557) <!-- 89 -->

<a name="sec-4-6"></a>

### 4.6. Domain-Specific Representations

**Before 2020**

- [**3D Scene Graph: A Structure for Unified Semantics, 3D Space, and Camera** ![Paper][venue-iccv]](https://arxiv.org/abs/1910.02527) [![Star](https://img.shields.io/github/stars/StanfordVL/3DSceneGraph.svg?style=social&label=Star)](https://github.com/StanfordVL/3DSceneGraph) <!-- 10-19 -->
- [**6-DOF GraspNet: Variational Grasp Generation for Object Manipulation** ![Paper][venue-iccv]](https://arxiv.org/abs/1905.10520) [![Star](https://img.shields.io/github/stars/NVlabs/6dof-graspnet.svg?style=social&label=Star)](https://github.com/NVlabs/6dof-graspnet) <!-- 05-19 -->
- [**Habitat: A Platform for Embodied AI Research** ![Paper][venue-iccv]](https://arxiv.org/abs/1904.01201) [![Star](https://img.shields.io/github/stars/facebookresearch/habitat-sim.svg?style=social&label=Star)](https://github.com/facebookresearch/habitat-sim) <!-- 04-19 -->
- [**Dense Object Nets: Learning Dense Visual Object Descriptors By and For Robotic Manipulation** ![Paper][venue-corl]](https://arxiv.org/abs/1806.08756) [![Star](https://img.shields.io/github/stars/RobotLocomotion/pytorch-dense-correspondence.svg?style=social&label=Star)](https://github.com/RobotLocomotion/pytorch-dense-correspondence) <!-- 06-18 -->
- [**BundleFusion: Real-Time Globally Consistent 3D Reconstruction Using On-the-Fly Surface Reintegration** ![Paper][venue-tog]](https://arxiv.org/abs/1604.01093) <!-- 04-16 -->
- [**SMPL: A Skinned Multi-Person Linear Model** ![Paper][venue-tog]](https://doi.org/10.1145/2816795.2818013) <!-- 15 -->
- [**U-Net: Convolutional Networks for Biomedical Image Segmentation** ![Paper][venue-miccai]](https://arxiv.org/abs/1505.04597) <!-- 05-15 -->
- [**OctoMap: an efficient probabilistic 3D mapping framework based on octrees** ![Paper][venue-autonomous-robots]](https://doi.org/10.1007/s10514-012-9321-0) <!-- 13 -->
- [**KinectFusion: Real-time dense surface mapping and tracking** ![Paper][venue-ismar]](https://doi.org/10.1109/ISMAR.2011.6092378) <!-- 11 -->
- [**A Volumetric Method for Building Complex Models from Range Images** ![Paper][venue-siggraph]](https://doi.org/10.1145/237170.237269) <!-- 96 -->
- [**High resolution maps from wide angle sonar** ![Paper][venue-icra]](https://doi.org/10.1109/ROBOT.1985.1087316) <!-- 85 -->

<a name="sec-5"></a>

## 5. Cross-Modal Spatial Representation

[Read Chapter 5](https://spatial-agi.github.io/read/chapter-5/) · [Chapter references](bib/chapters/05.md) · [本章中文清单](README.zh-CN.md#sec-5)

<a name="sec-5-1"></a>

### 5.1. Overview

**2023**

- [**Quantifying & Modeling Multimodal Interactions: An Information Decomposition Framework** ![Paper][venue-neurips]](https://doi.org/10.52202/075280-1192) [![Star](https://img.shields.io/github/stars/pliang279/PID.svg?style=social&label=Star)](https://github.com/pliang279/PID) <!-- 23 -->

**2022**

- [**Foundations and Trends in Multimodal Machine Learning: Principles, Challenges, and Open Questions** ![Paper][venue-paper]](https://arxiv.org/abs/2209.03430) <!-- 09-22 -->

**2021**

- [**MultiBench: Multiscale Benchmarks for Multimodal Representation Learning** ![Paper][venue-neurips]](https://arxiv.org/abs/2107.07502) [![Star](https://img.shields.io/github/stars/pliang279/MultiBench.svg?style=social&label=Star)](https://github.com/pliang279/MultiBench) <!-- 07-21 -->

**Before 2020**

- [**Multimodal Machine Learning: A Survey and Taxonomy** ![Paper][venue-tpami]](https://arxiv.org/abs/1705.09406) <!-- 05-17 -->

<a name="sec-5-2"></a>

### 5.2. 2D-text

**2022**

- [**Image as a Foreign Language: BEIT Pretraining for Vision and Vision-Language Tasks** ![Paper][venue-cvpr]](https://arxiv.org/abs/2208.10442) [![Star](https://img.shields.io/github/stars/microsoft/unilm.svg?style=social&label=Star)](https://github.com/microsoft/unilm/tree/master/beit3) <!-- 08-22 -->
- [**CoCa: Contrastive Captioners are Image-Text Foundation Models** ![Paper][venue-tmlr]](https://arxiv.org/abs/2205.01917) <!-- 05-22 -->
- [**GIT: A Generative Image-to-text Transformer for Vision and Language** ![Paper][venue-tmlr]](https://arxiv.org/abs/2205.14100) [![Star](https://img.shields.io/github/stars/microsoft/GenerativeImage2Text.svg?style=social&label=Star)](https://github.com/microsoft/GenerativeImage2Text) <!-- 05-22 -->
- [**GroupViT: Semantic Segmentation Emerges from Text Supervision** ![Paper][venue-cvpr]](https://arxiv.org/abs/2202.11094) [![Star](https://img.shields.io/github/stars/NVlabs/GroupViT.svg?style=social&label=Star)](https://github.com/NVlabs/GroupViT) <!-- 02-22 -->
- [**BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation** ![Paper][venue-icml]](https://arxiv.org/abs/2201.12086) [![Star](https://img.shields.io/github/stars/salesforce/BLIP.svg?style=social&label=Star)](https://github.com/salesforce/BLIP) <!-- 01-22 -->

**2021**

- [**DenseCLIP: Language-Guided Dense Prediction with Context-Aware Prompting** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.01518) [![Star](https://img.shields.io/github/stars/raoyongming/DenseCLIP.svg?style=social&label=Star)](https://github.com/raoyongming/DenseCLIP) <!-- 12-21 -->
- [**Grounded Language-Image Pre-training** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.03857) [![Star](https://img.shields.io/github/stars/microsoft/GLIP.svg?style=social&label=Star)](https://github.com/microsoft/GLIP) <!-- 12-21 -->
- [**RegionCLIP: Region-based Language-Image Pretraining** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.09106) [![Star](https://img.shields.io/github/stars/microsoft/RegionCLIP.svg?style=social&label=Star)](https://github.com/microsoft/RegionCLIP) <!-- 12-21 -->
- [**FILIP: Fine-grained Interactive Language-Image Pre-Training** ![Paper][venue-iclr]](https://arxiv.org/abs/2111.07783) <!-- 11-21 -->
- [**LiT: Zero-Shot Transfer with Locked-image text Tuning** ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.07991) [![Star](https://img.shields.io/github/stars/google-research/big_vision.svg?style=social&label=Star)](https://github.com/google-research/big_vision) <!-- 11-21 -->
- [**Multi-Grained Vision Language Pre-Training: Aligning Texts with Visual Concepts** ![Paper][venue-icml]](https://arxiv.org/abs/2111.08276) [![Star](https://img.shields.io/github/stars/zengyan-97/X-VLM.svg?style=social&label=Star)](https://github.com/zengyan-97/X-VLM) <!-- 11-21 -->
- [**VLMo: Unified Vision-Language Pre-Training with Mixture-of-Modality-Experts** ![Paper][venue-neurips]](https://arxiv.org/abs/2111.02358) [![Star](https://img.shields.io/github/stars/microsoft/unilm.svg?style=social&label=Star)](https://github.com/microsoft/unilm/tree/master/vlmo) <!-- 11-21 -->
- [**SimVLM: Simple Visual Language Model Pretraining with Weak Supervision** ![Paper][venue-iclr]](https://arxiv.org/abs/2108.10904) <!-- 08-21 -->
- [**Align before Fuse: Vision and Language Representation Learning with Momentum Distillation** ![Paper][venue-neurips]](https://arxiv.org/abs/2107.07651) [![Star](https://img.shields.io/github/stars/salesforce/ALBEF.svg?style=social&label=Star)](https://github.com/salesforce/ALBEF) <!-- 07-21 -->
- [**Scaling Up Visual and Vision-Language Representation Learning With Noisy Text Supervision** ![Paper][venue-icml]](https://arxiv.org/abs/2102.05918) <!-- 02-21 -->
- [**Learning Transferable Visual Models From Natural Language Supervision** ![Paper][venue-icml]](https://arxiv.org/abs/2103.00020) [![Star](https://img.shields.io/github/stars/OpenAI/CLIP.svg?style=social&label=Star)](https://github.com/OpenAI/CLIP) <!-- 02-21 -->

**2020**

- [**UNITER: UNiversal Image-TExt Representation Learning** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58577-8_7) [![Star](https://img.shields.io/github/stars/ChenRocks/UNITER.svg?style=social&label=Star)](https://github.com/ChenRocks/UNITER) <!-- 20 -->
- [**Oscar: Object-Semantics Aligned Pre-training for Vision-Language Tasks** ![Paper][venue-eccv]](https://arxiv.org/abs/2004.06165) [![Star](https://img.shields.io/github/stars/microsoft/Oscar.svg?style=social&label=Star)](https://github.com/microsoft/Oscar) <!-- 04-20 -->

**Before 2020**

- [**LXMERT: Learning Cross-Modality Encoder Representations from Transformers** ![Paper][venue-emnlp]](https://arxiv.org/abs/1908.07490) [![Star](https://img.shields.io/github/stars/airsplay/lxmert.svg?style=social&label=Star)](https://github.com/airsplay/lxmert) <!-- 08-19 -->
- [**ViLBERT: Pretraining Task-Agnostic Visiolinguistic Representations for Vision-and-Language Tasks** ![Paper][venue-neurips]](https://arxiv.org/abs/1908.02265) <!-- 08-19 -->

<a name="sec-5-3"></a>

### 5.3. 3D-text

**2023**

- [**ULIP: Learning a Unified Representation of Language, Images, and Point Clouds for 3D Understanding** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.00120) [![Star](https://img.shields.io/github/stars/salesforce/ULIP.svg?style=social&label=Star)](https://github.com/salesforce/ULIP) <!-- 23 -->
- [**LangSplat: 3D Language Gaussian Splatting** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.16084) [![Star](https://img.shields.io/github/stars/minghanqin/LangSplat.svg?style=social&label=Star)](https://github.com/minghanqin/LangSplat) <!-- 12-23 -->
- [**3D-VisTA: Pre-trained Transformer for 3D Vision and Text Alignment** ![Paper][venue-iccv]](https://arxiv.org/abs/2308.04352) <!-- 08-23 -->
- [**OpenShape: Scaling Up 3D Shape Representation Towards Open-World Understanding** ![Paper][venue-neurips]](https://arxiv.org/abs/2305.10764) [![Star](https://img.shields.io/github/stars/Colin97/OpenShape_code.svg?style=social&label=Star)](https://github.com/Colin97/OpenShape_code) <!-- 05-23 -->
- [**NS3D: Neuro-Symbolic Grounding of 3D Objects and Relations** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.13483) <!-- 03-23 -->

**2022**

- [**CLIP-Fields: Weakly Supervised Semantic Fields for Robotic Memory** ![Paper][venue-rss]](https://arxiv.org/abs/2210.05663) [![Star](https://img.shields.io/github/stars/clip-fields/clip-fields.github.io.svg?style=social&label=Star)](https://github.com/clip-fields/clip-fields.github.io) <!-- 10-22 -->
- [**CLIP2Point: Transfer CLIP to Point Cloud Classification with Image-Depth Pre-Training** ![Paper][venue-iccv]](https://arxiv.org/abs/2210.01055) [![Star](https://img.shields.io/github/stars/tyhuang0428/CLIP2Point.svg?style=social&label=Star)](https://github.com/tyhuang0428/CLIP2Point) <!-- 10-22 -->

**2021**

- [**Bottom Up Top Down Detection Transformers for Language Grounding in Images and Point Clouds** ![Paper][venue-eccv]](https://arxiv.org/abs/2112.08879) [![Star](https://img.shields.io/github/stars/nickgkan/butd_detr.svg?style=social&label=Star)](https://github.com/nickgkan/butd_detr) <!-- 12-21 -->
- [**PointCLIP: Point Cloud Understanding by CLIP** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.02413) [![Star](https://img.shields.io/github/stars/ZrrSkywalker/PointCLIP.svg?style=social&label=Star)](https://github.com/ZrrSkywalker/PointCLIP) <!-- 12-21 -->
- [**InstanceRefer: Cooperative Holistic Understanding for Visual Grounding on Point Clouds through Instance Multi-level Contextual Referring** ![Paper][venue-iccv]](https://arxiv.org/abs/2103.01128) [![Star](https://img.shields.io/github/stars/CurryYuan/InstanceRefer.svg?style=social&label=Star)](https://github.com/CurryYuan/InstanceRefer) <!-- 03-21 -->

**Before 2020**

- [**Representation Learning with Contrastive Predictive Coding** ![Paper][venue-arxiv]](https://arxiv.org/abs/1807.03748) <!-- 07-18 -->

<a name="sec-5-4"></a>

### 5.4. Audio-text

**2022**

- [**BEATs: Audio Pre-Training with Acoustic Tokenizers** ![Paper][venue-icml]](https://arxiv.org/abs/2212.09058) [![Star](https://img.shields.io/github/stars/microsoft/unilm.svg?style=social&label=Star)](https://github.com/microsoft/unilm/tree/master/beats) <!-- 12-22 -->
- [**Large-Scale Contrastive Language-Audio Pretraining with Feature Fusion and Keyword-to-Caption Augmentation** ![Paper][venue-icassp]](https://arxiv.org/abs/2211.06687) [![Star](https://img.shields.io/github/stars/LAION-AI/CLAP.svg?style=social&label=Star)](https://github.com/LAION-AI/CLAP) <!-- 11-22 -->
- [**Masked Autoencoders that Listen** ![Paper][venue-neurips]](https://arxiv.org/abs/2207.06405) [![Star](https://img.shields.io/github/stars/facebookresearch/AudioMAE.svg?style=social&label=Star)](https://github.com/facebookresearch/AudioMAE) <!-- 07-22 -->
- [**CLAP Learning Audio Concepts from Natural Language Supervision** ![Paper][venue-icassp]](https://arxiv.org/abs/2206.04769) <!-- 06-22 -->
- [**MAE-AST: Masked Autoencoding Audio Spectrogram Transformer** ![Paper][venue-interspeech]](https://arxiv.org/abs/2203.16691) [![Star](https://img.shields.io/github/stars/AlanBaade/MAE-AST-Public.svg?style=social&label=Star)](https://github.com/AlanBaade/MAE-AST-Public) <!-- 03-22 -->
- [**HTS-AT: A Hierarchical Token-Semantic Audio Transformer for Sound Classification and Detection** ![Paper][venue-icassp]](https://arxiv.org/abs/2202.00874) [![Star](https://img.shields.io/github/stars/RetroCirce/HTS-Audio-Transformer.svg?style=social&label=Star)](https://github.com/RetroCirce/HTS-Audio-Transformer) <!-- 02-22 -->

**2021**

- [**Efficient Training of Audio Transformers with Patchout** ![Paper][venue-interspeech]](https://arxiv.org/abs/2110.05069) [![Star](https://img.shields.io/github/stars/kkoutini/PaSST.svg?style=social&label=Star)](https://github.com/kkoutini/PaSST) <!-- 10-21 -->
- [**SSAST: Self-Supervised Audio Spectrogram Transformer** ![Paper][venue-aaai]](https://arxiv.org/abs/2110.09784) [![Star](https://img.shields.io/github/stars/YuanGongND/ssast.svg?style=social&label=Star)](https://github.com/YuanGongND/ssast) <!-- 10-21 -->
- [**Wav2CLIP: Learning Robust Audio Representations from Clip** ![Paper][venue-icassp]](https://arxiv.org/abs/2110.11499) [![Star](https://img.shields.io/github/stars/descriptinc/lyrebird-wav2clip.svg?style=social&label=Star)](https://github.com/descriptinc/lyrebird-wav2clip) <!-- 10-21 -->
- [**Audioclip: Extending Clip to Image, Text and Audio** ![Paper][venue-icassp]](https://arxiv.org/abs/2106.13043) [![Star](https://img.shields.io/github/stars/AndreyGuzhov/AudioCLIP.svg?style=social&label=Star)](https://github.com/AndreyGuzhov/AudioCLIP) <!-- 06-21 -->
- [**AST: Audio Spectrogram Transformer** ![Paper][venue-interspeech]](https://arxiv.org/abs/2104.01778) [![Star](https://img.shields.io/github/stars/YuanGongND/ast.svg?style=social&label=Star)](https://github.com/YuanGongND/ast) <!-- 04-21 -->

<a name="sec-5-5"></a>

### 5.5. Vision-vision

**2023**

- [**Distilled Feature Fields Enable Few-Shot Language-Guided Manipulation** ![Paper][venue-corl]](https://arxiv.org/abs/2308.07931) [![Star](https://img.shields.io/github/stars/f3rm/f3rm.svg?style=social&label=Star)](https://github.com/f3rm/f3rm) <!-- 07-23 -->
- [**ImageBind One Embedding Space to Bind Them All** ![Paper][venue-cvpr]](https://arxiv.org/abs/2305.05665) [![Star](https://img.shields.io/github/stars/facebookresearch/ImageBind.svg?style=social&label=Star)](https://github.com/facebookresearch/ImageBind) <!-- 05-23 -->
- [**FeatureNeRF: Learning Generalizable NeRFs by Distilling Foundation Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.12786) [![Star](https://img.shields.io/github/stars/jianglongye/featurenerf.svg?style=social&label=Star)](https://github.com/jianglongye/featurenerf) <!-- 03-23 -->

**2021**

- [**NeuralRecon: Real-Time Coherent 3D Reconstruction From Monocular Video** ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00681) [![Star](https://img.shields.io/github/stars/zju3dv/NeuralRecon.svg?style=social&label=Star)](https://github.com/zju3dv/NeuralRecon) <!-- 04-21 -->

**Before 2020**

- [**The Sound of Pixels** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-01246-5_35) [![Star](https://img.shields.io/github/stars/hangzhaomit/Sound-of-Pixels.svg?style=social&label=Star)](https://github.com/hangzhaomit/Sound-of-Pixels) <!-- 18 -->
- [**Look, Listen and Learn** ![Paper][venue-iccv]](https://arxiv.org/abs/1705.08168) <!-- 05-17 -->
- [**ORB-SLAM2: An Open-Source SLAM System for Monocular, Stereo, and RGB-D Cameras** ![Paper][venue-t--ro]](https://arxiv.org/abs/1610.06475) <!-- 10-16 -->
- [**ElasticFusion: Dense SLAM Without A Pose Graph** ![Paper][venue-rss]](https://doi.org/10.15607/RSS.2015.XI.001) <!-- 15 -->

---

<a name="sec-P3"></a>

# 🧠 Part III · Spatial Intelligence: From Perception to Generation

<p align="center">
  <img src="assets/part3.jpg" width="90%" alt="Perception, reasoning and generation in a task that requires moving a cup around an obstacle.">
</p>
<p align="center"><sub><b>Figure III.</b> Perception, reasoning and generation in a task that requires moving a cup around an obstacle.</sub></p>

<a name="sec-6"></a>

## 6. Spatial Perception

[Read Chapter 6](https://spatial-agi.github.io/read/chapter-6/) · [Chapter references](bib/chapters/06.md) · [本章中文清单](README.zh-CN.md#sec-6)

<a name="sec-6-1"></a>

### 6.1. Spatial Entity Recognition

<a name="sec-6-1-1"></a>

#### 6.1.1. Object Detection

<p align="center">
  <img src="assets/figures/fig-6-1.jpg" width="72%" alt="Figure 6.1 — 2D object detection: each detected instance is a tuple (&lt;i&gt;c&lt;/i&gt;&lt;sub&gt;&lt;i&gt;i&lt;/i&gt;&lt;/sub&gt;, &lt;i&gt;b&lt;/i&gt;&lt;sub&gt;&lt;i&gt;i&lt;/i&gt;&lt;/sub&gt;, &lt;i&gt;s&lt;/i&gt;&lt;sub&gt;&lt;i&gt;">
</p>
<p align="center"><sub><b>Figure 6.1.</b> 2D object detection: each detected instance is a tuple (<i>c</i><sub><i>i</i></sub>, <i>b</i><sub><i>i</i></sub>, <i>s</i><sub><i>i</i></sub>) of class, bounding box, and confidence score (top), and the progression of detector families with representative methods under each (bottom).</sub></p>

**2024**

- [**YOLOv10: Real-Time End-to-End Object Detection** ![Paper][venue-neurips]](https://arxiv.org/abs/2405.14458) [![Star](https://img.shields.io/github/stars/THU-MIG/yolov10.svg?style=social&label=Star)](https://github.com/THU-MIG/yolov10) <!-- 05-24 -->
- [**YOLO-World: Real-Time Open-Vocabulary Object Detection** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.17270) [![Star](https://img.shields.io/github/stars/AILab-CVC/YOLO-World.svg?style=social&label=Star)](https://github.com/AILab-CVC/YOLO-World) <!-- 01-24 -->

**2023**

- [**DETRs Beat YOLOs on Real-time Object Detection** ![Paper][venue-cvpr]](https://arxiv.org/abs/2304.08069) [![Star](https://img.shields.io/github/stars/lyuwenyu/RT-DETR.svg?style=social&label=Star)](https://github.com/lyuwenyu/RT-DETR) <!-- 04-23 -->

**2022**

- [**Omni3D: A Large Benchmark and Model for 3D Object Detection in the Wild** ![Paper][venue-cvpr]](https://arxiv.org/abs/2207.10660) [![Star](https://img.shields.io/github/stars/facebookresearch/omni3d.svg?style=social&label=Star)](https://github.com/facebookresearch/omni3d) <!-- 07-22 -->
- [**BEVFusion: Multi-Task Multi-Sensor Fusion with Unified Bird's-Eye View Representation** ![Paper][venue-icra]](https://arxiv.org/abs/2205.13542) [![Star](https://img.shields.io/github/stars/mit-han-lab/bevfusion.svg?style=social&label=Star)](https://github.com/mit-han-lab/bevfusion) <!-- 05-22 -->
- [**DINO: DETR with Improved DeNoising Anchor Boxes for End-to-End Object Detection** ![Paper][venue-iclr]](https://arxiv.org/abs/2203.03605) [![Star](https://img.shields.io/github/stars/IDEA-Research/DINO.svg?style=social&label=Star)](https://github.com/IDEA-Research/DINO) <!-- 03-22 -->
- [**3D Object Detection from Images for Autonomous Driving: A Survey** ![Paper][venue-tpami]](https://arxiv.org/abs/2202.02980) [![Star](https://img.shields.io/github/stars/xinzhuma/3dodi-survey.svg?style=social&label=Star)](https://github.com/xinzhuma/3dodi-survey) <!-- 02-22 -->
- [**Detecting Twenty-Thousand Classes Using Image-Level Supervision** ![Paper][venue-eccv]](https://arxiv.org/abs/2201.02605) [![Star](https://img.shields.io/github/stars/facebookresearch/Detic.svg?style=social&label=Star)](https://github.com/facebookresearch/Detic) <!-- 01-22 -->

**2021**

- [**Open-vocabulary Object Detection via Vision and Language Knowledge Distillation** ![Paper][venue-iclr]](https://arxiv.org/abs/2104.13921) [![Star](https://img.shields.io/github/stars/tensorflow/tpu.svg?style=social&label=Star)](https://github.com/tensorflow/tpu/tree/master/models/official/detection/projects/vild) <!-- 04-21 -->

**2020**

- [**Sparse R-CNN: End-to-End Object Detection With Learnable Proposals** ![Paper][venue-cvpr]](https://arxiv.org/abs/2011.12450) [![Star](https://img.shields.io/github/stars/PeizeSun/SparseR-CNN.svg?style=social&label=Star)](https://github.com/PeizeSun/SparseR-CNN) <!-- 11-20 -->
- [**Deformable DETR: Deformable Transformers for End-to-End Object Detection** ![Paper][venue-iclr]](https://arxiv.org/abs/2010.04159) [![Star](https://img.shields.io/github/stars/fundamentalvision/Deformable-DETR.svg?style=social&label=Star)](https://github.com/fundamentalvision/Deformable-DETR) <!-- 10-20 -->
- [**Lift, Splat, Shoot: Encoding Images from Arbitrary Camera Rigs by Implicitly Unprojecting to 3D** ![Paper][venue-eccv]](https://arxiv.org/abs/2008.05711) [![Star](https://img.shields.io/github/stars/nv-tlabs/lift-splat-shoot.svg?style=social&label=Star)](https://github.com/nv-tlabs/lift-splat-shoot) <!-- 08-20 -->
- [**End-to-End Object Detection with Transformers** ![Paper][venue-eccv]](https://arxiv.org/abs/2005.12872) [![Star](https://img.shields.io/github/stars/facebookresearch/detr.svg?style=social&label=Star)](https://github.com/facebookresearch/detr) <!-- 05-20 -->

**Before 2020**

- [**Focal Loss for Dense Object Detection** ![Paper][venue-iccv]](https://arxiv.org/abs/1708.02002) [![Star](https://img.shields.io/github/stars/facebookresearch/Detectron.svg?style=social&label=Star)](https://github.com/facebookresearch/Detectron) <!-- 08-17 -->
- [**Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks** ![Paper][venue-neurips]](https://arxiv.org/abs/1506.01497) [![Star](https://img.shields.io/github/stars/rbgirshick/py-faster-rcnn.svg?style=social&label=Star)](https://github.com/rbgirshick/py-faster-rcnn) <!-- 06-15 -->
- [**Fast R-CNN** ![Paper][venue-iccv]](https://arxiv.org/abs/1504.08083) [![Star](https://img.shields.io/github/stars/rbgirshick/fast-rcnn.svg?style=social&label=Star)](https://github.com/rbgirshick/fast-rcnn) <!-- 04-15 -->
- [**Rapid object detection using a boosted cascade of simple features** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2001.990517) <!-- 01 -->

<a name="sec-6-1-2"></a>

#### 6.1.2. Segmentation

<p align="center">
  <img src="assets/figures/fig-6-3.jpg" width="82%" alt="Figure 6.3 — Methodological progression of image and video segmentation, from pre-deep-learning methods to foundation and promptable segmenters">
</p>
<p align="center"><sub><b>Figure 6.3.</b> Methodological progression of image and video segmentation, from pre-deep-learning methods to foundation and promptable segmenters, with representative methods under each stage.</sub></p>

**2024**

- [**OMG-Seg: Is One Model Good Enough for all Segmentation?** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.10229) [![Star](https://img.shields.io/github/stars/lxtGH/OMG-Seg.svg?style=social&label=Star)](https://github.com/lxtGH/OMG-Seg) <!-- 01-24 -->

**2023**

- [**Mask3D: Mask Transformer for 3D Semantic Instance Segmentation** ![Paper][venue-icra]](https://doi.org/10.1109/ICRA48891.2023.10160590) [![Star](https://img.shields.io/github/stars/JonasSchult/Mask3D.svg?style=social&label=Star)](https://github.com/JonasSchult/Mask3D) <!-- 23 -->
- [**Point Transformer V3: Simpler, Faster, Stronger** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.10035) [![Star](https://img.shields.io/github/stars/Pointcept/PointTransformerV3.svg?style=social&label=Star)](https://github.com/Pointcept/PointTransformerV3) <!-- 12-23 -->
- [**OpenMask3D: Open-Vocabulary 3D Instance Segmentation** ![Paper][venue-neurips]](https://arxiv.org/abs/2306.13631) [![Star](https://img.shields.io/github/stars/OpenMask3D/openmask3d.svg?style=social&label=Star)](https://github.com/OpenMask3D/openmask3d) <!-- 06-23 -->

**2022**

- [**Generalized Decoding for Pixel, Image, and Language** ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.11270) [![Star](https://img.shields.io/github/stars/microsoft/X-Decoder.svg?style=social&label=Star)](https://github.com/microsoft/X-Decoder) <!-- 12-22 -->
- [**Video K-Net: A Simple, Strong, and Unified Baseline for Video Segmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2204.04656) [![Star](https://img.shields.io/github/stars/lxtGH/Video-K-Net.svg?style=social&label=Star)](https://github.com/lxtGH/Video-K-Net) <!-- 04-22 -->

**2021**

- [**Masked-attention Mask Transformer for Universal Image Segmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.01527) [![Star](https://img.shields.io/github/stars/facebookresearch/Mask2Former.svg?style=social&label=Star)](https://github.com/facebookresearch/Mask2Former) <!-- 12-21 -->
- [**Per-Pixel Classification is Not All You Need for Semantic Segmentation** ![Paper][venue-neurips]](https://arxiv.org/abs/2107.06278) [![Star](https://img.shields.io/github/stars/facebookresearch/MaskFormer.svg?style=social&label=Star)](https://github.com/facebookresearch/MaskFormer) <!-- 07-21 -->
- [**K-Net: Towards Unified Image Segmentation** ![Paper][venue-neurips]](https://arxiv.org/abs/2106.14855) [![Star](https://img.shields.io/github/stars/ZwwWayne/K-Net.svg?style=social&label=Star)](https://github.com/ZwwWayne/K-Net) <!-- 06-21 -->
- [**Instances as Queries** ![Paper][venue-iccv]](https://arxiv.org/abs/2105.01928) [![Star](https://img.shields.io/github/stars/hustvl/QueryInst.svg?style=social&label=Star)](https://github.com/hustvl/QueryInst) <!-- 05-21 -->
- [**SegFormer: Simple and Efficient Design for Semantic Segmentation with Transformers** ![Paper][venue-neurips]](https://arxiv.org/abs/2105.15203) [![Star](https://img.shields.io/github/stars/NVlabs/SegFormer.svg?style=social&label=Star)](https://github.com/NVlabs/SegFormer) <!-- 05-21 -->

**2020**

- [**Rethinking Semantic Segmentation From a Sequence-to-Sequence Perspective With Transformers** ![Paper][venue-cvpr]](https://arxiv.org/abs/2012.15840) [![Star](https://img.shields.io/github/stars/LogosIntelligenceLab/SETR.svg?style=social&label=Star)](https://github.com/LogosIntelligenceLab/SETR) <!-- 12-20 -->
- [**Searching Efficient 3D Architectures with Sparse Point-Voxel Convolution** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.16100) [![Star](https://img.shields.io/github/stars/mit-han-lab/spvnas.svg?style=social&label=Star)](https://github.com/mit-han-lab/spvnas) <!-- 07-20 -->

**Before 2020**

- [**PointRend: Image Segmentation As Rendering** ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.08193) [![Star](https://img.shields.io/github/stars/facebookresearch/detectron2.svg?style=social&label=Star)](https://github.com/facebookresearch/detectron2/tree/main/projects/PointRend) <!-- 12-19 -->
- [**Hybrid Task Cascade for Instance Segmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.07518) [![Star](https://img.shields.io/github/stars/open-mmlab/mmdetection.svg?style=social&label=Star)](https://github.com/open-mmlab/mmdetection/tree/main/configs/htc) <!-- 01-19 -->
- [**Encoder-Decoder with Atrous Separable Convolution for Semantic Image Segmentation** ![Paper][venue-eccv]](https://arxiv.org/abs/1802.02611) [![Star](https://img.shields.io/github/stars/tensorflow/models.svg?style=social&label=Star)](https://github.com/tensorflow/models/tree/master/research/deeplab) <!-- 02-18 -->
- [**Mask R-CNN** ![Paper][venue-iccv]](https://arxiv.org/abs/1703.06870) [![Star](https://img.shields.io/github/stars/facebookresearch/Detectron.svg?style=social&label=Star)](https://github.com/facebookresearch/Detectron) <!-- 03-17 -->
- [**Pyramid Scene Parsing Network** ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.01105) [![Star](https://img.shields.io/github/stars/hszhao/PSPNet.svg?style=social&label=Star)](https://github.com/hszhao/PSPNet) <!-- 12-16 -->
- [**Fully convolutional networks for semantic segmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1411.4038) <!-- 11-14 -->
- [**The Pascal Visual Object Classes (VOC) Challenge** ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-009-0275-4) <!-- 10 -->

<a name="sec-6-1-3"></a>

#### 6.1.3. Keypoint and Landmark Detection

<p align="center">
  <img src="assets/figures/fig-6-4.jpg" width="72%" alt="Figure 6.4 — Keypoint and landmark detection: representative task families (top) and the methodological progression, mainly of 2D detectors, fr">
</p>
<p align="center"><sub><b>Figure 6.4.</b> Keypoint and landmark detection: representative task families (top) and the methodological progression, mainly of 2D detectors, from hand-crafted feature detectors to generative models, with representative methods under each stage (bottom).</sub></p>

**2025**

- [**2D Animal Skeletons Keypoint Detection: Research Progress and Future Trends** ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2025.3585267) <!-- 25 -->

**2024**

- [**Sapiens: Foundation for Human Vision Models** ![Paper][venue-eccv]](https://arxiv.org/abs/2408.12569) <!-- 08-24 -->

**2023**

- [**MotionBERT: A Unified Perspective on Learning Human Motion Representations** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51070.2023.01385) [![Star](https://img.shields.io/github/stars/Walter0807/MotionBERT.svg?style=social&label=Star)](https://github.com/Walter0807/MotionBERT) <!-- 23 -->
- [**RTMO: Towards High-Performance One-Stage Real-Time Multi-Person Pose Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.07526) [![Star](https://img.shields.io/github/stars/open-mmlab/mmpose.svg?style=social&label=Star)](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmo) <!-- 12-23 -->
- [**RTMPose: Real-Time Multi-Person Pose Estimation based on MMPose** ![Paper][venue-arxiv]](https://arxiv.org/abs/2303.07399) [![Star](https://img.shields.io/github/stars/open-mmlab/mmpose.svg?style=social&label=Star)](https://github.com/open-mmlab/mmpose/tree/1.x/projects/rtmpose) <!-- 03-23 -->

**2022**

- [**DiffPose: Toward More Reliable 3D Pose Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.16940) [![Star](https://img.shields.io/github/stars/GONGJIA0208/Diffpose.svg?style=social&label=Star)](https://github.com/GONGJIA0208/Diffpose) <!-- 11-22 -->
- [**ViTPose: Simple Vision Transformer Baselines for Human Pose Estimation** ![Paper][venue-neurips]](https://arxiv.org/abs/2204.12484) [![Star](https://img.shields.io/github/stars/ViTAE-Transformer/ViTPose.svg?style=social&label=Star)](https://github.com/ViTAE-Transformer/ViTPose) <!-- 04-22 -->
- [**YOLO-Pose: Enhancing YOLO for Multi Person Pose Estimation Using Object Keypoint Similarity Loss** ![Paper][venue-cvprw]](https://arxiv.org/abs/2204.06806) [![Star](https://img.shields.io/github/stars/TexasInstruments/edgeai-yolov5.svg?style=social&label=Star)](https://github.com/TexasInstruments/edgeai-yolov5) <!-- 04-22 -->

**2021**

- [**AP-10K: A Benchmark for Animal Pose Estimation in the Wild** ![Paper][venue-neurips]](https://arxiv.org/abs/2108.12617) [![Star](https://img.shields.io/github/stars/AlexTheBad/AP-10K.svg?style=social&label=Star)](https://github.com/AlexTheBad/AP-10K) <!-- 08-21 -->
- [**LoFTR: Detector-Free Local Feature Matching With Transformers** ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00680) [![Star](https://img.shields.io/github/stars/zju3dv/LoFTR.svg?style=social&label=Star)](https://github.com/zju3dv/LoFTR) <!-- 04-21 -->

**2020**

- [**DISK: Learning local features with policy gradient** ![Paper][venue-neurips]](https://arxiv.org/abs/2006.13566) [![Star](https://img.shields.io/github/stars/cvlab-epfl/disk.svg?style=social&label=Star)](https://github.com/cvlab-epfl/disk) <!-- 06-20 -->
- [**D3Feat: Joint Learning of Dense Detection and Description of 3D Local Features** ![Paper][venue-cvpr]](https://arxiv.org/abs/2003.03164) [![Star](https://img.shields.io/github/stars/XuyangBai/D3Feat.svg?style=social&label=Star)](https://github.com/XuyangBai/D3Feat) <!-- 03-20 -->
- [**KeypointNet: A Large-Scale 3D Keypoint Dataset Aggregated From Numerous Human Annotations** ![Paper][venue-cvpr]](https://arxiv.org/abs/2002.12687) [![Star](https://img.shields.io/github/stars/qq456cvb/KeypointNet.svg?style=social&label=Star)](https://github.com/qq456cvb/KeypointNet) <!-- 02-20 -->
- [**RTM3D: Real-Time Monocular 3D Detection from Object Keypoints for Autonomous Driving** ![Paper][venue-eccv]](https://arxiv.org/abs/2001.03343) [![Star](https://img.shields.io/github/stars/Banconxuan/RTM3D.svg?style=social&label=Star)](https://github.com/Banconxuan/RTM3D) <!-- 01-20 -->

**Before 2020**

- [**OpenPose: Realtime Multi-Person 2D Pose Estimation Using Part Affinity Fields** ![Paper][venue-tpami]](https://arxiv.org/abs/1812.08008) [![Star](https://img.shields.io/github/stars/CMU-Perceptual-Computing-Lab/openpose.svg?style=social&label=Star)](https://github.com/CMU-Perceptual-Computing-Lab/openpose) <!-- 12-18 -->
- [**3D Human Pose Estimation in Video With Temporal Convolutions and Semi-Supervised Training** ![Paper][venue-cvpr]](https://arxiv.org/abs/1811.11742) [![Star](https://img.shields.io/github/stars/facebookresearch/VideoPose3D.svg?style=social&label=Star)](https://github.com/facebookresearch/VideoPose3D) <!-- 11-18 -->
- [**Look at Boundary: A Boundary-Aware Face Alignment Algorithm** ![Paper][venue-cvpr]](https://arxiv.org/abs/1805.10483) [![Star](https://img.shields.io/github/stars/wywu/LAB.svg?style=social&label=Star)](https://github.com/wywu/LAB) <!-- 05-18 -->
- [**A Simple Yet Effective Baseline for 3d Human Pose Estimation** ![Paper][venue-iccv]](https://arxiv.org/abs/1705.03098) [![Star](https://img.shields.io/github/stars/una-dinosauria/3d-pose-baseline.svg?style=social&label=Star)](https://github.com/una-dinosauria/3d-pose-baseline) <!-- 05-17 -->
- [**Learning to Estimate 3D Hand Pose from Single RGB Images** ![Paper][venue-iccv]](https://arxiv.org/abs/1705.01389) [![Star](https://img.shields.io/github/stars/lmb-freiburg/hand3d.svg?style=social&label=Star)](https://github.com/lmb-freiburg/hand3d) <!-- 05-17 -->
- [**Realtime Multi-person 2D Pose Estimation Using Part Affinity Fields** ![Paper][venue-cvpr]](https://arxiv.org/abs/1611.08050) [![Star](https://img.shields.io/github/stars/ZheC/Realtime_Multi-Person_Pose_Estimation.svg?style=social&label=Star)](https://github.com/ZheC/Realtime_Multi-Person_Pose_Estimation) <!-- 11-16 -->
- [**Microsoft COCO: Common Objects in Context** ![Paper][venue-eccv]](https://arxiv.org/abs/1405.0312) <!-- 05-14 -->

<a name="sec-6-1-4"></a>

#### 6.1.4. Scene Classification

<p align="center">
  <img src="assets/figures/fig-6-5.jpg" width="72%" alt="Figure 6.5 — Scene classification: four task formulations, from single-label classification to compositional captioning output (top), and the m">
</p>
<p align="center"><sub><b>Figure 6.5.</b> Scene classification: four task formulations, from single-label classification to compositional captioning output (top), and the methodological progression from hand-crafted descriptors to multimodal LLMs, with representative methods under each stage (bottom).</sub></p>

**2025**

- [**SpatialBench: Benchmarking Multimodal Large Language Models for Spatial Cognition** ![Paper][venue-arxiv]](https://arxiv.org/abs/2511.21471) <!-- 11-25 -->
- [**Gemma 3 Technical Report** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.19786) <!-- 03-25 -->
- [**MM-Spatial: Exploring 3D Spatial Understanding in Multimodal LLMs** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.13111) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ml-cubifyanything.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ml-cubifyanything) <!-- 03-25 -->

**2024**

- [**Why are Visually-Grounded Language Models Bad at Image Classification?** ![Paper][venue-neurips]](https://arxiv.org/abs/2405.18415) [![Star](https://img.shields.io/github/stars/yuhui-zh15/VLMClassifier.svg?style=social&label=Star)](https://github.com/yuhui-zh15/VLMClassifier) <!-- 05-24 -->
- [**Improved Zero-Shot Classification by Adapting VLMs with Text Descriptions** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.02460) [![Star](https://img.shields.io/github/stars/cvl-umass/AdaptCLIPZS.svg?style=social&label=Star)](https://github.com/cvl-umass/AdaptCLIPZS) <!-- 01-24 -->

**2023**

- [**Qwen-VL: A Versatile Vision-Language Model for Understanding, Localization, Text Reading, and Beyond** ![Paper][venue-arxiv]](https://arxiv.org/abs/2308.12966) [![Star](https://img.shields.io/github/stars/QwenLM/Qwen-VL.svg?style=social&label=Star)](https://github.com/QwenLM/Qwen-VL) <!-- 08-23 -->
- [**CLIP2Scene: Towards Label-efficient 3D Scene Understanding by CLIP** ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.04926) [![Star](https://img.shields.io/github/stars/runnanchen/CLIP2Scene.svg?style=social&label=Star)](https://github.com/runnanchen/CLIP2Scene) <!-- 01-23 -->

**2022**

- [**An Improved Deep Network-Based Scene Classification Method for Self-Driving Cars** ![Paper][venue-tim]](https://doi.org/10.1109/TIM.2022.3146923) <!-- 22 -->

**Before 2020**

- [**SUN RGB-D: A RGB-D scene understanding benchmark suite** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7298655) <!-- 15 -->
- [**Learning Deep Features for Scene Recognition using Places Database** ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper_files/paper/2014/hash/19ea3982b415d7bb3363917eb3d60c4a-Abstract.html) <!-- 14 -->
- [**Indoor Segmentation and Support Inference from RGBD Images** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-642-33715-4_54) <!-- 12 -->
- [**Recognizing indoor scenes** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2009.5206537) <!-- 09 -->
- [**Beyond Bags of Features: Spatial Pyramid Matching for Recognizing Natural Scene Categories** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2006.68) <!-- 06 -->

<a name="sec-6-2"></a>

### 6.2. Spatial Localization and Position Estimation

<a name="sec-6-2-1"></a>

#### 6.2.1. Depth Estimation

<p align="center">
  <img src="assets/figures/fig-6-6.jpg" width="72%" alt="Figure 6.6 — Depth estimation: four input configurations (top) and five overlapping method families with representative methods on an approxima">
</p>
<p align="center"><sub><b>Figure 6.6.</b> Depth estimation: four input configurations (top) and five overlapping method families with representative methods on an approximate emergence timeline (bottom).</sub></p>

**2026**

- [**Zero-shot World Models Are Developmentally Efficient Learners** ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.10333) [![Star](https://img.shields.io/github/stars/awwkl/ZWM.svg?style=social&label=Star)](https://github.com/awwkl/ZWM) <!-- 04-26 -->

**2025**

- [**MonoLENS: Monocular Lightweight Efficient Network with Separable Convolutions for Self-Supervised Monocular Depth Estimation** ![Paper][venue-applied-sciences]](https://doi.org/10.3390/app151910393) <!-- 25 -->
- [**LMDepth: Lightweight Mamba-based Monocular Depth Estimation for Real-World Deployment** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.00980) <!-- 05-25 -->
- [**DERD-Net: Learning Depth from Event-based Ray Densities** ![Paper][venue-neurips]](https://arxiv.org/abs/2504.15863) [![Star](https://img.shields.io/github/stars/tub-rip/DERD-Net.svg?style=social&label=Star)](https://github.com/tub-rip/DERD-Net) <!-- 04-25 -->

**2024**

- [**DepthSplat: Connecting Gaussian Splatting and Depth** ![Paper][venue-cvpr]](https://arxiv.org/abs/2410.13862) [![Star](https://img.shields.io/github/stars/cvg/depthsplat.svg?style=social&label=Star)](https://github.com/cvg/depthsplat) <!-- 10-24 -->
- [**RSA: Resolving Scale Ambiguities in Monocular Depth Estimators through Language Descriptions** ![Paper][venue-neurips]](https://arxiv.org/abs/2410.02924) [![Star](https://img.shields.io/github/stars/Adonis-galaxy/RSA.svg?style=social&label=Star)](https://github.com/Adonis-galaxy/RSA) <!-- 10-24 -->
- [**Temporal Event Stereo via Joint Learning with Stereoscopic Flow** ![Paper][venue-eccv]](https://arxiv.org/abs/2407.10831) [![Star](https://img.shields.io/github/stars/mickeykang16/TemporalEventStereo.svg?style=social&label=Star)](https://github.com/mickeykang16/TemporalEventStereo) <!-- 07-24 -->
- [**UniDepth: Universal Monocular Metric Depth Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.18913) [![Star](https://img.shields.io/github/stars/lpiccinelli-eth/UniDepth.svg?style=social&label=Star)](https://github.com/lpiccinelli-eth/UniDepth) <!-- 03-24 -->
- [**Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.10891) [![Star](https://img.shields.io/github/stars/LiheYoung/Depth-Anything.svg?style=social&label=Star)](https://github.com/LiheYoung/Depth-Anything) <!-- 01-24 -->
- [**RGBD Objects in the Wild: Scaling Real-World 3D Object Learning from RGB-D Videos** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12592) <!-- 01-24 -->

**2023**

- [**Repurposing Diffusion-Based Image Generators for Monocular Depth Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.02145) [![Star](https://img.shields.io/github/stars/prs-eth/Marigold.svg?style=social&label=Star)](https://github.com/prs-eth/Marigold) <!-- 12-23 -->
- [**Unleashing Text-to-Image Diffusion Models for Visual Perception** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.02153) [![Star](https://img.shields.io/github/stars/wl-zhao/VPD.svg?style=social&label=Star)](https://github.com/wl-zhao/VPD) <!-- 03-23 -->
- [**ZoeDepth: Zero-shot Transfer by Combining Relative and Metric Depth** ![Paper][venue-arxiv]](https://arxiv.org/abs/2302.12288) [![Star](https://img.shields.io/github/stars/isl-org/ZoeDepth.svg?style=social&label=Star)](https://github.com/isl-org/ZoeDepth) <!-- 02-23 -->
- [**Argoverse 2: Next Generation Datasets for Self-Driving Perception and Forecasting** ![Paper][venue-neurips]](https://arxiv.org/abs/2301.00493) [![Star](https://img.shields.io/github/stars/argoverse/av2-api.svg?style=social&label=Star)](https://github.com/argoverse/av2-api) <!-- 01-23 -->

**2021**

- [**ARKitScenes: A Diverse Real-World Dataset For 3D Indoor Scene Understanding Using Mobile RGB-D Data** ![Paper][venue-neurips]](https://arxiv.org/abs/2111.08897) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ARKitScenes.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ARKitScenes) <!-- 11-21 -->
- [**KITTI-360: A Novel Dataset and Benchmarks for Urban Scene Understanding in 2D and 3D** ![Paper][venue-tpami]](https://arxiv.org/abs/2109.13410) [![Star](https://img.shields.io/github/stars/autonomousvision/kitti360LabelTool.svg?style=social&label=Star)](https://github.com/autonomousvision/kitti360LabelTool) <!-- 09-21 -->
- [**Vision Transformers for Dense Prediction** ![Paper][venue-iccv]](https://arxiv.org/abs/2103.13413) [![Star](https://img.shields.io/github/stars/isl-org/DPT.svg?style=social&label=Star)](https://github.com/isl-org/DPT) <!-- 03-21 -->

**2020**

- [**TartanAir: A Dataset to Push the Limits of Visual SLAM** ![Paper][venue-iros]](https://arxiv.org/abs/2003.14338) [![Star](https://img.shields.io/github/stars/castacks/tartanair_tools.svg?style=social&label=Star)](https://github.com/castacks/tartanair_tools) <!-- 03-20 -->

**Before 2020**

- [**Cascade Cost Volume for High-Resolution Multi-View Stereo and Stereo Matching** ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.06378) [![Star](https://img.shields.io/github/stars/alibaba/cascade-stereo.svg?style=social&label=Star)](https://github.com/alibaba/cascade-stereo) <!-- 12-19 -->
- [**From Big to Small: Multi-Scale Local Planar Guidance for Monocular Depth Estimation** ![Paper][venue-arxiv]](https://arxiv.org/abs/1907.10326) [![Star](https://img.shields.io/github/stars/cleinc/bts.svg?style=social&label=Star)](https://github.com/cleinc/bts) <!-- 07-19 -->
- [**Structured Attention Guided Convolutional Neural Fields for Monocular Depth Estimation** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00412) [![Star](https://img.shields.io/github/stars/danxuhk/StructuredAttentionDepthEstimation.svg?style=social&label=Star)](https://github.com/danxuhk/StructuredAttentionDepthEstimation) <!-- 18 -->
- [**Digging Into Self-Supervised Monocular Depth Estimation** ![Paper][venue-iccv]](https://arxiv.org/abs/1806.01260) [![Star](https://img.shields.io/github/stars/nianticlabs/monodepth2.svg?style=social&label=Star)](https://github.com/nianticlabs/monodepth2) <!-- 06-18 -->
- [**MVSNet: Depth Inference for Unstructured Multi-view Stereo** ![Paper][venue-eccv]](https://arxiv.org/abs/1804.02505) <!-- 04-18 -->
- [**Multi-scale Continuous CRFs as Sequential Deep Networks for Monocular Depth Estimation** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2017.25) [![Star](https://img.shields.io/github/stars/danxuhk/ContinuousCRF-CNN.svg?style=social&label=Star)](https://github.com/danxuhk/ContinuousCRF-CNN) <!-- 17 -->
- [**Unsupervised Learning of Depth and Ego-Motion from Video** ![Paper][venue-cvpr]](https://arxiv.org/abs/1704.07813) [![Star](https://img.shields.io/github/stars/tinghuiz/SfMLearner.svg?style=social&label=Star)](https://github.com/tinghuiz/SfMLearner) <!-- 04-17 -->
- [**A Large Dataset to Train Convolutional Networks for Disparity, Optical Flow, and Scene Flow Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1512.02134) <!-- 12-15 -->
- [**Make3D: Learning 3D Scene Structure from a Single Still Image** ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2008.132) <!-- 09 -->

<a name="sec-6-2-2"></a>

#### 6.2.2. Surface Normal Estimation

<p align="center">
  <img src="assets/figures/fig-6-7.jpg" width="82%" alt="Figure 6.7 — Surface normal estimation">
</p>
<p align="center"><sub><b>Figure 6.7.</b> Surface normal estimation. Top: an RGB, video, or multi-view input is mapped by a dense prediction network ((a) ViT-like or (b) diffusion variant) to a per-pixel unit normal field <b>n̂</b> ∈ 𝕊<sup>2</sup>, scored by angular error.</sub></p>

**2026**

- [**TransNormal: Dense Visual Semantics for Diffusion-based Transparent Object Normal Estimation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.00839) <!-- 01-26 -->

**2025**

- [**NormalCrafter: Learning Temporally Consistent Normals from Video Diffusion Priors** ![Paper][venue-iccv]](https://arxiv.org/abs/2504.11427) [![Star](https://img.shields.io/github/stars/Binyr/NormalCrafter.svg?style=social&label=Star)](https://github.com/Binyr/NormalCrafter) <!-- 04-25 -->

**2024**

- [**StableNormal: Reducing Diffusion Variance for Stable and Sharp Normal** ![Paper][venue-tog]](https://arxiv.org/abs/2406.16864) <!-- 06-24 -->
- [**GeoWizard: Unleashing the Diffusion Priors for 3D Geometry Estimation from a Single Image** ![Paper][venue-eccv]](https://arxiv.org/abs/2403.12013) [![Star](https://img.shields.io/github/stars/fuxiao0719/GeoWizard.svg?style=social&label=Star)](https://github.com/fuxiao0719/GeoWizard) <!-- 03-24 -->
- [**Metric3D v2: A Versatile Monocular Geometric Foundation Model for Zero-Shot Metric Depth and Surface Normal Estimation** ![Paper][venue-tpami]](https://arxiv.org/abs/2404.15506) [![Star](https://img.shields.io/github/stars/YvanYin/Metric3D.svg?style=social&label=Star)](https://github.com/YvanYin/Metric3D) <!-- 03-24 -->
- [**Rethinking Inductive Biases for Surface Normal Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.00712) [![Star](https://img.shields.io/github/stars/baegwangbin/DSINE.svg?style=social&label=Star)](https://github.com/baegwangbin/DSINE) <!-- 03-24 -->

**2021**

- [**Omnidata: A Scalable Pipeline for Making Multi-Task Mid-Level Vision Datasets from 3D Scans** ![Paper][venue-iccv]](https://arxiv.org/abs/2110.04994) [![Star](https://img.shields.io/github/stars/EPFL-VILAB/omnidata.svg?style=social&label=Star)](https://github.com/EPFL-VILAB/omnidata) <!-- 10-21 -->
- [**NeuS: Learning Neural Implicit Surfaces by Volume Rendering for Multi-view Reconstruction** ![Paper][venue-neurips]](https://arxiv.org/abs/2106.10689) [![Star](https://img.shields.io/github/stars/Totoro97/NeuS.svg?style=social&label=Star)](https://github.com/Totoro97/NeuS) <!-- 06-21 -->

**2020**

- [**Hypersim: A Photorealistic Synthetic Dataset for Holistic Indoor Scene Understanding** ![Paper][venue-iccv]](https://arxiv.org/abs/2011.02523) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ml-hypersim.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ml-hypersim) <!-- 11-20 -->

<a name="sec-6-2-3"></a>

#### 6.2.3. Height and Distance Estimation

<p align="center">
  <img src="assets/figures/fig-6-9.jpg" width="72%" alt="Figure 6.9 — Geometric subtasks supporting height and distance estimation: (a) parallel street edges determine a vanishing point, (b) multiple ">
</p>
<p align="center"><sub><b>Figure 6.9.</b> Geometric subtasks supporting height and distance estimation: (a) parallel street edges determine a vanishing point, (b) multiple views of a known planar pattern estimate camera intrinsics and lens distortion, (c) the ground-plane horizon passes through horizontal-direction vanishing points.</sub></p>

**2023**

- [**Metric3D: Towards Zero-shot Metric 3D Prediction from A Single Image** ![Paper][venue-iccv]](https://arxiv.org/abs/2307.10984) [![Star](https://img.shields.io/github/stars/YvanYin/Metric3D.svg?style=social&label=Star)](https://github.com/YvanYin/Metric3D) <!-- 07-23 -->

**2021**

- [**RAFT-Stereo: Multilevel Recurrent Field Transforms for Stereo Matching** ![Paper][venue-3dv]](https://arxiv.org/abs/2109.07547) [![Star](https://img.shields.io/github/stars/princeton-vl/RAFT-Stereo.svg?style=social&label=Star)](https://github.com/princeton-vl/RAFT-Stereo) <!-- 09-21 -->
- [**FCOS3D: Fully Convolutional One-Stage Monocular 3D Object Detection** ![Paper][venue-iccvw]](https://arxiv.org/abs/2104.10956) [![Star](https://img.shields.io/github/stars/open-mmlab/mmdetection3d.svg?style=social&label=Star)](https://github.com/open-mmlab/mmdetection3d/tree/main/configs/fcos3d) <!-- 04-21 -->

**2020**

- [**BDD100K: A Diverse Driving Dataset for Heterogeneous Multitask Learning** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_CVPR_2020/html/Yu_BDD100K_A_Diverse_Driving_Dataset_for_Heterogeneous_Multitask_Learning_CVPR_2020_paper.html) [![Star](https://img.shields.io/github/stars/SysCV/bdd100k-models.svg?style=social&label=Star)](https://github.com/SysCV/bdd100k-models) <!-- 20 -->

**Before 2020**

- [**Normalized Object Coordinate Space for Category-Level 6D Object Pose and Size Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.02970) [![Star](https://img.shields.io/github/stars/hughw19/NOCS_CVPR2019.svg?style=social&label=Star)](https://github.com/hughw19/NOCS_CVPR2019) <!-- 01-19 -->
- [**The 2018 NVIDIA AI City Challenge** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_cvpr_2018_workshops/w3/html/Naphade_The_2018_NVIDIA_CVPR_2018_paper.html) <!-- 18 -->
- [**Comprehensive Data Set for Automatic Single Camera Visual Speed Measurement** ![Paper][venue-arxiv]](https://arxiv.org/abs/1702.06441) <!-- 02-17 -->
- [**Vision meets robotics: The KITTI dataset** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364913491297) <!-- 13 -->
- [**Multiple View Geometry in Computer Vision** ![Paper][venue-book]](https://doi.org/10.1017/cbo9780511811685) <!-- 04 -->
- [**A Flexible New Technique for Camera Calibration** ![Paper][venue-tpami]](https://doi.org/10.1109/34.888718) <!-- 00 -->
- [**Single View Metrology** ![Paper][venue-ijcv]](https://doi.org/10.1023/A:1026598000963) <!-- 00 -->

<a name="sec-6-2-4"></a>

#### 6.2.4. Visual Odometry and Camera Pose Estimation

<p align="center">
  <img src="assets/figures/fig-6-11.jpg" width="60%" alt="Figure 6.11 — Visual odometry and camera pose estimation">
</p>
<p align="center"><sub><b>Figure 6.11.</b> Visual odometry and camera pose estimation. Top: a video or unordered image set is mapped to relative motion ∆<b>T</b><sub><i>i</i>→<i>j</i></sub>, an absolute pose <b>T</b><sub><i>q</i></sub> in a known scene, or camera poses {<b>T</b><sub><i>t</i></sub>} jointly with scene structure.</sub></p>

**2024**

- [**Reloc3r: Large-Scale Training of Relative Camera Pose Regression for Generalizable, Fast, and Accurate Visual Localization** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.08376) [![Star](https://img.shields.io/github/stars/ffrivera0/reloc3r.svg?style=social&label=Star)](https://github.com/ffrivera0/reloc3r) <!-- 12-24 -->
- [**MonST3R: A Simple Approach for Estimating Geometry in the Presence of Motion** ![Paper][venue-iclr]](https://arxiv.org/abs/2410.03825) [![Star](https://img.shields.io/github/stars/Junyi42/monst3r.svg?style=social&label=Star)](https://github.com/Junyi42/monst3r) <!-- 10-24 -->
- [**Global Structure-from-Motion Revisited** ![Paper][venue-eccv]](https://arxiv.org/abs/2407.20219) [![Star](https://img.shields.io/github/stars/colmap/glomap.svg?style=social&label=Star)](https://github.com/colmap/glomap) <!-- 07-24 -->
- [**Scene Coordinate Reconstruction: Posing of Image Collections via Incremental Learning of a Relocalizer** ![Paper][venue-eccv]](https://arxiv.org/abs/2404.14351) <!-- 04-24 -->

**2021**

- [**DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras** ![Paper][venue-neurips]](https://arxiv.org/abs/2108.10869) [![Star](https://img.shields.io/github/stars/princeton-vl/DROID-SLAM.svg?style=social&label=Star)](https://github.com/princeton-vl/DROID-SLAM) <!-- 08-21 -->

**Before 2020**

- [**Structure-from-Motion Revisited** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2016.445) [![Star](https://img.shields.io/github/stars/colmap/colmap.svg?style=social&label=Star)](https://github.com/colmap/colmap) <!-- 16 -->
- [**PoseNet: A Convolutional Network for Real-Time 6-DOF Camera Relocalization** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2015.336) <!-- 15 -->
- [**Scene Coordinate Regression Forests for Camera Relocalization in RGB-D Images** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2013.377) <!-- 13 -->

<a name="sec-6-2-5"></a>

#### 6.2.5. Pose Estimation

<p align="center">
  <img src="assets/figures/fig-6-12.jpg" width="72%" alt="Figure 6.12 — 6-DoF object pose estimation">
</p>
<p align="center"><sub><b>Figure 6.12.</b> 6-DoF object pose estimation. Top: recover <b>T</b><sub><i>o</i></sub> ∈ SE(3) for each rigid object in an RGB(-D) image, given a CAD mesh, a canonical frame, or a few reference views.</sub></p>

**2026**

- [**BOP-Refer: Benchmark for Monocular 3D and 2D Object Grounding** ![Paper][venue-arxiv]](https://arxiv.org/abs/2611.34862) [![Star](https://img.shields.io/github/stars/thodan/bop_refer_toolkit.svg?style=social&label=Star)](https://github.com/thodan/bop_refer_toolkit) <!-- 11-26 -->

**2025**

- [**BOP Challenge 2024 on Model-Based and Model-Free 6D Object Pose Estimation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.02812) [![Star](https://img.shields.io/github/stars/thodan/bop_toolkit.svg?style=social&label=Star)](https://github.com/thodan/bop_toolkit) <!-- 04-25 -->
- [**Any6D: Model-free 6D Pose Estimation of Novel Objects** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.18673) [![Star](https://img.shields.io/github/stars/taeyeopl/Any6D.svg?style=social&label=Star)](https://github.com/taeyeopl/Any6D) <!-- 03-25 -->
- [**Diff9D: Diffusion-Based Domain-Generalized Category-Level 9-DoF Object Pose Estimation** ![Paper][venue-tpami]](https://arxiv.org/abs/2502.02525) [![Star](https://img.shields.io/github/stars/CNJianLiu/Diff9D.svg?style=social&label=Star)](https://github.com/CNJianLiu/Diff9D) <!-- 02-25 -->

**2024**

- [**FreeZe: Training-Free Zero-Shot 6D Pose Estimation with Geometric and Vision Foundation Models** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-73226-3_24) <!-- 24 -->

**2023**

- [**FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.08344) [![Star](https://img.shields.io/github/stars/NVlabs/FoundationPose.svg?style=social&label=Star)](https://github.com/NVlabs/FoundationPose) <!-- 12-23 -->
- [**GigaPose: Fast and Robust Novel Object Pose Estimation via One Correspondence** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.14155) [![Star](https://img.shields.io/github/stars/nv-nguyen/gigapose.svg?style=social&label=Star)](https://github.com/nv-nguyen/gigapose) <!-- 11-23 -->

**2022**

- [**OnePose: One-Shot Object Pose Estimation without CAD Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2205.12257) [![Star](https://img.shields.io/github/stars/zju3dv/OnePose.svg?style=social&label=Star)](https://github.com/zju3dv/OnePose) <!-- 05-22 -->
- [**EPro-PnP: Generalized End-to-End Probabilistic Perspective-n-Points for Monocular Object Pose Estimation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.13254) [![Star](https://img.shields.io/github/stars/tjiiv-cprg/EPro-PnP.svg?style=social&label=Star)](https://github.com/tjiiv-cprg/EPro-PnP) <!-- 03-22 -->

**2021**

- [**GDR-Net: Geometry-Guided Direct Regression Network for Monocular 6D Object Pose Estimation** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr46437.2021.01634) [![Star](https://img.shields.io/github/stars/THU-DA-6D-Pose-Group/GDR-Net.svg?style=social&label=Star)](https://github.com/THU-DA-6D-Pose-Group/GDR-Net) <!-- 21 -->

**Before 2020**

- [**Spacecraft Pose Estimation Dataset (SPEED)** ![Paper][venue-paper]](https://purl.stanford.edu/dz692fn7184) <!-- 19 -->
- [**BOP: Benchmark for 6D Object Pose Estimation** ![Paper][venue-eccv]](https://arxiv.org/abs/1808.08319) [![Star](https://img.shields.io/github/stars/thodan/bop_toolkit.svg?style=social&label=Star)](https://github.com/thodan/bop_toolkit) <!-- 08-18 -->
- [**PoseCNN: A Convolutional Neural Network for 6D Object Pose Estimation in Cluttered Scenes** ![Paper][venue-rss]](https://arxiv.org/abs/1711.00199) <!-- 11-17 -->
- [**T-LESS: An RGB-D Dataset for 6D Pose Estimation of Texture-Less Objects** ![Paper][venue-wacv]](https://arxiv.org/abs/1701.05498) [![Star](https://img.shields.io/github/stars/thodan/t-less_toolkit.svg?style=social&label=Star)](https://github.com/thodan/t-less_toolkit) <!-- 01-17 -->
- [**Learning 6D Object Pose Estimation Using 3D Object Coordinates** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-319-10605-2_35) <!-- 14 -->

<a name="sec-6-3"></a>

### 6.3. Spatial Structure Construction

<a name="sec-6-3-1"></a>

#### 6.3.1. Spatial Relation Extraction

<p align="center">
  <img src="assets/figures/fig-6-13.jpg" width="60%" alt="Figure 6.13 — Spatial relation extraction">
</p>
<p align="center"><sub><b>Figure 6.13.</b> Spatial relation extraction. Top: given a visual scene (image, video, point cloud, or RGB-D) and two target objects (<i>O</i><sub>1</sub>, <i>O</i><sub>2</sub>), predict (a) a closed-set relation label (VSC), (b) a free-form description (VSD), or (c) a quantitative metric estimate.</sub></p>

**2025**

- [**Boosting Road Event Detection with Adaptive Multi-Modal Models** ![Paper][venue-icme]](https://doi.org/10.1109/ICME59968.2025.11210207) <!-- 25 -->
- [**Edge Feature-Enhanced Network for Collision Risk Assessment Using Traffic Scene Graphs** ![Paper][venue-its-magazine]](https://doi.org/10.1109/MITS.2024.3458393) <!-- 25 -->
- [**A Spatial Relationship Aware Dataset for Robotics** ![Paper][venue-acmmm]](https://arxiv.org/abs/2506.12525) [![Star](https://img.shields.io/github/stars/PengPaulWang/SpatialAwareRobotDataset.svg?style=social&label=Star)](https://github.com/PengPaulWang/SpatialAwareRobotDataset) <!-- 06-25 -->
- [**SpatialLLM: A Compound 3D-Informed Design towards Spatially-Intelligent Large Multimodal Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2505.00788) <!-- 05-25 -->

**2024**

- [**LLaVA-SpaceSGG: Visual Instruct Tuning for Open-Vocabulary Scene Graph Generation with Enhanced Spatial Relations** ![Paper][venue-wacv]](https://arxiv.org/abs/2412.06322) [![Star](https://img.shields.io/github/stars/Endlinc/LLaVA-SpaceSGG.svg?style=social&label=Star)](https://github.com/Endlinc/LLaVA-SpaceSGG) <!-- 12-24 -->
- [**SpatialBot: Precise Spatial Understanding with Vision Language Models** ![Paper][venue-icra]](https://arxiv.org/abs/2406.13642) [![Star](https://img.shields.io/github/stars/BAAI-DCAI/SpatialBot.svg?style=social&label=Star)](https://github.com/BAAI-DCAI/SpatialBot) <!-- 06-24 -->
- [**SpatialRGPT: Grounded Spatial Reasoning in Vision-Language Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2406.01584) <!-- 06-24 -->
- [**SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12168) <!-- 01-24 -->

**2023**

- [**Generating Visual Spatial Description via Holistic 3D Scene Understanding** ![Paper][venue-acl]](https://arxiv.org/abs/2305.11768) [![Star](https://img.shields.io/github/stars/zhaoyucs/VSD.svg?style=social&label=Star)](https://github.com/zhaoyucs/VSD) <!-- 05-23 -->

**2022**

- [**Visual Spatial Description: Controlled Spatial-Oriented Image-to-Text Generation** ![Paper][venue-emnlp]](https://arxiv.org/abs/2210.11109) [![Star](https://img.shields.io/github/stars/zhaoyucs/VSD.svg?style=social&label=Star)](https://github.com/zhaoyucs/VSD) <!-- 10-22 -->

**2021**

- [**roadscene2vec: A tool for extracting and embedding road scene-graphs** ![Paper][venue-kbs]](https://arxiv.org/abs/2109.01183) [![Star](https://img.shields.io/github/stars/AICPS/roadscene2vec.svg?style=social&label=Star)](https://github.com/AICPS/roadscene2vec) <!-- 09-21 -->

**Before 2020**

- [**SpatialSense: An Adversarially Crowdsourced Benchmark for Spatial Relation Recognition** ![Paper][venue-iccv]](https://arxiv.org/abs/1908.02660) [![Star](https://img.shields.io/github/stars/princeton-vl/SpatialSense.svg?style=social&label=Star)](https://github.com/princeton-vl/SpatialSense) <!-- 08-19 -->

<a name="sec-6-3-2"></a>

#### 6.3.2. Scene Graph Generation

<p align="center">
  <img src="assets/figures/fig-6-14.jpg" width="72%" alt="Figure 6.14 — Scene graph generation by input modality (top) and sub-task setting (bottom).">
</p>
<p align="center"><sub><b>Figure 6.14.</b> Scene graph generation by input modality (top) and sub-task setting (bottom).</sub></p>

**2025**

- [**STAR: A First-Ever Dataset and a Large-Scale Benchmark for Scene Graph Generation in Large-Size Satellite Imagery** ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2024.3508072) [![Star](https://img.shields.io/github/stars/VisionXLab/STAR-MMRotate.svg?style=social&label=Star)](https://github.com/VisionXLab/STAR-MMRotate) <!-- 25 -->
- [**Generating Actionable Robot Knowledge Bases by Combining 3D Scene Graphs with Robot Ontologies** ![Paper][venue-iros]](https://arxiv.org/abs/2507.11770) <!-- 07-25 -->
- [**DiscoSG: Towards Discourse-Level Text Scene Graph Parsing through Iterative Graph Refinement** ![Paper][venue-emnlp]](https://arxiv.org/abs/2506.15583) [![Star](https://img.shields.io/github/stars/ShaoqLin/DiscoSG.svg?style=social&label=Star)](https://github.com/ShaoqLin/DiscoSG) <!-- 06-25 -->
- [**EgoExOR: An Ego-Exo-Centric Operating Room Dataset for Surgical Activity Understanding** ![Paper][venue-neurips]](https://arxiv.org/abs/2505.24287) [![Star](https://img.shields.io/github/stars/ardamamur/EgoExOR.svg?style=social&label=Star)](https://github.com/ardamamur/EgoExOR) <!-- 05-25 -->
- [**LLM Meets Scene Graph: Can Large Language Models Understand and Generate Scene Graphs? A Benchmark and Empirical Study** ![Paper][venue-acl]](https://arxiv.org/abs/2505.19510) [![Star](https://img.shields.io/github/stars/docworlds/tsg-bench.svg?style=social&label=Star)](https://github.com/docworlds/tsg-bench) <!-- 05-25 -->
- [**MM-OR: A Large Multimodal Operating Room Dataset for Semantic Understanding of High-Intensity Surgical Environments** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.02579) [![Star](https://img.shields.io/github/stars/egeozsoy/MM-OR.svg?style=social&label=Star)](https://github.com/egeozsoy/MM-OR) <!-- 03-25 -->
- [**Universal Scene Graph Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.15005) <!-- 03-25 -->

**2024**

- [**Hierarchical Home Action Understanding with Implicit and Explicit Prior Knowledge** ![Paper][venue-icassp]](https://doi.org/10.1109/ICASSP48485.2024.10445997) <!-- 24 -->
- [**RoboHop: Segment-based Topological Map Representation for Open-World Visual Navigation** ![Paper][venue-icra]](https://arxiv.org/abs/2405.05792) <!-- 05-24 -->
- [**EGTR: Extracting Graph from Transformer for Scene Graph Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.02072) [![Star](https://img.shields.io/github/stars/naver-ai/egtr.svg?style=social&label=Star)](https://github.com/naver-ai/egtr) <!-- 04-24 -->
- [**Hierarchical Open-Vocabulary 3D Scene Graphs for Language-Grounded Robot Navigation** ![Paper][venue-rss]](https://arxiv.org/abs/2403.17846) <!-- 03-24 -->

**2023**

- [**Learning From Interaction-Enhanced Scene Graph for Pedestrian Collision Risk Assessment** ![Paper][venue-t--iv]](https://doi.org/10.1109/TIV.2023.3309274) <!-- 23 -->
- [**Panoptic Video Scene Graph Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.17058) [![Star](https://img.shields.io/github/stars/LilyDaytoy/OpenPVSG.svg?style=social&label=Star)](https://github.com/LilyDaytoy/OpenPVSG) <!-- 11-23 -->
- [**FACTUAL: A Benchmark for Faithful and Consistent Textual Scene Graph Parsing** ![Paper][venue-acl]](https://arxiv.org/abs/2305.17497) [![Star](https://img.shields.io/github/stars/zhuang-li/FactualSceneGraph.svg?style=social&label=Star)](https://github.com/zhuang-li/FactualSceneGraph) <!-- 05-23 -->

**2022**

- [**Toward Driving Scene Understanding: A Paradigm and Benchmark Dataset for Ego-Centric Traffic Scene Graph Representation** ![Paper][venue-paper]](https://doi.org/10.1109/jrfid.2022.3207017) <!-- 22 -->
- [**Panoptic Scene Graph Generation** ![Paper][venue-eccv]](https://arxiv.org/abs/2207.11247) [![Star](https://img.shields.io/github/stars/Jingkang50/OpenPSG.svg?style=social&label=Star)](https://github.com/Jingkang50/OpenPSG) <!-- 07-22 -->
- [**CLIP-Event: Connecting Text and Images with Event Structures** ![Paper][venue-cvpr]](https://arxiv.org/abs/2201.05078) [![Star](https://img.shields.io/github/stars/limanling/clip-event.svg?style=social&label=Star)](https://github.com/limanling/clip-event) <!-- 01-22 -->

**2021**

- [**Target Adaptive Context Aggregation for Video Scene Graph Generation** ![Paper][venue-iccv]](https://arxiv.org/abs/2108.08121) [![Star](https://img.shields.io/github/stars/MCG-NJU/TRACE.svg?style=social&label=Star)](https://github.com/MCG-NJU/TRACE) <!-- 08-21 -->
- [**Spatial-Temporal Transformer for Dynamic Scene Graph Generation** ![Paper][venue-iccv]](https://arxiv.org/abs/2107.12309) [![Star](https://img.shields.io/github/stars/yrcong/STTran.svg?style=social&label=Star)](https://github.com/yrcong/STTran) <!-- 07-21 -->
- [**Bipartite Graph Network With Adaptive Message Passing for Unbiased Scene Graph Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00308) <!-- 04-21 -->
- [**SceneGraphFusion: Incremental 3D Scene Graph Prediction From RGB-D Sequences** ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.14898) [![Star](https://img.shields.io/github/stars/ShunChengWu/SceneGraphFusion.svg?style=social&label=Star)](https://github.com/ShunChengWu/SceneGraphFusion) <!-- 03-21 -->

**2020**

- [**Learning 3D Semantic Scene Graphs From 3D Indoor Reconstructions** ![Paper][venue-cvpr]](https://arxiv.org/abs/2004.03967) <!-- 04-20 -->

**Before 2020**

- [**ConceptNet 5.5: An Open Multilingual Graph of General Knowledge** ![Paper][venue-aaai]](https://doi.org/10.1609/aaai.v31i1.11164) [![Star](https://img.shields.io/github/stars/commonsense/conceptnet5.svg?style=social&label=Star)](https://github.com/commonsense/conceptnet5) <!-- 17 -->
- [**Neural Motifs: Scene Graph Parsing With Global Context** ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.06640) [![Star](https://img.shields.io/github/stars/rowanz/neural-motifs.svg?style=social&label=Star)](https://github.com/rowanz/neural-motifs) <!-- 11-17 -->
- [**Image retrieval using scene graphs** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7298990) <!-- 15 -->

<a name="sec-6-3-3"></a>

#### 6.3.3. Layout Estimation and Room Parsing

<p align="center">
  <img src="assets/figures/fig-6-15.jpg" width="72%" alt="Figure 6.15 — Inputs and output representations of structural layout estimation.">
</p>
<p align="center"><sub><b>Figure 6.15.</b> Inputs and output representations of structural layout estimation.</sub></p>

**2021**

- [**Projecting Your View Attentively: Monocular Road Scene Layout Estimation via Cross-View Transformation** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2021/html/Yang_Projecting_Your_View_Attentively_Monocular_Road_Scene_Layout_Estimation_via_CVPR_2021_paper.html) [![Star](https://img.shields.io/github/stars/JonDoe-297/cross-view.svg?style=social&label=Star)](https://github.com/JonDoe-297/cross-view) <!-- 21 -->
- [**LED2-Net: Monocular 360deg Layout Estimation via Differentiable Depth Rendering** ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00568) [![Star](https://img.shields.io/github/stars/fuenwang/LED2-Net.svg?style=social&label=Star)](https://github.com/fuenwang/LED2-Net) <!-- 04-21 -->

**2020**

- [**AtlantaNet: Inferring the 3D Indoor Layout from a Single 360° Image Beyond the Manhattan World Assumption** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58598-3_26) [![Star](https://img.shields.io/github/stars/crs4/AtlantaNet.svg?style=social&label=Star)](https://github.com/crs4/AtlantaNet) <!-- 20 -->
- [**GeoLayout: Geometry Driven Room Layout Estimation Based on Depth Maps of Planes** ![Paper][venue-eccv]](https://arxiv.org/abs/2008.06286) <!-- 08-20 -->

**Before 2020**

- [**HorizonNet: Learning Room Layout With 1D Representation and Pano Stretch Data Augmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.03861) [![Star](https://img.shields.io/github/stars/sunset1995/HorizonNet.svg?style=social&label=Star)](https://github.com/sunset1995/HorizonNet) <!-- 01-19 -->
- [**LayoutNet: Reconstructing the 3D Room Layout From a Single RGB Image** ![Paper][venue-cvpr]](https://arxiv.org/abs/1803.08999) [![Star](https://img.shields.io/github/stars/zouchuhang/LayoutNet.svg?style=social&label=Star)](https://github.com/zouchuhang/LayoutNet) <!-- 03-18 -->
- [**Learning Informative Edge Maps for Indoor Scene Layout Prediction** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2015.113) <!-- 15 -->
- [**Recovering the spatial layout of cluttered rooms** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2009.5459411) <!-- 09 -->

<a name="sec-6-3-4"></a>

#### 6.3.4. Action Detection

<p align="center">
  <img src="assets/figures/fig-6-17.jpg" width="72%" alt="Figure 6.17 — Action detection: each action instance in an untrimmed video is localized to [&lt;i&gt;t&lt;/i&gt;&lt;sub&gt;&lt;i&gt;s&lt;/i&gt;&lt;/sub&gt;, &lt;i&gt;t&lt;/i&gt;&lt;sub&gt;&lt;i&gt;e&lt;/i&gt;&lt;/">
</p>
<p align="center"><sub><b>Figure 6.17.</b> Action detection: each action instance in an untrimmed video is localized to [<i>t</i><sub><i>s</i></sub>, <i>t</i><sub><i>e</i></sub>] and labeled with class <i>c</i> (top).</sub></p>

**2026**

- [**Synergistic audio-textual cues: A cross-modal framework for weakly-supervised temporal action localization** ![Paper][venue-pattern-recognition]](https://doi.org/10.1016/j.patcog.2026.113526) <!-- 26 -->

**2025**

- [**Pose-Aware Weakly-Supervised Action Segmentation** ![Paper][venue-cvprw]](https://arxiv.org/abs/2504.05700) <!-- 04-25 -->

**2024**

- [**Realigning Confidence with Temporal Saliency Information for Point-Level Weakly-Supervised Temporal Action Localization** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.01745) [![Star](https://img.shields.io/github/stars/zyxia1009/CVPR2024-TSPNet.svg?style=social&label=Star)](https://github.com/zyxia1009/CVPR2024-TSPNet) <!-- 24 -->
- [**Exploiting VLM Localizability and Semantics for Open Vocabulary Action Detection** ![Paper][venue-wacv]](https://arxiv.org/abs/2411.10922) [![Star](https://img.shields.io/github/stars/Cogito2012/OpenMixer.svg?style=social&label=Star)](https://github.com/Cogito2012/OpenMixer) <!-- 11-24 -->
- [**Learning from Observer Gaze: Zero-Shot Attention Prediction Oriented by Human-Object Interaction Recognition** ![Paper][venue-cvpr]](https://arxiv.org/abs/2405.09931) <!-- 05-24 -->
- [**Dual DETRs for Multi-Label Temporal Action Detection** ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.00653) <!-- 03-24 -->

**2022**

- [**FineAction: A Fine-Grained Video Dataset for Temporal Action Localization** ![Paper][venue-tip]](https://doi.org/10.1109/TIP.2022.3217368) [![Star](https://img.shields.io/github/stars/Richard-61/FineAction.svg?style=social&label=Star)](https://github.com/Richard-61/FineAction) <!-- 22 -->
- [**ReAct: Temporal Action Detection with Relational Queries** ![Paper][venue-eccv]](https://arxiv.org/abs/2207.07097) [![Star](https://img.shields.io/github/stars/dingfengshi/ReAct.svg?style=social&label=Star)](https://github.com/dingfengshi/ReAct) <!-- 07-22 -->

**2021**

- [**MoVi: A large multi-purpose human motion and video dataset** ![Paper][venue-plos-one]](https://doi.org/10.1371/journal.pone.0253157) [![Star](https://img.shields.io/github/stars/saeed1262/MoVi-Toolbox.svg?style=social&label=Star)](https://github.com/saeed1262/MoVi-Toolbox) <!-- 21 -->
- [**CoLA: Weakly-Supervised Temporal Action Localization With Snippet Contrastive Learning** ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.16392) [![Star](https://img.shields.io/github/stars/zhang-can/CoLA.svg?style=social&label=Star)](https://github.com/zhang-can/CoLA) <!-- 03-21 -->
- [**Learning Salient Boundary Feature for Anchor-free Temporal Action Localization** ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.13137) [![Star](https://img.shields.io/github/stars/TencentYoutuResearch/ActionDetection-AFSD.svg?style=social&label=Star)](https://github.com/TencentYoutuResearch/ActionDetection-AFSD) <!-- 03-21 -->

**Before 2020**

- [**BSN: Boundary Sensitive Network for Temporal Action Proposal Generation** ![Paper][venue-eccv]](https://arxiv.org/abs/1806.02964) [![Star](https://img.shields.io/github/stars/wzmsltw/BSN-boundary-sensitive-network.pytorch.svg?style=social&label=Star)](https://github.com/wzmsltw/BSN-boundary-sensitive-network.pytorch) <!-- 06-18 -->
- [**A Closer Look at Spatiotemporal Convolutions for Action Recognition** ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.11248) [![Star](https://img.shields.io/github/stars/facebookresearch/VMZ.svg?style=social&label=Star)](https://github.com/facebookresearch/VMZ) <!-- 11-17 -->
- [**Temporal Segment Networks: Towards Good Practices for Deep Action Recognition** ![Paper][venue-eccv]](https://arxiv.org/abs/1608.00859) [![Star](https://img.shields.io/github/stars/yjxiong/temporal-segment-networks.svg?style=social&label=Star)](https://github.com/yjxiong/temporal-segment-networks) <!-- 08-16 -->
- [**ActivityNet: A large-scale video benchmark for human activity understanding** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7298698) <!-- 15 -->
- [**Every Moment Counts: Dense Detailed Labeling of Actions in Complex Videos** ![Paper][venue-ijcv]](https://arxiv.org/abs/1507.05738) <!-- 07-15 -->
- [**Two-Stream Convolutional Networks for Action Recognition in Videos** ![Paper][venue-neurips]](https://arxiv.org/abs/1406.2199) <!-- 06-14 -->

<a name="sec-6-3-5"></a>

#### 6.3.5. Mapping and SLAM

<p align="center">
  <img src="assets/figures/fig-6-20.jpg" width="82%" alt="Figure 6.20 — SLAM module data flow">
</p>
<p align="center"><sub><b>Figure 6.20.</b> SLAM module data flow. Sensor observations feed odometry and place recognition, odometry constraints and verified revisit constraints enter back-end optimization.</sub></p>

**2025**

- [**CU-Multi: A Dataset for Multi-Robot Data Association** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.17576) <!-- 05-25 -->
- [**AirSwarm: Enabling Cost-Effective Multi-UAV Research with COTS drones** ![Paper][venue-iros]](https://arxiv.org/abs/2503.06890) [![Star](https://img.shields.io/github/stars/vvEverett/tello_ros.svg?style=social&label=Star)](https://github.com/vvEverett/tello_ros) <!-- 03-25 -->
- [**KISS-SLAM: A Simple, Robust, and Accurate 3D LiDAR SLAM System With Enhanced Generalization Capabilities** ![Paper][venue-iros]](https://arxiv.org/abs/2503.12660) <!-- 03-25 -->

**2024**

- [**MASt3R-SLAM: Real-Time Dense SLAM with 3D Reconstruction Priors** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.12392) [![Star](https://img.shields.io/github/stars/rmurai0610/MASt3R-SLAM.svg?style=social&label=Star)](https://github.com/rmurai0610/MASt3R-SLAM) <!-- 12-24 -->
- [**Grounding Image Matching in 3D with MASt3R** ![Paper][venue-eccv]](https://arxiv.org/abs/2406.09756) [![Star](https://img.shields.io/github/stars/naver/mast3r.svg?style=social&label=Star)](https://github.com/naver/mast3r) <!-- 06-24 -->

**2023**

- [**DUSt3R: Geometric 3D Vision Made Easy** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.14132) [![Star](https://img.shields.io/github/stars/naver/dust3r.svg?style=social&label=Star)](https://github.com/naver/dust3r) <!-- 12-23 -->
- [**SplaTAM: Splat, Track & Map 3D Gaussians for Dense RGB-D SLAM** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.02126) [![Star](https://img.shields.io/github/stars/spla-tam/SplaTAM.svg?style=social&label=Star)](https://github.com/spla-tam/SplaTAM) <!-- 12-23 -->

**2021**

- [**NICE-SLAM: Neural Implicit Scalable Encoding for SLAM** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.12130) [![Star](https://img.shields.io/github/stars/cvg/nice-slam.svg?style=social&label=Star)](https://github.com/cvg/nice-slam) <!-- 12-21 -->

**Before 2020**

- [**SuperGlue: Learning Feature Matching With Graph Neural Networks** ![Paper][venue-cvpr]](https://arxiv.org/abs/1911.11763) [![Star](https://img.shields.io/github/stars/magicleap/SuperGluePretrainedNetwork.svg?style=social&label=Star)](https://github.com/magicleap/SuperGluePretrainedNetwork) <!-- 11-19 -->
- [**SuperPoint: Self-Supervised Interest Point Detection and Description** ![Paper][venue-cvprw]](https://arxiv.org/abs/1712.07629) [![Star](https://img.shields.io/github/stars/magicleap/SuperPointPretrainedNetwork.svg?style=social&label=Star)](https://github.com/magicleap/SuperPointPretrainedNetwork) <!-- 12-17 -->

<a name="sec-6-4"></a>

### 6.4. Spatio-Temporal Perception

<a name="sec-6-4-1"></a>

#### 6.4.1. Scene Flow Estimation

<p align="center">
  <img src="assets/figures/fig-6-21.jpg" width="72%" alt="Figure 6.21 — Image- and video-based scene flow">
</p>
<p align="center"><sub><b>Figure 6.21.</b> Image- and video-based scene flow. Top row: observation settings and supervision signals.</sub></p>

**2023**

- [**4D Gaussian Splatting for Real-Time Dynamic Scene Rendering** ![Paper][venue-cvpr]](https://arxiv.org/abs/2310.08528) [![Star](https://img.shields.io/github/stars/hustvl/4DGaussians.svg?style=social&label=Star)](https://github.com/hustvl/4DGaussians) <!-- 10-23 -->
- [**DINOv2: Learning Robust Visual Features without Supervision** ![Paper][venue-tmlr]](https://arxiv.org/abs/2304.07193) [![Star](https://img.shields.io/github/stars/facebookresearch/dinov2.svg?style=social&label=Star)](https://github.com/facebookresearch/dinov2) <!-- 04-23 -->

**2020**

- [**RAFT-3D: Scene Flow Using Rigid-Motion Embeddings** ![Paper][venue-cvpr]](https://arxiv.org/abs/2012.00726) [![Star](https://img.shields.io/github/stars/princeton-vl/RAFT-3D.svg?style=social&label=Star)](https://github.com/princeton-vl/RAFT-3D) <!-- 12-20 -->
- [**D-NeRF: Neural Radiance Fields for Dynamic Scenes** ![Paper][venue-cvpr]](https://arxiv.org/abs/2011.13961) <!-- 11-20 -->
- [**Nerfies: Deformable Neural Radiance Fields** ![Paper][venue-iccv]](https://arxiv.org/abs/2011.12948) [![Star](https://img.shields.io/github/stars/google/nerfies.svg?style=social&label=Star)](https://github.com/google/nerfies) <!-- 11-20 -->
- [**Neural Scene Flow Fields for Space-Time View Synthesis of Dynamic Scenes** ![Paper][venue-cvpr]](https://arxiv.org/abs/2011.13084) <!-- 11-20 -->

**Before 2020**

- [**SENSE: A Shared Encoder Network for Scene-Flow Estimation** ![Paper][venue-iccv]](https://arxiv.org/abs/1910.12361) [![Star](https://img.shields.io/github/stars/NVlabs/SENSE.svg?style=social&label=Star)](https://github.com/NVlabs/SENSE) <!-- 10-19 -->
- [**3D Scene Flow Estimation with a Piecewise Rigid Scene Model** ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-015-0806-0) <!-- 15 -->

<a name="sec-6-4-2"></a>

#### 6.4.2. Object Tracking

<p align="center">
  <img src="assets/figures/fig-6-22.jpg" width="72%" alt="Figure 6.22 — Object-tracking subtasks: (a) single object tracking (SOT) from an initial box, (b) multiple object tracking (MOT) with identity-c">
</p>
<p align="center"><sub><b>Figure 6.22.</b> Object-tracking subtasks: (a) single object tracking (SOT) from an initial box, (b) multiple object tracking (MOT) with identity-consistent boxes, (c) multiple object tracking and segmentation (MOTS) with per-frame masks, (d) 3D multi-object tracking (3D-MOT) of oriented boxes from LiDAR or camera input, (e) pose and landmark tracking, and (f) panoptic tracking with semantic classes for stuff and persistent instance IDs for things.</sub></p>

**2025**

- [**UASTrack: A Unified Adaptive Selection Framework with Modality-Customization in Single Object Tracking** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.18220) <!-- 02-25 -->

**2024**

- [**SAM 2: Segment Anything in Images and Videos** ![Paper][venue-iclr]](https://arxiv.org/abs/2408.00714) [![Star](https://img.shields.io/github/stars/facebookresearch/sam2.svg?style=social&label=Star)](https://github.com/facebookresearch/sam2) <!-- 08-24 -->
- [**LaMOT: Language-Guided Multi-Object Tracking** ![Paper][venue-icra]](https://arxiv.org/abs/2406.08324) [![Star](https://img.shields.io/github/stars/Nathan-Li123/LaMOT.svg?style=social&label=Star)](https://github.com/Nathan-Li123/LaMOT) <!-- 06-24 -->
- [**OneTracker: Unifying Visual Object Tracking with Foundation Models and Efficient Tuning** ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.09634) <!-- 03-24 -->
- [**UniVS: Unified and Universal Video Segmentation with Prompts as Queries** ![Paper][venue-cvpr]](https://arxiv.org/abs/2402.18115) [![Star](https://img.shields.io/github/stars/MinghanLi/UniVS.svg?style=social&label=Star)](https://github.com/MinghanLi/UniVS) <!-- 02-24 -->

**2023**

- [**Single-Model and Any-Modality for Video Object Tracking** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.15851) [![Star](https://img.shields.io/github/stars/Zongwei97/UnTrack.svg?style=social&label=Star)](https://github.com/Zongwei97/UnTrack) <!-- 11-23 -->
- [**Segment Anything** ![Paper][venue-iccv]](https://arxiv.org/abs/2304.02643) [![Star](https://img.shields.io/github/stars/facebookresearch/segment-anything.svg?style=social&label=Star)](https://github.com/facebookresearch/segment-anything) <!-- 04-23 -->

**2022**

- [**Decoupling Features in Hierarchical Propagation for Video Object Segmentation** ![Paper][venue-neurips]](https://arxiv.org/abs/2210.09782) [![Star](https://img.shields.io/github/stars/z-x-yang/AOT.svg?style=social&label=Star)](https://github.com/z-x-yang/AOT) <!-- 10-22 -->
- [**Towards Grand Unification of Object Tracking** ![Paper][venue-eccv]](https://arxiv.org/abs/2207.07078) [![Star](https://img.shields.io/github/stars/MasterBin-IIAU/Unicorn.svg?style=social&label=Star)](https://github.com/MasterBin-IIAU/Unicorn) <!-- 07-22 -->
- [**XMem: Long-Term Video Object Segmentation with an Atkinson-Shiffrin Memory Model** ![Paper][venue-eccv]](https://arxiv.org/abs/2207.07115) [![Star](https://img.shields.io/github/stars/hkchengrex/XMem.svg?style=social&label=Star)](https://github.com/hkchengrex/XMem) <!-- 07-22 -->
- [**Joint Feature Learning and Relation Modeling for Tracking: A One-Stream Framework** ![Paper][venue-eccv]](https://arxiv.org/abs/2203.11991) [![Star](https://img.shields.io/github/stars/botaoye/OSTrack.svg?style=social&label=Star)](https://github.com/botaoye/OSTrack) <!-- 03-22 -->
- [**Unified Transformer Tracker for Object Tracking** ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.15175) [![Star](https://img.shields.io/github/stars/Flowerfan/Trackron.svg?style=social&label=Star)](https://github.com/Flowerfan/Trackron) <!-- 03-22 -->

**2021**

- [**FairMOT: On the Fairness of Detection and Re-identification in Multiple Object Tracking** ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-021-01513-4) [![Star](https://img.shields.io/github/stars/ifzhang/FairMOT.svg?style=social&label=Star)](https://github.com/ifzhang/FairMOT) <!-- 21 -->
- [**DanceTrack: Multi-Object Tracking in Uniform Appearance and Diverse Motion** ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.14690) [![Star](https://img.shields.io/github/stars/DanceTrack/DanceTrack.svg?style=social&label=Star)](https://github.com/DanceTrack/DanceTrack) <!-- 11-21 -->
- [**ByteTrack: Multi-object Tracking by Associating Every Detection Box** ![Paper][venue-eccv]](https://arxiv.org/abs/2110.06864) [![Star](https://img.shields.io/github/stars/FoundationVision/ByteTrack.svg?style=social&label=Star)](https://github.com/FoundationVision/ByteTrack) <!-- 10-21 -->
- [**Do Different Tracking Tasks Require Different Appearance Models?** ![Paper][venue-neurips]](https://arxiv.org/abs/2107.02156) [![Star](https://img.shields.io/github/stars/Zhongdao/UniTrack.svg?style=social&label=Star)](https://github.com/Zhongdao/UniTrack) <!-- 07-21 -->
- [**MOTR: End-to-End Multiple-Object Tracking with Transformer** ![Paper][venue-eccv]](https://arxiv.org/abs/2105.03247) [![Star](https://img.shields.io/github/stars/megvii-research/MOTR.svg?style=social&label=Star)](https://github.com/megvii-research/MOTR) <!-- 05-21 -->
- [**Learning Spatio-Temporal Transformer for Visual Tracking** ![Paper][venue-iccv]](https://arxiv.org/abs/2103.17154) [![Star](https://img.shields.io/github/stars/researchmm/Stark.svg?style=social&label=Star)](https://github.com/researchmm/Stark) <!-- 03-21 -->
- [**Towards More Flexible and Accurate Object Tracking With Natural Language: Algorithms and Benchmark** ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.16746) [![Star](https://img.shields.io/github/stars/wangxiao5791509/TNL2K_evaluation_toolkit.svg?style=social&label=Star)](https://github.com/wangxiao5791509/TNL2K_evaluation_toolkit) <!-- 03-21 -->
- [**Transformer Tracking** ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.15436) [![Star](https://img.shields.io/github/stars/chenxin-dlut/TransT.svg?style=social&label=Star)](https://github.com/chenxin-dlut/TransT) <!-- 03-21 -->
- [**TrackFormer: Multi-Object Tracking with Transformers** ![Paper][venue-cvpr]](https://arxiv.org/abs/2101.02702) [![Star](https://img.shields.io/github/stars/timmeinhardt/trackformer.svg?style=social&label=Star)](https://github.com/timmeinhardt/trackformer) <!-- 01-21 -->

**2020**

- [**Center-Based 3D Object Detection and Tracking** ![Paper][venue-cvpr]](https://arxiv.org/abs/2006.11275) [![Star](https://img.shields.io/github/stars/tianweiy/CenterPoint.svg?style=social&label=Star)](https://github.com/tianweiy/CenterPoint) <!-- 06-20 -->
- [**RoboTHOR: An Open Simulation-to-Real Embodied AI Platform** ![Paper][venue-cvpr]](https://arxiv.org/abs/2004.06799) [![Star](https://img.shields.io/github/stars/allenai/ai2thor.svg?style=social&label=Star)](https://github.com/allenai/ai2thor) <!-- 04-20 -->
- [**Tracking Objects as Points** ![Paper][venue-eccv]](https://arxiv.org/abs/2004.01177) [![Star](https://img.shields.io/github/stars/xingyizhou/CenterTrack.svg?style=social&label=Star)](https://github.com/xingyizhou/CenterTrack) <!-- 04-20 -->

**Before 2020**

- [**Scalability in Perception for Autonomous Driving: Waymo Open Dataset** ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.04838) <!-- 12-19 -->
- [**Learning Discriminative Model Prediction for Tracking** ![Paper][venue-iccv]](https://arxiv.org/abs/1904.07220) [![Star](https://img.shields.io/github/stars/visionml/pytracking.svg?style=social&label=Star)](https://github.com/visionml/pytracking) <!-- 04-19 -->
- [**LaSOT: A High-Quality Benchmark for Large-Scale Single Object Tracking** ![Paper][venue-cvpr]](https://arxiv.org/abs/1809.07845) <!-- 09-18 -->

<a name="sec-6-4-3"></a>

#### 6.4.3. Temporal Localization

<p align="center">
  <img src="assets/figures/fig-6-25.jpg" width="72%" alt="Figure 6.25 — Six settings of temporal localization">
</p>
<p align="center"><sub><b>Figure 6.25.</b> Six settings of temporal localization. Top row (TAL): (a) offline detection of <i>K</i> classes, (b) online detection of action starts, (c) weakly supervised training from video-level labels.</sub></p>

**2024**

- [**TE-TAD: Towards Full End-to-End Temporal Action Detection via Time-Aligned Coordinate Expression** ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.02405) [![Star](https://img.shields.io/github/stars/Dotori-HJ/TE-TAD.svg?style=social&label=Star)](https://github.com/Dotori-HJ/TE-TAD) <!-- 04-24 -->
- [**Test-Time Zero-Shot Temporal Action Localization** ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.05426) [![Star](https://img.shields.io/github/stars/benedettaliberatori/T3AL.svg?style=social&label=Star)](https://github.com/benedettaliberatori/T3AL) <!-- 04-24 -->

**2023**

- [**TriDet: Temporal Action Detection with Relative Boundary Modeling** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.07347) [![Star](https://img.shields.io/github/stars/dingfengshi/TriDet.svg?style=social&label=Star)](https://github.com/dingfengshi/TriDet) <!-- 03-23 -->
- [**VideoMAE V2: Scaling Video Masked Autoencoders with Dual Masking** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.16727) [![Star](https://img.shields.io/github/stars/OpenGVLab/VideoMAEv2.svg?style=social&label=Star)](https://github.com/OpenGVLab/VideoMAEv2) <!-- 03-23 -->

**2022**

- [**AxIoU: An Axiomatically Justified Measure for Video Moment Retrieval** ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.16062) <!-- 03-22 -->
- [**VideoMAE: Masked Autoencoders are Data-Efficient Learners for Self-Supervised Video Pre-Training** ![Paper][venue-neurips]](https://arxiv.org/abs/2203.12602) [![Star](https://img.shields.io/github/stars/MCG-NJU/VideoMAE.svg?style=social&label=Star)](https://github.com/MCG-NJU/VideoMAE) <!-- 03-22 -->

**2021**

- [**QVHighlights: Detecting Moments and Highlights in Videos via Natural Language Queries** ![Paper][venue-neurips]](https://arxiv.org/abs/2107.09609) [![Star](https://img.shields.io/github/stars/jayleicn/moment_detr.svg?style=social&label=Star)](https://github.com/jayleicn/moment_detr) <!-- 07-21 -->

**2020**

- [**TVR: A Large-Scale Dataset for Video-Subtitle Moment Retrieval** ![Paper][venue-eccv]](https://arxiv.org/abs/2001.09099) [![Star](https://img.shields.io/github/stars/jayleicn/TVCaption.svg?style=social&label=Star)](https://github.com/jayleicn/TVCaption) <!-- 01-20 -->

**Before 2020**

- [**Localizing Moments in Video with Natural Language** ![Paper][venue-iccv]](https://arxiv.org/abs/1708.01641) <!-- 08-17 -->
- [**TALL: Temporal Activity Localization via Language Query** ![Paper][venue-iccv]](https://arxiv.org/abs/1705.02101) [![Star](https://img.shields.io/github/stars/jiyanggao/TALL.svg?style=social&label=Star)](https://github.com/jiyanggao/TALL) <!-- 05-17 -->

<a name="sec-6-5"></a>

### 6.5. Multimodal Spatial Perception

<a name="sec-6-5-1"></a>

#### 6.5.1. Audio-Visual Spatial Localization

<p align="center">
  <img src="assets/figures/fig-6-26.jpg" width="72%" alt="Figure 6.26 — Audio-visual spatial localization">
</p>
<p align="center"><sub><b>Figure 6.26.</b> Audio-visual spatial localization. Top: task outputs for (i) VSSL, (ii) ASD, (iii) AV-SELD, (iv) 2.5D localization, and (v) 3D localization and tracking.</sub></p>

**2023**

- [**STARSS23: An Audio-Visual Dataset of Spatial Recordings of Real Scenes with Spatiotemporal Annotations of Sound Events** ![Paper][venue-neurips]](https://arxiv.org/abs/2306.09126) [![Star](https://img.shields.io/github/stars/sony/audio-visual-seld-dcase2023.svg?style=social&label=Star)](https://github.com/sony/audio-visual-seld-dcase2023) <!-- 06-23 -->

**2022**

- [**A Closer Look at Weakly-Supervised Audio-Visual Source Localization** ![Paper][venue-neurips]](https://arxiv.org/abs/2209.09634) [![Star](https://img.shields.io/github/stars/stoneMo/SLAVC.svg?style=social&label=Star)](https://github.com/stoneMo/SLAVC) <!-- 08-22 -->

**2021**

- [**Is Someone Speaking?: Exploring Long-term Temporal Features for Audio-visual Active Speaker Detection** ![Paper][venue-acmmm]](https://arxiv.org/abs/2107.06592) [![Star](https://img.shields.io/github/stars/TaoRuijie/TalkNet-ASD.svg?style=social&label=Star)](https://github.com/TaoRuijie/TalkNet-ASD) <!-- 07-21 -->
- [**How to Design a Three-Stage Architecture for Audio-Visual Active Speaker Detection in the Wild** ![Paper][venue-iccv]](https://arxiv.org/abs/2106.03932) [![Star](https://img.shields.io/github/stars/okankop/ASDNet.svg?style=social&label=Star)](https://github.com/okankop/ASDNet) <!-- 06-21 -->
- [**Localizing Visual Sounds the Hard Way** ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.02691) <!-- 04-21 -->

**2020**

- [**SoundSpaces: Audio-Visual Navigation in 3D Environments** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58539-6_2) [![Star](https://img.shields.io/github/stars/facebookresearch/sound-spaces.svg?style=social&label=Star)](https://github.com/facebookresearch/sound-spaces) <!-- 20 -->
- [**Multiple Sound Sources Localization from Coarse to Fine** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.06355) [![Star](https://img.shields.io/github/stars/shvdiwnkozbw/Multi-Source-Sound-Localization.svg?style=social&label=Star)](https://github.com/shvdiwnkozbw/Multi-Source-Sound-Localization) <!-- 07-20 -->
- [**VisualEchoes: Spatial Image Representation Learning Through Echolocation** ![Paper][venue-eccv]](https://arxiv.org/abs/2005.01616) <!-- 05-20 -->

<a name="sec-6-5-2"></a>

#### 6.5.2. Vision-Language Grounding

<p align="center">
  <img src="assets/figures/fig-6-27.jpg" width="82%" alt="Figure 6.27 — Vision-language grounding task variants: (i) REC / RES, (ii) generalized REC / RES with zero, one, or multiple targets, (iii) reas">
</p>
<p align="center"><sub><b>Figure 6.27.</b> Vision-language grounding task variants: (i) REC / RES, (ii) generalized REC / RES with zero, one, or multiple targets, (iii) reasoning grounding, (iv) video referring and reasoning grounding, (v) 3D and embodied grounding.</sub></p>

**2026**

- [**Image Generators are Generalist Vision Learners** ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.20329) <!-- 04-26 -->
- [**Moondream Segmentation: From Words to Masks** ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.02593) <!-- 04-26 -->
- [**3D-DRES: Detailed 3D Referring Expression Segmentation** ![Paper][venue-aaai]](https://arxiv.org/abs/2603.02896) <!-- 03-26 -->
- [**Ref-Adv: Exploring MLLM Visual Reasoning in Referring Expression Tasks** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.23898) [![Star](https://img.shields.io/github/stars/dddraxxx/Ref-Adv.svg?style=social&label=Star)](https://github.com/dddraxxx/Ref-Adv) <!-- 02-26 -->

**2025**

- [**Decoupled Motion Expression Video Segmentation** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Fang_Decoupled_Motion_Expression_Video_Segmentation_CVPR_2025_paper.html) <!-- 25 -->
- [**Refer to Any Segmentation Mask Group with Vision-Language Prompts** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.02029) <!-- 25 -->
- [**GroundingME: Exposing the Visual Grounding Gap in MLLMs through Multi-Dimensional Evaluation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2512.17495) [![Star](https://img.shields.io/github/stars/lirang04/GroundingME.svg?style=social&label=Star)](https://github.com/lirang04/GroundingME) <!-- 12-25 -->
- [**SAM 3: Segment Anything with Concepts** ![Paper][venue-iclr]](https://arxiv.org/abs/2511.16719) [![Star](https://img.shields.io/github/stars/facebookresearch/sam3.svg?style=social&label=Star)](https://github.com/facebookresearch/sam3) <!-- 11-25 -->
- [**Dr.V : A Hierarchical Perception-Temporal-Cognition Framework to Diagnose Video Hallucination by Fine-Grained Spatial-Temporal Grounding** ![Paper][venue-ijcv]](https://arxiv.org/abs/2509.11866) [![Star](https://img.shields.io/github/stars/Eurekaleo/Dr.V.svg?style=social&label=Star)](https://github.com/Eurekaleo/Dr.V) <!-- 09-25 -->
- [**DeepEyes: Incentivizing "Thinking with Images" via Reinforcement Learning** ![Paper][venue-iclr]](https://arxiv.org/abs/2505.14362) [![Star](https://img.shields.io/github/stars/Visual-Agent/DeepEyes.svg?style=social&label=Star)](https://github.com/Visual-Agent/DeepEyes) <!-- 05-25 -->
- [**Seed1.5-VL Technical Report** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.07062) [![Star](https://img.shields.io/github/stars/ByteDance-Seed/Seed1.5-VL.svg?style=social&label=Star)](https://github.com/ByteDance-Seed/Seed1.5-VL) <!-- 05-25 -->
- [**InternVL3: Exploring Advanced Training and Test-Time Recipes for Open-Source Multimodal Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.10479) [![Star](https://img.shields.io/github/stars/OpenGVLab/InternVL.svg?style=social&label=Star)](https://github.com/OpenGVLab/InternVL) <!-- 04-25 -->
- [**MMR: A Large-scale Benchmark Dataset for Multi-target and Multi-granularity Reasoning Segmentation** ![Paper][venue-iclr]](https://arxiv.org/abs/2503.13881) [![Star](https://img.shields.io/github/stars/jdg900/MMR.svg?style=social&label=Star)](https://github.com/jdg900/MMR) <!-- 03-25 -->
- [**SegAgent: Exploring Pixel Understanding Capabilities in MLLMs by Imitating Human Annotator Trajectories** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.08625) [![Star](https://img.shields.io/github/stars/aim-uofa/SegAgent.svg?style=social&label=Star)](https://github.com/aim-uofa/SegAgent) <!-- 03-25 -->
- [**Qwen2.5-VL Technical Report** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.13923) [![Star](https://img.shields.io/github/stars/QwenLM/Qwen3-VL.svg?style=social&label=Star)](https://github.com/QwenLM/Qwen3-VL) <!-- 02-25 -->
- [**Sa2VA: Marrying SAM2 with MLLM for Dense Grounded Understanding of Images and Videos** ![Paper][venue-tpami]](https://arxiv.org/abs/2501.04001) [![Star](https://img.shields.io/github/stars/bytedance/Sa2VA.svg?style=social&label=Star)](https://github.com/bytedance/Sa2VA) <!-- 01-25 -->

**2024**

- [**Expanding Performance Boundaries of Open-Source Multimodal Models with Model, Data, and Test-Time Scaling** ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.05271) [![Star](https://img.shields.io/github/stars/OpenGVLab/InternVL.svg?style=social&label=Star)](https://github.com/OpenGVLab/InternVL) <!-- 12-24 -->
- [**ReferevErything: Towards Segmenting Everything we can Speak of in Videos** ![Paper][venue-iccv]](https://arxiv.org/abs/2410.23287) <!-- 10-24 -->
- [**VISA: Reasoning Video Object Segmentation via Large Language Models** ![Paper][venue-eccv]](https://arxiv.org/abs/2407.11325) [![Star](https://img.shields.io/github/stars/cilinyan/VISA.svg?style=social&label=Star)](https://github.com/cilinyan/VISA) <!-- 07-24 -->
- [**Revisiting Referring Expression Comprehension Evaluation in the Era of Large Multimodal Models** ![Paper][venue-cvprw]](https://arxiv.org/abs/2406.16866) [![Star](https://img.shields.io/github/stars/JierunChen/Ref-L4.svg?style=social&label=Star)](https://github.com/JierunChen/Ref-L4) <!-- 06-24 -->
- [**3D-VLA: A 3D Vision-Language-Action Generative World Model** ![Paper][venue-icml]](https://arxiv.org/abs/2403.09631) <!-- 03-24 -->
- [**Grounded SAM: Assembling Open-World Models for Diverse Visual Tasks** ![Paper][venue-arxiv]](https://arxiv.org/abs/2401.14159) [![Star](https://img.shields.io/github/stars/IDEA-Research/Grounded-Segment-Anything.svg?style=social&label=Star)](https://github.com/IDEA-Research/Grounded-Segment-Anything) <!-- 01-24 -->

**2023**

- [**Florence-2: Advancing a Unified Representation for a Variety of Vision Tasks** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.06242) [![Star](https://img.shields.io/github/stars/retkowsky/florence-2.svg?style=social&label=Star)](https://github.com/retkowsky/florence-2) <!-- 11-23 -->
- [**Ferret: Refer and Ground Anything Anywhere at Any Granularity** ![Paper][venue-iclr]](https://arxiv.org/abs/2310.07704) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ml-ferret.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ml-ferret) <!-- 10-23 -->
- [**LISA: Reasoning Segmentation via Large Language Model** ![Paper][venue-cvpr]](https://arxiv.org/abs/2308.00692) [![Star](https://img.shields.io/github/stars/JIA-Lab-research/LISA.svg?style=social&label=Star)](https://github.com/JIA-Lab-research/LISA) <!-- 08-23 -->
- [**Beyond One-to-One: Rethinking the Referring Image Segmentation** ![Paper][venue-iccv]](https://arxiv.org/abs/2308.13853) [![Star](https://img.shields.io/github/stars/toggle1995/RIS-DMMI.svg?style=social&label=Star)](https://github.com/toggle1995/RIS-DMMI) <!-- 08-23 -->
- [**GRES: Generalized Referring Expression Segmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.00968) [![Star](https://img.shields.io/github/stars/henghuiding/ReLA.svg?style=social&label=Star)](https://github.com/henghuiding/ReLA) <!-- 06-23 -->
- [**Grounding DINO: Marrying DINO with Grounded Pre-training for Open-Set Object Detection** ![Paper][venue-eccv]](https://arxiv.org/abs/2303.05499) [![Star](https://img.shields.io/github/stars/IDEA-Research/GroundingDINO.svg?style=social&label=Star)](https://github.com/IDEA-Research/GroundingDINO) <!-- 03-23 -->

<a name="sec-7"></a>

## 7. Spatial Reasoning

[Read Chapter 7](https://spatial-agi.github.io/read/chapter-7/) · [Chapter references](bib/chapters/07.md) · [本章中文清单](README.zh-CN.md#sec-7)

<a name="sec-7-1"></a>

### 7.1. Rule-based Symbolic Spatial Reasoning

<a name="sec-7-1-1"></a>

#### 7.1.1. Geometric and Algebraic Reasoning

<p align="center">
  <img src="assets/figures/fig-7-1.jpg" width="82%" alt="Figure 7.1 — Abstract task formulation of geometric and algebraic reasoning: (i) local spatial measurements and system models are mapped by (ii">
</p>
<p align="center"><sub><b>Figure 7.1.</b> Abstract task formulation of geometric and algebraic reasoning: (i) local spatial measurements and system models are mapped by (ii) a core of reusable symbolic formalisms to (iii) analyzable, verifiable spatial outputs.</sub></p>

**2026**

- [**RichMap: A Reachability Map Balancing Precision, Efficiency, and Flexibility for Rich Robot Manipulation Tasks** ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.06778) <!-- 04-26 -->

**2021**

- [**Habitat-Matterport 3D Dataset (HM3D): 1000 Large-scale 3D Environments for Embodied AI** ![Paper][venue-neurips]](https://arxiv.org/abs/2109.08238) [![Star](https://img.shields.io/github/stars/facebookresearch/habitat-matterport3d-dataset.svg?style=social&label=Star)](https://github.com/facebookresearch/habitat-matterport3d-dataset) <!-- 09-21 -->
- [**Online Extrinsic Calibration Based on Per-Sensor Ego-Motion Using Dual Quaternions** ![Paper][venue-ra--l]](https://arxiv.org/abs/2101.11440) [![Star](https://img.shields.io/github/stars/uulm-mrm/excalibur.svg?style=social&label=Star)](https://github.com/uulm-mrm/excalibur) <!-- 01-21 -->

**2020**

- [**4Seasons: A Cross-Season Dataset for Multi-Weather SLAM in Autonomous Driving** ![Paper][venue-gcpr]](https://arxiv.org/abs/2009.06364) <!-- 09-20 -->

**Before 2020**

- [**Benchmarking 6DOF Outdoor Visual Localization in Changing Conditions** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_cvpr_2018/html/Sattler_Benchmarking_6DOF_Outdoor_CVPR_2018_paper.html) <!-- 18 -->
- [**A micro Lie theory for state estimation in robotics** ![Paper][venue-arxiv]](https://arxiv.org/abs/1812.01537) [![Star](https://img.shields.io/github/stars/artivis/manif.svg?style=social&label=Star)](https://github.com/artivis/manif) <!-- 12-18 -->
- [**Modern Robotics: Mechanics, Planning, and Control** ![Paper][venue-book]](https://doi.org/10.1017/9781316661239) <!-- 17 -->
- [**Large-Scale Data for Multiple-View Stereopsis** ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-016-0902-9) <!-- 16 -->
- [**A benchmark for the evaluation of RGB-D SLAM systems** ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2012.6385773) <!-- 12 -->
- [**Probabilistic Robotics** ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780262201629) <!-- 05 -->
- [**An Efficient Solution to the Five-Point Relative Pose Problem** ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2004.17) <!-- 04 -->
- [**Hand-Eye Calibration Using Dual Quaternions** ![Paper][venue-ijrr]](https://doi.org/10.1177/02783649922066213) <!-- 99 -->
- [**In Defense of the Eight-Point Algorithm** ![Paper][venue-tpami]](https://doi.org/10.1109/34.601246) <!-- 97 -->
- [**A unified approach for motion and force control of robot manipulators: The operational space formulation** ![Paper][venue-t--ro]](https://doi.org/10.1109/JRA.1987.1087068) <!-- 87 -->
- [**Art Gallery Theorems and Algorithms** ![Paper][venue-book]](https://openalex.org/W2094658339) <!-- 87 -->
- [**Inverse Kinematic Solutions With Singularity Robustness for Robot Manipulator Control** ![Paper][venue-paper]](https://doi.org/10.1115/1.3143764) <!-- 86 -->
- [**Animating rotation with quaternion curves** ![Paper][venue-siggraph]](https://doi.org/10.1145/325334.325242) <!-- 85 -->
- [**A computer algorithm for reconstructing a scene from two projections** ![Paper][venue-nature]](https://doi.org/10.1038/293133a0) <!-- 81 -->
- [**Random Sample Consensus: A Paradigm for Model Fitting with Applications to Image Analysis and Automated Cartography** ![Paper][venue-cacm]](https://doi.org/10.1145/358669.358692) <!-- 81 -->

<a name="sec-7-1-2"></a>

#### 7.1.2. Physical Reasoning

<p align="center">
  <img src="assets/figures/fig-7-2.jpg" width="82%" alt="Figure 7.2 — Physics-aware spatial reasoning in robotics: (a) grasp stability from contact forces and friction cones, (b) planar pushing under ">
</p>
<p align="center"><sub><b>Figure 7.2.</b> Physics-aware spatial reasoning in robotics: (a) grasp stability from contact forces and friction cones, (b) planar pushing under quasi-static assumptions, and (c) stacking stability under equilibrium and support constraints.</sub></p>

**2022**

- [**ComPhy: Compositional Physical Reasoning of Objects and Events from Videos** ![Paper][venue-iclr]](https://arxiv.org/abs/2205.01089) <!-- 05-22 -->

**2021**

- [**PlasticineLab: A Soft-Body Manipulation Benchmark with Differentiable Physics** ![Paper][venue-iclr]](https://arxiv.org/abs/2104.03311) [![Star](https://img.shields.io/github/stars/hzaskywalker/PlasticineLab.svg?style=social&label=Star)](https://github.com/hzaskywalker/PlasticineLab) <!-- 04-21 -->

**2020**

- [**PhyNet: Physics Guided Neural Networks for Particle Drag Force Prediction in Assembly** ![Paper][venue-sdm]](https://doi.org/10.1137/1.9781611976236.63) <!-- 20 -->

**Before 2020**

- [**CLEVRER: Collision Events for Video Representation and Reasoning** ![Paper][venue-iclr]](https://arxiv.org/abs/1910.01442) <!-- 10-19 -->
- [**PHYRE: A New Benchmark for Physical Reasoning** ![Paper][venue-neurips]](https://arxiv.org/abs/1908.05656) [![Star](https://img.shields.io/github/stars/facebookresearch/phyre.svg?style=social&label=Star)](https://github.com/facebookresearch/phyre) <!-- 08-19 -->
- [**ShapeStacks: Learning Vision-Based Physical Intuition for Generalised Object Stacking** ![Paper][venue-eccv]](https://arxiv.org/abs/1804.08018) [![Star](https://img.shields.io/github/stars/ogroth/shapestacks.svg?style=social&label=Star)](https://github.com/ogroth/shapestacks) <!-- 04-18 -->
- [**IntPhys: A Framework and Benchmark for Visual Intuitive Physics Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/1803.07616) [![Star](https://img.shields.io/github/stars/rronan/IntPhys-Baselines.svg?style=social&label=Star)](https://github.com/rronan/IntPhys-Baselines) <!-- 03-18 -->
- [**MuJoCo: A physics engine for model-based control** ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2012.6386109) [![Star](https://img.shields.io/github/stars/google-deepmind/mujoco.svg?style=social&label=Star)](https://github.com/google-deepmind/mujoco) <!-- 12 -->

<a name="sec-7-1-3"></a>

#### 7.1.3. Topological and Graph-based Reasoning

<p align="center">
  <img src="assets/figures/fig-7-3.jpg" width="82%" alt="Figure 7.3 — Abstract task formulation of topological and graph-based reasoning: (i) free space, sensing, start and goal states, and constraint">
</p>
<p align="center"><sub><b>Figure 7.3.</b> Abstract task formulation of topological and graph-based reasoning: (i) free space, sensing, start and goal states, and constraints are turned by (ii) construction and search over a graph <i>G</i> = (<i>V</i>, <i>E</i>, <i>w</i>) into (iii) decision-ready graph artifacts such as collision-free paths, topological maps, coordinated multi-agent trajectories, and coverage plans.</sub></p>

**2023**

- [**Safety‐critical control for robotic systems with uncertain model via control barrier function** ![Paper][venue-paper]](https://doi.org/10.1002/rnc.6585) <!-- 23 -->

**2021**

- [**Neuro-Symbolic Reinforcement Learning with First-Order Logic** ![Paper][venue-emnlp]](https://arxiv.org/abs/2110.10963) <!-- 10-21 -->

**2020**

- [**EECBS: A Bounded-Suboptimal Search for Multi-Agent Path Finding** ![Paper][venue-aaai]](https://arxiv.org/abs/2010.01367) [![Star](https://img.shields.io/github/stars/Jiaoyang-Li/EECBS.svg?style=social&label=Star)](https://github.com/Jiaoyang-Li/EECBS) <!-- 10-20 -->

**Before 2020**

- [**Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks** ![Paper][venue-socs]](https://arxiv.org/abs/1906.08291) <!-- 06-19 -->
- [**1 year, 1000 km: The Oxford RobotCar dataset** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364916679498) <!-- 17 -->
- [**Batch Informed Trees (BIT\*): Sampling-based optimal planning via the heuristically guided search of implicit random geometric graphs** ![Paper][venue-icra]](https://doi.org/10.1109/ICRA.2015.7139620) <!-- 15 -->
- [**Conflict-based search for optimal multi-agent pathfinding** ![Paper][venue-aij]](https://doi.org/10.1016/j.artint.2014.11.006) <!-- 15 -->
- [**Optimal Multirobot Path Planning on Graphs: Complete Algorithms and Effective Heuristics** ![Paper][venue-t--ro]](https://arxiv.org/abs/1507.03290) <!-- 07-15 -->
- [**Suboptimal Variants of the Conflict-Based Search Algorithm for the Multi-Agent Pathfinding Problem** ![Paper][venue-socs]](https://doi.org/10.1609/socs.v5i1.18315) <!-- 14 -->
- [**Benchmarks for Grid-Based Pathfinding** ![Paper][venue-paper]](https://doi.org/10.1109/TCIAIG.2012.2197681) <!-- 12 -->
- [**Sampling-based algorithms for optimal motion planning** ![Paper][venue-ijrr]](https://arxiv.org/abs/1105.1186) <!-- 05-11 -->
- [**Contraction Hierarchies: Faster and Simpler Hierarchical Routing in Road Networks** ![Paper][venue-wea]](https://doi.org/10.1007/978-3-540-68552-4_24) <!-- 08 -->
- [**D\* Lite** ![Paper][venue-aaai]](https://www.aaai.org/Library/AAAI/2002/aaai02-072.php) <!-- 02 -->
- [**Sensor-Based Exploration: The Hierarchical Generalized Voronoi Graph** ![Paper][venue-ijrr]](https://doi.org/10.1177/02783640022066770) <!-- 00 -->
- [**Probabilistic roadmaps for path planning in high-dimensional configuration spaces** ![Paper][venue-t--ro]](https://doi.org/10.1109/70.508439) <!-- 96 -->
- [**A Formal Basis for the Heuristic Determination of Minimum Cost Paths** ![Paper][venue-ieee-trans-syst-sci-cybern]](https://doi.org/10.1109/TSSC.1968.300136) <!-- 68 -->
- [**A note on two problems in connexion with graphs** ![Paper][venue-numerische-mathematik]](https://doi.org/10.1007/BF01386390) <!-- 59 -->

<a name="sec-7-1-4"></a>

#### 7.1.4. Constraint-based Spatial Solving

<p align="center">
  <img src="assets/figures/fig-7-4.jpg" width="82%" alt="Figure 7.4 — Abstract task formulation of constraint-based spatial solving: (i) decision variables and constraints, (ii) a solver core that sat">
</p>
<p align="center"><sub><b>Figure 7.4.</b> Abstract task formulation of constraint-based spatial solving: (i) decision variables and constraints, (ii) a solver core that satisfies or optimizes them, and (iii) feasible trajectories, schedules, and assembly sequences, with feasibility or infeasibility certificates and optimality-gap bounds where supported by the solver and problem formulation.</sub></p>

**2024**

- [**Robust Multi-Agent Pathfinding with Continuous Time** ![Paper][venue-icaps]](https://doi.org/10.1609/icaps.v34i1.31519) <!-- 24 -->
- [**COAST: COnstraints And STreams for Task and Motion Planning** ![Paper][venue-icra]](https://arxiv.org/abs/2405.08572) <!-- 05-24 -->

**2023**

- [**R-LGP: A Reachability-guided Logic-geometric Programming Framework for Optimal Task and Motion Planning on Mobile Manipulators** ![Paper][venue-icra]](https://arxiv.org/abs/2310.02791) <!-- 10-23 -->
- [**ASAP: Automated Sequence Planning for Complex Robotic Assembly with Physical Feasibility** ![Paper][venue-icra]](https://arxiv.org/abs/2309.16909) <!-- 09-23 -->
- [**FurnitureBench: Reproducible Real-World Benchmark for Long-Horizon Complex Manipulation** ![Paper][venue-rss]](https://arxiv.org/abs/2305.12821) [![Star](https://img.shields.io/github/stars/clvrai/furniture-bench.svg?style=social&label=Star)](https://github.com/clvrai/furniture-bench) <!-- 05-23 -->
- [**Certified polyhedral decompositions of collision-free configuration space** ![Paper][venue-ijrr]](https://arxiv.org/abs/2302.12219) <!-- 02-23 -->

**2022**

- [**Motion planning around obstacles with convex optimization** ![Paper][venue-science-robotics]](https://arxiv.org/abs/2205.04422) [![Star](https://img.shields.io/github/stars/mpetersen94/gcs.svg?style=social&label=Star)](https://github.com/mpetersen94/gcs) <!-- 05-22 -->

**2021**

- [**Shortest Paths in Graphs of Convex Sets** ![Paper][venue-siam-j-optim]](https://arxiv.org/abs/2101.11565) [![Star](https://img.shields.io/github/stars/TobiaMarcucci/shortest-paths-in-graphs-of-convex-sets.svg?style=social&label=Star)](https://github.com/TobiaMarcucci/shortest-paths-in-graphs-of-convex-sets) <!-- 01-21 -->

**Before 2020**

- [**PDDLStream: Integrating Symbolic Planners and Blackbox Samplers via Optimistic Adaptive Planning** ![Paper][venue-paper]](https://arxiv.org/abs/1802.08705) [![Star](https://img.shields.io/github/stars/caelan/pddlstream.svg?style=social&label=Star)](https://github.com/caelan/pddlstream) <!-- 02-18 -->
- [**Logic-Geometric Programming: An Optimization-Based Approach to Combined Task and Motion Planning** ![Paper][venue-ijcai]](https://ijcai.org/Abstract/15/274) <!-- 15 -->
- [**Computing Large Convex Regions of Obstacle-Free Space Through Semidefinite Programming** ![Paper][venue-wafr]](https://doi.org/10.1007/978-3-319-16595-0_7) <!-- 14 -->
- [**Motion planning with sequential convex optimization and convex collision checking** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364914528132) <!-- 14 -->
- [**CHOMP: Covariant Hamiltonian optimization for motion planning** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364913488805) <!-- 13 -->
- [**Chance-Constrained Optimal Path Planning With Obstacles** ![Paper][venue-t--ro]](https://doi.org/10.1109/TRO.2011.2161160) <!-- 11 -->

<a name="sec-7-1-5"></a>

#### 7.1.5. Rule-based and Programmatic Reasoning

<p align="center">
  <img src="assets/figures/fig-7-5.jpg" width="82%" alt="Figure 7.5 — Abstract task formulation of rule-based and programmatic reasoning: (i) symbolic task structure, (ii) four representations for exe">
</p>
<p align="center"><sub><b>Figure 7.5.</b> Abstract task formulation of rule-based and programmatic reasoning: (i) symbolic task structure, (ii) four representations for executing decision logic, and (iii) executable plans, reactive policies, and monitored execution traces with replanning after a disturbance.</sub></p>

**2024**

- [**Autonomous Robot Task Execution in Flexible Manufacturing: Integrating PDDL and Behavior Trees in ARIAC 2023** ![Paper][venue-biomimetics]](https://doi.org/10.3390/biomimetics9100612) <!-- 24 -->
- [**BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation** ![Paper][venue-corl]](https://arxiv.org/abs/2403.09227) <!-- 03-24 -->

**2023**

- [**The CRAM Cognitive Architecture for Robot Manipulation in Everyday Activities** ![Paper][venue-arxiv]](https://arxiv.org/abs/2304.14119) <!-- 04-23 -->

**2021**

- [**BEHAVIOR: Benchmark for Everyday Household Activities in Virtual, Interactive, and Ecological Environments** ![Paper][venue-corl]](https://arxiv.org/abs/2108.03332) <!-- 08-21 -->
- [**Habitat 2.0: Training Home Assistants to Rearrange their Habitat** ![Paper][venue-neurips]](https://arxiv.org/abs/2106.14405) [![Star](https://img.shields.io/github/stars/facebookresearch/habitat-lab.svg?style=social&label=Star)](https://github.com/facebookresearch/habitat-lab) <!-- 06-21 -->
- [**Optimized Execution of PDDL Plans using Behavior Trees** ![Paper][venue-aamas]](https://arxiv.org/abs/2101.01964) <!-- 01-21 -->

**2020**

- [**Integrated Task and Motion Planning** ![Paper][venue-annual-review-cras]](https://arxiv.org/abs/2010.01083) <!-- 10-20 -->

**Before 2020**

- [**Behavior Trees in Robotics and AI: An Introduction** ![Paper][venue-book]](https://arxiv.org/abs/1709.00084) [![Star](https://img.shields.io/github/stars/miccol/Behavior-Tree.svg?style=social&label=Star)](https://github.com/miccol/Behavior-Tree) <!-- 08-17 -->
- [**How Behavior Trees modularize robustness and safety in hybrid systems** ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2014.6942752) <!-- 14 -->
- [**Towards a unified behavior trees framework for robot control** ![Paper][venue-icra]](https://doi.org/10.1109/ICRA.2014.6907656) <!-- 14 -->
- [**A robust layered control system for a mobile robot** ![Paper][venue-t--ro]](https://doi.org/10.1109/JRA.1986.1087032) <!-- 86 -->
- [**Rete: A fast algorithm for the many pattern/many object pattern match problem** ![Paper][venue-artificial-intelligence]](https://doi.org/10.1016/0004-3702%2882%2990020-0) <!-- 82 -->
- [**STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving** ![Paper][venue-aij]](https://doi.org/10.1016/0004-3702%2871%2990010-5) <!-- 71 -->

<a name="sec-7-1-6"></a>

#### 7.1.6. Causal Reasoning

<p align="center">
  <img src="assets/figures/fig-7-6.jpg" width="72%" alt="Figure 7.6 — Abstract task formulation of causal reasoning for spatial intelligence: (i) event streams, candidate variables, prior knowledge, a">
</p>
<p align="center"><sub><b>Figure 7.6.</b> Abstract task formulation of causal reasoning for spatial intelligence: (i) event streams, candidate variables, prior knowledge, and interventional data feed (ii) methods that discover and verify causal structure, yielding (iii) causal models, explanations, counterfactual answers, and intervention or prevention strategies.</sub></p>

**2024**

- [**ContPhy: Continuum Physical Concept Learning and Reasoning from Videos** ![Paper][venue-icml]](https://arxiv.org/abs/2402.06119) <!-- 02-24 -->

**2023**

- [**Py-Tetrad and RPy-Tetrad: A New Python Interface with R Support for Tetrad Causal Search** ![Paper][venue-caws]](https://arxiv.org/abs/2308.07346) [![Star](https://img.shields.io/github/stars/cmu-phil/py-tetrad.svg?style=social&label=Star)](https://github.com/cmu-phil/py-tetrad) <!-- 08-23 -->
- [**Causal-learn: Causal Discovery in Python** ![Paper][venue-jmlr]](https://arxiv.org/abs/2307.16405) [![Star](https://img.shields.io/github/stars/py-why/causal-learn.svg?style=social&label=Star)](https://github.com/py-why/causal-learn) <!-- 07-23 -->
- [**Physion++: Evaluating Physical Scene Understanding that Requires Online Inference of Different Physical Properties** ![Paper][venue-neurips]](https://arxiv.org/abs/2306.15668) <!-- 06-23 -->
- [**ManiSkill2: A Unified Benchmark for Generalizable Manipulation Skills** ![Paper][venue-iclr]](https://arxiv.org/abs/2302.04659) [![Star](https://img.shields.io/github/stars/mani-skill/ManiSkill.svg?style=social&label=Star)](https://github.com/mani-skill/ManiSkill) <!-- 02-23 -->

**2022**

- [**DoWhy-GCM: An Extension of DoWhy for Causal Inference in Graphical Causal Models** ![Paper][venue-jmlr]](https://arxiv.org/abs/2206.06821) [![Star](https://img.shields.io/github/stars/py-why/dowhy.svg?style=social&label=Star)](https://github.com/py-why/dowhy) <!-- 06-22 -->

**2021**

- [**NExT-QA: Next Phase of Question-Answering to Explaining Temporal Actions** ![Paper][venue-cvpr]](https://arxiv.org/abs/2105.08276) [![Star](https://img.shields.io/github/stars/doc-doc/NExT-QA.svg?style=social&label=Star)](https://github.com/doc-doc/NExT-QA) <!-- 05-21 -->
- [**SUTD-TrafficQA: A Question Answering Benchmark and an Efficient Network for Video Reasoning Over Traffic Events** ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.15538) [![Star](https://img.shields.io/github/stars/sutdcv/SUTD-TrafficQA.svg?style=social&label=Star)](https://github.com/sutdcv/SUTD-TrafficQA) <!-- 03-21 -->

**Before 2020**

- [**Elements of Causal Inference: Foundations and Learning Algorithms** ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780262037310) <!-- 17 -->
- [**Efficient SAT Approach to Multi-Agent Path Finding Under the Sum of Costs Objective** ![Paper][venue-paper]](https://doi.org/10.3233/978-1-61499-672-9-810) <!-- 16 -->
- [**dReach: δ-Reachability Analysis for Hybrid Systems** ![Paper][venue-tacas]](https://doi.org/10.1007/978-3-662-46681-0_15) <!-- 15 -->
- [**Order-Independent Constraint-Based Causal Structure Learning** ![Paper][venue-jmlr]](https://www.jmlr.org/papers/v15/colombo14a.html) <!-- 14 -->
- [**dReal: An SMT Solver for Nonlinear Theories over the Reals** ![Paper][venue-cade]](https://doi.org/10.1007/978-3-642-38574-2_14) <!-- 13 -->
- [**Estimating High-Dimensional Directed Acyclic Graphs with the PC-Algorithm** ![Paper][venue-jmlr]](https://www.jmlr.org/papers/v8/kalisch07a.html) <!-- 07 -->
- [**Optimal Structure Identification With Greedy Search** ![Paper][venue-jmlr]](https://jmlr.org/papers/v3/chickering02b.html) <!-- 02 -->

<a name="sec-7-2"></a>

### 7.2. Learning-based Spatial Reasoning

<a name="sec-7-2-1"></a>

#### 7.2.1. Implicit Neural Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-8.jpg" width="72%" alt="Figure 7.8 — Four mechanisms for learning spatial representations: (a) relational aggregation (Relation Network, GNN message passing), (b) spat">
</p>
<p align="center"><sub><b>Figure 7.8.</b> Four mechanisms for learning spatial representations: (a) relational aggregation (Relation Network, GNN message passing), (b) spatial attention with multi-scale fusion (FPN), (c) conditional modulation (FiLM), and (d) geometry-aware inductive biases (capsule routing, equivariant features).</sub></p>

**2021**

- [**Twins: Revisiting the Design of Spatial Attention in Vision Transformers** ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2021/hash/4e0928de075538c593fbdabb0c5ef2c3-Abstract.html) [![Star](https://img.shields.io/github/stars/Meituan-AutoML/Twins.svg?style=social&label=Star)](https://github.com/Meituan-AutoML/Twins) <!-- 21 -->
- [**Swin Transformer: Hierarchical Vision Transformer using Shifted Windows** ![Paper][venue-iccv]](https://arxiv.org/abs/2103.14030) [![Star](https://img.shields.io/github/stars/microsoft/Swin-Transformer.svg?style=social&label=Star)](https://github.com/microsoft/Swin-Transformer) <!-- 03-21 -->
- [**Pyramid Vision Transformer: A Versatile Backbone for Dense Prediction without Convolutions** ![Paper][venue-iccv]](https://arxiv.org/abs/2102.12122) [![Star](https://img.shields.io/github/stars/whai362/PVT.svg?style=social&label=Star)](https://github.com/whai362/PVT) <!-- 02-21 -->

**Before 2020**

- [**Gqa: A new dataset for real-world visual reasoning and compositional question answering** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_CVPR_2019/html/Hudson_GQA_A_New_Dataset_for_Real-World_Visual_Reasoning_and_Compositional_CVPR_2019_paper.html) <!-- 19 -->
- [**A simple neural network module for relational reasoning** ![Paper][venue-neurips]](https://arxiv.org/abs/1706.01427) <!-- 06-17 -->
- [**CLEVR: A Diagnostic Dataset for Compositional Language and Elementary Visual Reasoning** ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.06890) <!-- 12-16 -->
- [**Making the V in VQA Matter: Elevating the Role of Image Understanding in Visual Question Answering** ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.00837) <!-- 12-16 -->
- [**Visual7W: Grounded Question Answering in Images** ![Paper][venue-cvpr]](https://arxiv.org/abs/1511.03416) <!-- 11-15 -->

<a name="sec-7-2-2"></a>

#### 7.2.2. Explicit Structured Neural Reasoning

<p align="center">
  <img src="assets/figures/fig-7-10.jpg" width="82%" alt="Figure 7.10 — Four method families for explicit structured neural reasoning, ordered by the intermediate structure &lt;i&gt;S&lt;/i&gt; each exposes: (A) th">
</p>
<p align="center"><sub><b>Figure 7.10.</b> Four method families for explicit structured neural reasoning, ordered by the intermediate structure <i>S</i> each exposes: (A) the MAC recurrent reasoning cell, (B) the Neural State Machine, (C) program-based reasoning, a parse-to-execute pipeline whose executor ranges from neural modules (NMN, IEP) through the symbolic executor of NS-VQA to the quasi-symbolic executor of NS-CL, and (D) LLM-as-program-generator pipelines that call vision tools (e.g., ViperGPT, VisProg, Code-as-Policies).</sub></p>

**2023**

- [**ViperGPT: Visual Inference via Python Execution for Reasoning** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.08128) [![Star](https://img.shields.io/github/stars/cvlab-columbia/viper.svg?style=social&label=Star)](https://github.com/cvlab-columbia/viper) <!-- 03-23 -->

**2022**

- [**Visual Programming: Compositional visual reasoning without training** ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.11559) [![Star](https://img.shields.io/github/stars/allenai/visprog.svg?style=social&label=Star)](https://github.com/allenai/visprog) <!-- 11-22 -->

**Before 2020**

- [**Learning by Abstraction: The Neural State Machine** ![Paper][venue-neurips]](https://arxiv.org/abs/1907.03950) <!-- 07-19 -->
- [**The Neuro-Symbolic Concept Learner: Interpreting Scenes, Words, and Sentences From Natural Supervision** ![Paper][venue-iclr]](https://arxiv.org/abs/1904.12584) [![Star](https://img.shields.io/github/stars/vacancy/NSCL-PyTorch-Release.svg?style=social&label=Star)](https://github.com/vacancy/NSCL-PyTorch-Release) <!-- 04-19 -->
- [**Neural-Symbolic VQA: Disentangling Reasoning from Vision and Language Understanding** ![Paper][venue-neurips]](https://arxiv.org/abs/1810.02338) <!-- 10-18 -->
- [**Compositional Attention Networks for Machine Reasoning** ![Paper][venue-iclr]](https://arxiv.org/abs/1803.03067) [![Star](https://img.shields.io/github/stars/stanfordnlp/mac-network.svg?style=social&label=Star)](https://github.com/stanfordnlp/mac-network) <!-- 03-18 -->
- [**Inferring and Executing Programs for Visual Reasoning** ![Paper][venue-iccv]](https://arxiv.org/abs/1705.03633) [![Star](https://img.shields.io/github/stars/facebookresearch/clevr-iep.svg?style=social&label=Star)](https://github.com/facebookresearch/clevr-iep) <!-- 05-17 -->
- [**Neural Module Networks** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2016.12) <!-- 16 -->

<a name="sec-7-2-3"></a>

#### 7.2.3. Geometry-aware Neural Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-11.jpg" width="72%" alt="Figure 7.11 — Symmetry-driven tasks (top) and geometric neural mechanisms (bottom).">
</p>
<p align="center"><sub><b>Figure 7.11.</b> Symmetry-driven tasks (top) and geometric neural mechanisms (bottom).</sub></p>

**2024**

- [**Towards Geometric Normalization Techniques in SE(3) Equivariant Graph Neural Networks for Physical Dynamics Simulations** ![Paper][venue-ijcai]](https://www.ijcai.org/proceedings/2024/661) <!-- 24 -->

**2022**

- [**MACE: Higher Order Equivariant Message Passing Neural Networks for Fast and Accurate Force Fields** ![Paper][venue-neurips]](https://arxiv.org/abs/2206.07697) [![Star](https://img.shields.io/github/stars/ACEsuit/mace.svg?style=social&label=Star)](https://github.com/ACEsuit/mace) <!-- 06-22 -->

**2021**

- [**Vector Neurons: A General Framework for SO(3)-Equivariant Networks** ![Paper][venue-iccv]](https://arxiv.org/abs/2104.12229) [![Star](https://img.shields.io/github/stars/FlyingGiraffe/vnn.svg?style=social&label=Star)](https://github.com/FlyingGiraffe/vnn) <!-- 04-21 -->

**2020**

- [**SE(3)-Transformers: 3D Roto-Translation Equivariant Attention Networks** ![Paper][venue-neurips]](https://arxiv.org/abs/2006.10503) [![Star](https://img.shields.io/github/stars/FabianFuchsML/se3-transformer-public.svg?style=social&label=Star)](https://github.com/FabianFuchsML/se3-transformer-public) <!-- 06-20 -->

**Before 2020**

- [**General E(2)-Equivariant Steerable CNNs** ![Paper][venue-neurips]](https://arxiv.org/abs/1911.08251) [![Star](https://img.shields.io/github/stars/QUVA-Lab/e2cnn.svg?style=social&label=Star)](https://github.com/QUVA-Lab/e2cnn) <!-- 11-19 -->
- [**Deep Sets** ![Paper][venue-neurips]](https://arxiv.org/abs/1703.06114) [![Star](https://img.shields.io/github/stars/manzilzaheer/DeepSets.svg?style=social&label=Star)](https://github.com/manzilzaheer/DeepSets) <!-- 03-17 -->
- [**PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.00593) <!-- 12-16 -->
- [**Steerable CNNs** ![Paper][venue-iclr]](https://arxiv.org/abs/1612.08498) <!-- 12-16 -->
- [**Group Equivariant Convolutional Networks** ![Paper][venue-icml]](https://arxiv.org/abs/1602.07576) <!-- 02-16 -->

<a name="sec-7-2-4"></a>

#### 7.2.4. Differentiable Optimization Layers for Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-12.jpg" width="82%" alt="Figure 7.12 — Differentiable optimization layers for spatial reasoning">
</p>
<p align="center"><sub><b>Figure 7.12.</b> Differentiable optimization layers for spatial reasoning. Top, tasks: (1) QP relaxation of binary assignment for Sudoku, (2) differentiable convex MPC, and (3) bundle adjustment as differentiable nonlinear least squares for end-to-end SLAM.</sub></p>

**2023**

- [**Learning differentiable logic programs for abstract visual reasoning** ![Paper][venue-machine-learning]](https://arxiv.org/abs/2307.00928) [![Star](https://img.shields.io/github/stars/ml-research/neumann.svg?style=social&label=Star)](https://github.com/ml-research/neumann) <!-- 07-23 -->

**2022**

- [**Exploiting Problem Structure in Deep Declarative Networks: Two Case Studies** ![Paper][venue-arxiv]](https://arxiv.org/abs/2202.12404) <!-- 02-22 -->

**2020**

- [**Solving the Blind Perspective-n-Point Problem End-to-End with Robust Differentiable Geometric Optimization** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.14628) [![Star](https://img.shields.io/github/stars/dylan-campbell/bpnpnet.svg?style=social&label=Star)](https://github.com/dylan-campbell/bpnpnet) <!-- 07-20 -->

**Before 2020**

- [**Differentiable Convex Optimization Layers** ![Paper][venue-neurips]](https://arxiv.org/abs/1910.12430) [![Star](https://img.shields.io/github/stars/cvxpy/cvxpylayers.svg?style=social&label=Star)](https://github.com/cvxpy/cvxpylayers) <!-- 10-19 -->
- [**Deep Declarative Networks: A New Hope** ![Paper][venue-tpami]](https://arxiv.org/abs/1909.04866) <!-- 09-19 -->
- [**SATNet: Bridging deep learning and logical reasoning using a differentiable satisfiability solver** ![Paper][venue-icml]](https://arxiv.org/abs/1905.12149) [![Star](https://img.shields.io/github/stars/locuslab/SATNet.svg?style=social&label=Star)](https://github.com/locuslab/SATNet) <!-- 05-19 -->
- [**Differentiable MPC for End-to-end Planning and Control** ![Paper][venue-neurips]](https://arxiv.org/abs/1810.13400) [![Star](https://img.shields.io/github/stars/locuslab/differentiable-mpc.svg?style=social&label=Star)](https://github.com/locuslab/differentiable-mpc) <!-- 10-18 -->
- [**OptNet: Differentiable Optimization as a Layer in Neural Networks** ![Paper][venue-icml]](https://arxiv.org/abs/1703.00443) [![Star](https://img.shields.io/github/stars/locuslab/optnet.svg?style=social&label=Star)](https://github.com/locuslab/optnet) <!-- 03-17 -->

<a name="sec-7-2-5"></a>

#### 7.2.5. Reinforcement Learning with Spatial Inductive Biases

<p align="center">
  <img src="assets/figures/fig-7-13.jpg" width="82%" alt="Figure 7.13 — The general framework in RL: the agent acts on the environment, receives an observation and a reward, and updates its policy from ">
</p>
<p align="center"><sub><b>Figure 7.13.</b> The general framework in RL: the agent acts on the environment, receives an observation and a reward, and updates its policy from this feedback.</sub></p>

**2025**

- [**Reason-rft: Reinforcement fine-tuning for visual reasoning of vision language models** ![Paper][venue-neurips]](https://papers.nips.cc/paper_files/paper/2025/hash/08d70284b013c03ba89cd2b642bc864b-Abstract-Conference.html) <!-- 25 -->
- [**Spatial Preference Rewarding for MLLMs Spatial Understanding** ![Paper][venue-iccv]](https://arxiv.org/abs/2510.14374) [![Star](https://img.shields.io/github/stars/hanqiu-hq/SPR.svg?style=social&label=Star)](https://github.com/hanqiu-hq/SPR) <!-- 10-25 -->
- [**OctoNav: Towards Generalist Embodied Navigation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2506.09839) <!-- 06-25 -->
- [**SpaceR: Reinforcing MLLMs in Video Spatial Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.01805) [![Star](https://img.shields.io/github/stars/OuyangKun10/SpaceR.svg?style=social&label=Star)](https://github.com/OuyangKun10/SpaceR) <!-- 04-25 -->
- [**LEGO-Puzzles: How Good Are MLLMs at Multi-step Spatial Reasoning?** ![Paper][venue-eccv]](https://arxiv.org/abs/2503.19990) [![Star](https://img.shields.io/github/stars/Tangkexian/LEGO-Puzzles.svg?style=social&label=Star)](https://github.com/Tangkexian/LEGO-Puzzles) <!-- 03-25 -->
- [**Structured Preference Optimization for Vision-Language Long-Horizon Task Planning** ![Paper][venue-emnlp]](https://arxiv.org/abs/2502.20742) <!-- 02-25 -->
- [**DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.12948) [![Star](https://img.shields.io/github/stars/deepseek-ai/DeepSeek-R1.svg?style=social&label=Star)](https://github.com/deepseek-ai/DeepSeek-R1) <!-- 01-25 -->

**2023**

- [**Direct Preference Optimization: Your Language Model is Secretly a Reward Model** ![Paper][venue-neurips]](https://arxiv.org/abs/2305.18290) <!-- 05-23 -->

**Before 2020**

- [**Deep reinforcement learning with relational inductive biases** ![Paper][venue-iclr]](https://iclr.cc/virtual/2019/poster/995) <!-- 19 -->
- [**Gibson Env: Real-World Perception for Embodied Agents** ![Paper][venue-cvpr]](https://arxiv.org/abs/1808.10654) [![Star](https://img.shields.io/github/stars/StanfordVL/GibsonEnv.svg?style=social&label=Star)](https://github.com/StanfordVL/GibsonEnv) <!-- 08-18 -->
- [**Matterport3D: Learning from RGB-D Data in Indoor Environments** ![Paper][venue-3dv]](https://arxiv.org/abs/1709.06158) [![Star](https://img.shields.io/github/stars/niessner/Matterport.svg?style=social&label=Star)](https://github.com/niessner/Matterport) <!-- 09-17 -->
- [**QMDP-Net: Deep Learning for Planning under Partial Observability** ![Paper][venue-neurips]](https://arxiv.org/abs/1703.06692) [![Star](https://img.shields.io/github/stars/AdaCompNUS/qmdp-net.svg?style=social&label=Star)](https://github.com/AdaCompNUS/qmdp-net) <!-- 03-17 -->
- [**Cognitive Mapping and Planning for Visual Navigation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1702.03920) <!-- 02-17 -->
- [**Value Iteration Networks** ![Paper][venue-neurips]](https://arxiv.org/abs/1602.02867) [![Star](https://img.shields.io/github/stars/avivt/VIN.svg?style=social&label=Star)](https://github.com/avivt/VIN) <!-- 02-16 -->

<a name="sec-7-2-6"></a>

#### 7.2.6. Multi-agent Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-20.jpg" width="72%" alt="Figure 7.20 — Multi-agent spatial reasoning tasks (top) and mechanisms (bottom).">
</p>
<p align="center"><sub><b>Figure 7.20.</b> Multi-agent spatial reasoning tasks (top) and mechanisms (bottom).</sub></p>

**2024**

- [**Graph Neural Network-based Multi-agent Reinforcement Learning for Resilient Distributed Coordination of Multi-Robot Systems** ![Paper][venue-iros]](https://arxiv.org/abs/2403.13093) [![Star](https://img.shields.io/github/stars/NU-IDEAS-Lab/patrolling_zoo.svg?style=social&label=Star)](https://github.com/NU-IDEAS-Lab/patrolling_zoo) <!-- 03-24 -->

**2021**

- [**Large Scale Interactive Motion Forecasting for Autonomous Driving : The Waymo Open Motion Dataset** ![Paper][venue-iccv]](https://arxiv.org/abs/2104.10133) <!-- 04-21 -->

**Before 2020**

- [**Google Research Football: A Novel Reinforcement Learning Environment** ![Paper][venue-aaai]](https://arxiv.org/abs/1907.11180) [![Star](https://img.shields.io/github/stars/google-research/football.svg?style=social&label=Star)](https://github.com/google-research/football) <!-- 07-19 -->
- [**nuScenes: A Multimodal Dataset for Autonomous Driving** ![Paper][venue-cvpr]](https://arxiv.org/abs/1903.11027) [![Star](https://img.shields.io/github/stars/nutonomy/nuscenes-devkit.svg?style=social&label=Star)](https://github.com/nutonomy/nuscenes-devkit) <!-- 03-19 -->
- [**The StarCraft Multi-Agent Challenge** ![Paper][venue-aamas]](https://arxiv.org/abs/1902.04043) [![Star](https://img.shields.io/github/stars/oxwhirl/smac.svg?style=social&label=Star)](https://github.com/oxwhirl/smac) <!-- 02-19 -->
- [**QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning** ![Paper][venue-icml]](https://arxiv.org/abs/1803.11485) [![Star](https://img.shields.io/github/stars/oxwhirl/pymarl.svg?style=social&label=Star)](https://github.com/oxwhirl/pymarl) <!-- 03-18 -->
- [**Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments** ![Paper][venue-neurips]](https://arxiv.org/abs/1706.02275) [![Star](https://img.shields.io/github/stars/openai/multiagent-particle-envs.svg?style=social&label=Star)](https://github.com/openai/multiagent-particle-envs) <!-- 06-17 -->
- [**Counterfactual Multi-Agent Policy Gradients** ![Paper][venue-aaai]](https://arxiv.org/abs/1705.08926) <!-- 05-17 -->

<a name="sec-7-3"></a>

### 7.3. Foundation Model-driven Spatial Reasoning

<a name="sec-7-3-1"></a>

#### 7.3.1. LLM/VLM-centric Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-21.jpg" width="72%" alt="Figure 7.21 — LLM/VLM-centric spatial reasoning, illustrated by the query “Which object is left of the lamp?”: (i) text-only or visual inputs wi">
</p>
<p align="center"><sub><b>Figure 7.21.</b> LLM/VLM-centric spatial reasoning, illustrated by the query “Which object is left of the lamp?”: (i) text-only or visual inputs with optional spatial evidence, (ii) a pretrained LLM/VLM with four complementary, not sequential, intervention strategies (prompt, training, data, model), and (iii) the answer, other task outputs, and evaluation categories.</sub></p>

**2026**

- [**SpatialSV: Internalizing Interpretable 3D Spatial Awareness in MLLMs via Task-Oriented Visual Supervision** ![Paper][venue-ijcai]](https://arxiv.org/abs/2606.19915) <!-- 06-26 -->

**2025**

- [**Deconstructing Spatial Intelligence in Vision-Language Models** ![Paper][venue-paper]](https://doi.org/10.36227/techrxiv.176231405.57942913/v1) <!-- 25 -->
- [**SpatialCLIP: Learning 3D-aware Image Representations from Spatially Discriminative Language** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_SpatialCLIP_Learning_3D-aware_Image_Representations_from_Spatially_Discriminative_Language_CVPR_2025_paper.html) <!-- 25 -->
- [**Understanding Depth and Height Perception in Large Visual-Language Models** ![Paper][venue-cvprw]](https://openaccess.thecvf.com/content/CVPR2025W/MMFM/html/Azad_Understanding_Depth_and_Height_Perception_in_Large_Visual-Language_Models__CVPRW_2025_paper.html) <!-- 25 -->
- [**Abstract 3D Perception for Spatial Intelligence in Vision-Language Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2511.10946) <!-- 11-25 -->
- [**Logic Unseen: Revealing the Logical Blindspots of Vision-Language Models** ![Paper][venue-aaai]](https://arxiv.org/abs/2508.11317) <!-- 08-25 -->
- [**Spatial 3D-LLM: Exploring Spatial Awareness in 3D Vision-Language Models** ![Paper][venue-icme]](https://arxiv.org/abs/2507.16524) <!-- 07-25 -->
- [**MindJourney: Test-Time Scaling with World Models for Spatial Reasoning** ![Paper][venue-neurips]](https://arxiv.org/abs/2507.12508) <!-- 07-25 -->
- [**MindCube: Spatial Mental Modeling from Limited Views** ![Paper][venue-iclr]](https://arxiv.org/abs/2506.21458) [![Star](https://img.shields.io/github/stars/mll-lab-nu/MindCube.svg?style=social&label=Star)](https://github.com/mll-lab-nu/MindCube) <!-- 06-25 -->
- [**SVQA-R1: Reinforcing Spatial Reasoning in MLLMs via View-Consistent Reward Optimization** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.01371) <!-- 06-25 -->
- [**Fine-Grained Preference Optimization Improves Spatial Reasoning in VLMs** ![Paper][venue-neurips]](https://arxiv.org/abs/2506.21656) <!-- 06-25 -->
- [**Reinforcing Spatial Reasoning in Vision-Language Models with Interwoven Thinking and Visual Drawing** ![Paper][venue-neurips]](https://arxiv.org/abs/2506.09965) [![Star](https://img.shields.io/github/stars/AntResearchNLP/ViLaSR.svg?style=social&label=Star)](https://github.com/AntResearchNLP/ViLaSR) <!-- 06-25 -->
- [**Agentic 3D Scene Generation with Spatially Contextualized VLMs** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.20129) <!-- 05-25 -->
- [**Perspective-Aware Reasoning in Vision-Language Models via Mental Imagery Simulation** ![Paper][venue-iccv]](https://arxiv.org/abs/2504.17207) [![Star](https://img.shields.io/github/stars/KAIST-Visual-AI-Group/APC-VLM.svg?style=social&label=Star)](https://github.com/KAIST-Visual-AI-Group/APC-VLM) <!-- 04-25 -->
- [**Mind the Gap: Benchmarking Spatial Reasoning in Vision-Language Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.19707) [![Star](https://img.shields.io/github/stars/stogiannidis/srbench.svg?style=social&label=Star)](https://github.com/stogiannidis/srbench) <!-- 03-25 -->
- [**3DAxisPrompt: Promoting the 3D grounding and reasoning in GPT-4o** ![Paper][venue-neurocomputing]](https://arxiv.org/abs/2503.13185) <!-- 03-25 -->

**2024**

- [**CounterCurate: Enhancing Physical and Semantic Visio-Linguistic Compositional Reasoning via Counterfactual Examples** ![Paper][venue-acl]](https://aclanthology.org/2024.findings-acl.915/) [![Star](https://img.shields.io/github/stars/HanSolo9682/CounterCurate.svg?style=social&label=Star)](https://github.com/HanSolo9682/CounterCurate) <!-- 24 -->
- [**SPA: 3D Spatial-Awareness Enables Effective Embodied Representation** ![Paper][venue-iclr]](https://arxiv.org/abs/2410.08208) [![Star](https://img.shields.io/github/stars/HaoyiZhu/RealRobot.svg?style=social&label=Star)](https://github.com/HaoyiZhu/RealRobot) <!-- 10-24 -->
- [**Sparkle: Mastering Basic Spatial Capabilities in Vision Language Models Elicits Generalization to Spatial Reasoning** ![Paper][venue-emnlp]](https://arxiv.org/abs/2410.16162) [![Star](https://img.shields.io/github/stars/YihongT/Sparkle.svg?style=social&label=Star)](https://github.com/YihongT/Sparkle) <!-- 10-24 -->
- [**Reasoning Paths with Reference Objects Elicit Quantitative Spatial Reasoning in Large Vision-Language Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.09788) [![Star](https://img.shields.io/github/stars/andrewliao11/Q-Spatial-Bench-code.svg?style=social&label=Star)](https://github.com/andrewliao11/Q-Spatial-Bench-code) <!-- 09-24 -->
- [**Cambrian-1: A Fully Open, Vision-Centric Exploration of Multimodal LLMs** ![Paper][venue-neurips]](https://arxiv.org/abs/2406.16860) [![Star](https://img.shields.io/github/stars/cambrian-mllm/cambrian.svg?style=social&label=Star)](https://github.com/cambrian-mllm/cambrian) <!-- 06-24 -->
- [**Is A Picture Worth A Thousand Words? Delving Into Spatial Reasoning for Vision Language Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2406.14852) [![Star](https://img.shields.io/github/stars/jiayuww/SpatialEval.svg?style=social&label=Star)](https://github.com/jiayuww/SpatialEval) <!-- 06-24 -->
- [**The All-Seeing Project V2: Towards General Relation Comprehension of the Open World** ![Paper][venue-eccv]](https://arxiv.org/abs/2402.19474) [![Star](https://img.shields.io/github/stars/OpenGVLab/all-seeing.svg?style=social&label=Star)](https://github.com/OpenGVLab/all-seeing) <!-- 02-24 -->

**2023**

- [**Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V** ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.11441) [![Star](https://img.shields.io/github/stars/microsoft/SoM.svg?style=social&label=Star)](https://github.com/microsoft/SoM) <!-- 10-23 -->
- [**PaLM-E: An Embodied Multimodal Language Model** ![Paper][venue-icml]](https://arxiv.org/abs/2303.03378) [![Star](https://img.shields.io/github/stars/kyegomez/PALM-E.svg?style=social&label=Star)](https://github.com/kyegomez/PALM-E) <!-- 03-23 -->

**2022**

- [**Visual Spatial Reasoning** ![Paper][venue-tacl]](https://arxiv.org/abs/2205.00363) [![Star](https://img.shields.io/github/stars/cambridgeltl/visual-spatial-reasoning.svg?style=social&label=Star)](https://github.com/cambridgeltl/visual-spatial-reasoning) <!-- 04-22 -->

<a name="sec-7-3-2"></a>

#### 7.3.2. VLA-based Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-22.jpg" width="72%" alt="Figure 7.22 — VLA-based spatial reasoning as a perception–action loop: (i) embodied inputs, (ii) a VLA policy that generates actions autoregress">
</p>
<p align="center"><sub><b>Figure 7.22.</b> VLA-based spatial reasoning as a perception–action loop: (i) embodied inputs, (ii) a VLA policy that generates actions autoregressively, by diffusion (denoising <i>A</i><sub><i>K</i></sub> to <i>A</i><sub>0</sub>), or with a hybrid, plus optional RL refinement, and (iii) an action representation executed by a controller, with environment feedback closing the loop.</sub></p>

**2025**

- [**Vision-Language-Action (VLA) Models: Concepts, Progress, Applications and Challenges** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.04769) [![Star](https://img.shields.io/github/stars/Applied-AI-Research-Lab/Vision-Language-Action-Models-Concepts-Progress-Applications-and-Challenges.svg?style=social&label=Star)](https://github.com/Applied-AI-Research-Lab/Vision-Language-Action-Models-Concepts-Progress-Applications-and-Challenges) <!-- 05-25 -->
- [**ForceVLA: Enhancing VLA Models with a Force-aware MoE for Contact-rich Manipulation** ![Paper][venue-neurips]](https://arxiv.org/abs/2505.22159) <!-- 05-25 -->
- [**PointVLA: Injecting the 3D World Into Vision-Language-Action Models** ![Paper][venue-ra--l]](https://arxiv.org/abs/2503.07511) <!-- 03-25 -->
- [**SafeVLA: Towards Safety Alignment of Vision-Language-Action Model via Constrained Learning** ![Paper][venue-neurips]](https://arxiv.org/abs/2503.03480) <!-- 03-25 -->

**2024**

- [**TraceVLA: Visual Trace Prompting Enhances Spatial-Temporal Awareness for Generalist Robotic Policies** ![Paper][venue-iclr]](https://arxiv.org/abs/2412.10345) <!-- 12-24 -->
- [**RoboPoint: A Vision-Language Model for Spatial Affordance Prediction for Robotics** ![Paper][venue-corl]](https://arxiv.org/abs/2406.10721) <!-- 06-24 -->
- [**LoTa-Bench: Benchmarking Language-oriented Task Planners for Embodied Agents** ![Paper][venue-iclr]](https://arxiv.org/abs/2402.08178) [![Star](https://img.shields.io/github/stars/lbaa2022/LLMTaskPlanning.svg?style=social&label=Star)](https://github.com/lbaa2022/LLMTaskPlanning) <!-- 02-24 -->

**2022**

- [**VIMA: General Robot Manipulation with Multimodal Prompts** ![Paper][venue-icml]](https://arxiv.org/abs/2210.03094) [![Star](https://img.shields.io/github/stars/vimalabs/VIMABench.svg?style=social&label=Star)](https://github.com/vimalabs/VIMABench) <!-- 10-22 -->
- [**SE(3)-DiffusionFields: Learning smooth cost functions for joint grasp and motion optimization through diffusion** ![Paper][venue-icra]](https://arxiv.org/abs/2209.03855) [![Star](https://img.shields.io/github/stars/robotgradient/grasp_diffusion.svg?style=social&label=Star)](https://github.com/robotgradient/grasp_diffusion) <!-- 09-22 -->

<a name="sec-7-3-3"></a>

#### 7.3.3. Chain-of-Thought for Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-23.jpg" width="72%" alt="Figure 7.23 — Spatial reasoning tasks (top) and intermediate-trace structures (bottom).">
</p>
<p align="center"><sub><b>Figure 7.23.</b> Spatial reasoning tasks (top) and intermediate-trace structures (bottom).</sub></p>

**2026**

- [**Chain-of-Thought Degrades Visual Spatial Reasoning Capabilities of Multimodal LLMs** ![Paper][venue-acl]](https://arxiv.org/abs/2604.16060) <!-- 04-26 -->
- [**Unleashing Spatial Reasoning in Multimodal Large Language Models via Textual Representation Guided Reasoning** ![Paper][venue-acl]](https://arxiv.org/abs/2603.23404) <!-- 03-26 -->
- [**Spatial Chain-of-Thought: Bridging Understanding and Generation Models for Spatial Reasoning Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.11980) <!-- 02-26 -->
- [**ACoT-VLA: Action Chain-of-Thought for Vision-Language-Action Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2601.11404) [![Star](https://img.shields.io/github/stars/AgibotTech/ACoT-VLA.svg?style=social&label=Star)](https://github.com/AgibotTech/ACoT-VLA) <!-- 01-26 -->

**2025**

- [**Mitigating Spatial Hallucination in Large Language Models for Path Planning via Prompt Engineering** ![Paper][venue-paper]](https://doi.org/10.21203/rs.3.rs-4609889/v1) <!-- 25 -->
- [**Nav-R1: Reasoning and Navigation in Embodied Scenes** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.10884) [![Star](https://img.shields.io/github/stars/AIGeeksGroup/Nav-R1.svg?style=social&label=Star)](https://github.com/AIGeeksGroup/Nav-R1) <!-- 09-25 -->
- [**Enhancing Spatial Reasoning in Vision-Language Models via Chain-of-Thought Prompting and Reinforcement Learning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.13362) [![Star](https://img.shields.io/github/stars/Yvonne511/spatial-vlm-investigator.svg?style=social&label=Star)](https://github.com/Yvonne511/spatial-vlm-investigator) <!-- 07-25 -->
- [**EmbodiedVSR: Dynamic Scene Graph-Guided Chain-of-Thought Reasoning for Visual Spatial Tasks** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.11089) <!-- 03-25 -->
- [**CoT-VLA: Visual Chain-of-Thought Reasoning for Vision-Language-Action Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.22020) <!-- 03-25 -->

**2024**

- [**NavCoT: Boosting LLM-Based Vision-and-Language Navigation via Learning Disentangled Reasoning** ![Paper][venue-tpami]](https://arxiv.org/abs/2403.07376) [![Star](https://img.shields.io/github/stars/expectorlin/NavCoT.svg?style=social&label=Star)](https://github.com/expectorlin/NavCoT) <!-- 03-24 -->

<a name="sec-7-3-4"></a>

#### 7.3.4. Code/DSL Generation for Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-24.jpg" width="72%" alt="Figure 7.24 — Code/DSL generation for spatial reasoning in two modes: understanding (top), where a counting query becomes a program over percept">
</p>
<p align="center"><sub><b>Figure 7.24.</b> Code/DSL generation for spatial reasoning in two modes: understanding (top), where a counting query becomes a program over perception calls whose call trace is inspectable, and planning (bottom), where an instruction becomes robot API calls whose execution feedback drives program revision.</sub></p>

**2025**

- [**Visual Agentic AI for Spatial Reasoning with a Dynamic API** ![Paper][venue-cvpr]](https://arxiv.org/abs/2502.06787) [![Star](https://img.shields.io/github/stars/damianomarsili/VADAR.svg?style=social&label=Star)](https://github.com/damianomarsili/VADAR) <!-- 02-25 -->

**2024**

- [**Executable Code Actions Elicit Better LLM Agents** ![Paper][venue-icml]](https://arxiv.org/abs/2402.01030) [![Star](https://img.shields.io/github/stars/xingyaoww/code-act.svg?style=social&label=Star)](https://github.com/xingyaoww/code-act) <!-- 02-24 -->

**2023**

- [**What's Left? Concept Grounding with Logic-Enhanced Foundation Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2310.16035) [![Star](https://img.shields.io/github/stars/joyhsu0504/LEFT.svg?style=social&label=Star)](https://github.com/joyhsu0504/LEFT) <!-- 10-23 -->
- [**LLM-Grounder: Open-Vocabulary 3D Visual Grounding with Large Language Model as an Agent** ![Paper][venue-icra]](https://arxiv.org/abs/2309.12311) [![Star](https://img.shields.io/github/stars/sled-group/chat-with-nerf.svg?style=social&label=Star)](https://github.com/sled-group/chat-with-nerf) <!-- 09-23 -->
- [**Voyager: An Open-Ended Embodied Agent with Large Language Models** ![Paper][venue-tmlr]](https://arxiv.org/abs/2305.16291) [![Star](https://img.shields.io/github/stars/MineDojo/Voyager.svg?style=social&label=Star)](https://github.com/MineDojo/Voyager) <!-- 05-23 -->
- [**LERF: Language Embedded Radiance Fields** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09553) <!-- 03-23 -->

**2022**

- [**Simple Open-Vocabulary Object Detection** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-20080-9_42) <!-- 22 -->
- [**OpenScene: 3D Scene Understanding with Open Vocabularies** ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.15654) <!-- 11-22 -->
- [**Code as Policies: Language Model Programs for Embodied Control** ![Paper][venue-icra]](https://arxiv.org/abs/2209.07753) <!-- 09-22 -->

<a name="sec-7-3-5"></a>

#### 7.3.5. Tool-augmented Reasoning

<p align="center">
  <img src="assets/figures/fig-7-25.jpg" width="72%" alt="Figure 7.25 — Tool-augmented spatial reasoning as iterative orchestration over black-box tools: (i) scene, instruction, and tool catalogue &lt;i&gt;𝒯&lt;">
</p>
<p align="center"><sub><b>Figure 7.25.</b> Tool-augmented spatial reasoning as iterative orchestration over black-box tools: (i) scene, instruction, and tool catalogue <i>𝒯</i>, (ii) an LLM/VLM that selects tool <i>i</i><sub><i>t</i></sub> with arguments <i>q</i><sub><i>t</i></sub>, receives result <i>r</i><sub><i>t</i></sub>, and appends to history <i>h</i><sub><i>t</i></sub> until STOP, and (iii) the answer or plan with its tool-call trace.</sub></p>

**2026**

- [**Perceive, Interact, Reason: Building Tool-Augmented Visual Agents for Spatial Reasoning** ![Paper][venue-neurips]](https://arxiv.org/abs/2606.12830) <!-- 06-26 -->
- [**S-Agent: Spatial Tool-Use Elicits Reasoning for Spatial Intelligence** ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.20515) <!-- 06-26 -->
- [**SpatialClaw: Rethinking Action Interface for Agentic Spatial Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.13673) [![Star](https://img.shields.io/github/stars/NVlabs/SpatialClaw.svg?style=social&label=Star)](https://github.com/NVlabs/SpatialClaw) <!-- 06-26 -->

**2025**

- [**SpaceTools: Tool-Augmented Spatial Reasoning via Double Interactive RL** ![Paper][venue-cvpr]](https://arxiv.org/abs/2512.04069) [![Star](https://img.shields.io/github/stars/spacetools/SpaceTools.svg?style=social&label=Star)](https://github.com/spacetools/SpaceTools) <!-- 12-25 -->
- [**Cambrian-S: Towards Spatial Supersensing in Video** ![Paper][venue-iclr]](https://arxiv.org/abs/2511.04670) [![Star](https://img.shields.io/github/stars/cambrian-mllm/cambrian-s.svg?style=social&label=Star)](https://github.com/cambrian-mllm/cambrian-s) <!-- 11-25 -->
- [**MemoTime: Memory-Augmented Temporal Knowledge Graph Enhanced Large Language Model Reasoning** ![Paper][venue-www]](https://arxiv.org/abs/2510.13614) <!-- 10-25 -->
- [**Plan Verification for LLM-Based Embodied Task Completion Agents** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.02761) <!-- 09-25 -->
- [**Neuro-Symbolic Artificial Intelligence: Towards Improving the Reasoning Abilities of Large Language Models** ![Paper][venue-ijcai]](https://arxiv.org/abs/2508.13678) <!-- 08-25 -->
- [**MemOS: A Memory OS for AI System** ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.03724) [![Star](https://img.shields.io/github/stars/MemTensor/MemOS.svg?style=social&label=Star)](https://github.com/MemTensor/MemOS) <!-- 07-25 -->
- [**Scaling and Beyond: Advancing Spatial Reasoning in MLLMs Requires New Recipes** ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.15037) <!-- 04-25 -->
- [**Multi-Agent LLM Actor-Critic Framework for Social Robot Navigation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.09758) <!-- 03-25 -->
- [**STMA: A Spatio-Temporal Memory Agent for Long-Horizon Embodied Task Planning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.10177) <!-- 02-25 -->

**2024**

- [**ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation** ![Paper][venue-icra]](https://arxiv.org/abs/2409.13682) [![Star](https://img.shields.io/github/stars/NVIDIA-AI-IOT/remembr.svg?style=social&label=Star)](https://github.com/NVIDIA-AI-IOT/remembr) <!-- 09-24 -->
- [**Visual Sketchpad: Sketching as a Visual Chain of Thought for Multimodal Language Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2406.09403) <!-- 06-24 -->

**2023**

- [**VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models** ![Paper][venue-corl]](https://arxiv.org/abs/2307.05973) [![Star](https://img.shields.io/github/stars/huangwl18/VoxPoser.svg?style=social&label=Star)](https://github.com/huangwl18/VoxPoser) <!-- 07-23 -->

**2022**

- [**Do As I Can, Not As I Say: Grounding Language in Robotic Affordances** ![Paper][venue-corl]](https://arxiv.org/abs/2204.01691) [![Star](https://img.shields.io/github/stars/Cassie-Lim/saycan.svg?style=social&label=Star)](https://github.com/Cassie-Lim/saycan) <!-- 04-22 -->

<a name="sec-7-3-6"></a>

#### 7.3.6. Retrieval- & Memory-augmented Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-26.jpg" width="72%" alt="Figure 7.26 — Retrieval- and memory-augmented spatial reasoning: (i) a query and a memory bank of vector records, spatial scene graphs, and epis">
</p>
<p align="center"><sub><b>Figure 7.26.</b> Retrieval- and memory-augmented spatial reasoning: (i) a query and a memory bank of vector records, spatial scene graphs, and episodic archives, (ii) retrieval and update via spatial RAG, dynamic 3D scene graphs, or layered memory, and (iii) alternative output forms rather than joint outputs of one query.</sub></p>

**2025**

- [**3D-Mem: 3D Scene Memory for Embodied Exploration and Reasoning** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_3D-Mem_3D_Scene_Memory_for_Embodied_Exploration_and_Reasoning_CVPR_2025_paper.html) <!-- 25 -->
- [**Vision to Geometry: 3D Spatial Memory for Sequential Embodied MLLM Reasoning and Exploration** ![Paper][venue-neurips]](https://arxiv.org/abs/2512.02458) <!-- 12-25 -->
- [**Vision-Language Memory for Spatial Reasoning** ![Paper][venue-eccv]](https://arxiv.org/abs/2511.20644) <!-- 11-25 -->
- [**Meta-Memory: Retrieving and Integrating Semantic-Spatial Memories for Robot Spatial Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.20754) <!-- 09-25 -->
- [**GoViG: Goal-Conditioned Visual Navigation Instruction Generation via Multimodal Reasoning** ![Paper][venue-acl]](https://arxiv.org/abs/2508.09547) [![Star](https://img.shields.io/github/stars/UWMILab/GoViG.svg?style=social&label=Star)](https://github.com/UWMILab/GoViG) <!-- 08-25 -->
- [**RoboMemory: A Brain-inspired Multi-memory Agentic Framework for Interactive Environmental Learning in Physical Embodied Systems** ![Paper][venue-corl]](https://arxiv.org/abs/2508.01415) <!-- 08-25 -->
- [**SpaCE-10: A Comprehensive Benchmark for Multimodal Large Language Models in Compositional Spatial Intelligence** ![Paper][venue-iclr]](https://arxiv.org/abs/2506.07966) [![Star](https://img.shields.io/github/stars/VisionXLab/SpaCE-10.svg?style=social&label=Star)](https://github.com/VisionXLab/SpaCE-10) <!-- 06-25 -->
- [**3DLLM-Mem: Long-Term Spatial-Temporal Memory for Embodied 3D Large Language Model** ![Paper][venue-neurips]](https://arxiv.org/abs/2505.22657) <!-- 05-25 -->
- [**SITE: Towards Spatial Intelligence Thorough Evaluation** ![Paper][venue-iccv]](https://arxiv.org/abs/2505.05456) <!-- 05-25 -->
- [**Spatial-RAG: Spatial Retrieval Augmented Generation for Real-World Geospatial Reasoning Questions** ![Paper][venue-acl]](https://arxiv.org/abs/2502.18470) <!-- 02-25 -->
- [**EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents** ![Paper][venue-icml]](https://arxiv.org/abs/2502.09560) [![Star](https://img.shields.io/github/stars/EmbodiedBench/EmbodiedBench.svg?style=social&label=Star)](https://github.com/EmbodiedBench/EmbodiedBench) <!-- 02-25 -->
- [**NavRAG: Generating User Demand Instructions for Embodied Navigation through Retrieval-Augmented LLM** ![Paper][venue-acl]](https://arxiv.org/abs/2502.11142) [![Star](https://img.shields.io/github/stars/MrZihan/NavRAG.svg?style=social&label=Star)](https://github.com/MrZihan/NavRAG) <!-- 02-25 -->

**2024**

- [**VisRAG: Vision-based Retrieval-augmented Generation on Multi-modality Documents** ![Paper][venue-iclr]](https://arxiv.org/abs/2410.10594) [![Star](https://img.shields.io/github/stars/OpenBMB/VisRAG.svg?style=social&label=Star)](https://github.com/OpenBMB/VisRAG) <!-- 10-24 -->

<a name="sec-7-3-7"></a>

#### 7.3.7. Agentic Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-27.jpg" width="72%" alt="Figure 7.27 — Agentic spatial reasoning as closed-loop orchestration">
</p>
<p align="center"><sub><b>Figure 7.27.</b> Agentic spatial reasoning as closed-loop orchestration. Top: (i) instruction, observation, robot state, tools, and memory, (ii) the perceive–reason–act–reflect loop under planning core <i>𝒫</i> and policy π, and (iii) complementary, not simultaneous, output forms, the door-state sequence is a prediction and the failed counter search is feedback from a different step.</sub></p>

**2026**

- [**Humans in Space: Benchmarking Dynamic Human-Grounded Spatial Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2612.00948) [![Star](https://img.shields.io/github/stars/fleurs03/humans-in-space.svg?style=social&label=Star)](https://github.com/fleurs03/humans-in-space) <!-- 12-26 -->
- [**World Pilot: Steering Vision-Language-Action Models with World-Action Priors** ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.12403) [![Star](https://img.shields.io/github/stars/ZefuLin/WorldPilot.svg?style=social&label=Star)](https://github.com/ZefuLin/WorldPilot) <!-- 06-26 -->
- [**World-Language-Action Model for Unified World Modeling, Language Reasoning, and Action Synthesis** ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.05979) <!-- 06-26 -->

**2025**

- [**Genie 3: A New Frontier for World Models** ![Paper][venue-google-deepmind]](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) <!-- 25 -->
- [**Spatial457: A Diagnostic Benchmark for 6D Spatial Reasoning of Large Mutimodal Models** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Spatial457_A_Diagnostic_Benchmark_for_6D_Spatial_Reasoning_of_Large_CVPR_2025_paper.html) <!-- 25 -->
- [**TIR-Bench: A Comprehensive Benchmark for Agentic Thinking-with-Images Reasoning** ![Paper][venue-eccv]](https://arxiv.org/abs/2511.01833) [![Star](https://img.shields.io/github/stars/agents-x-project/TIR-Bench.svg?style=social&label=Star)](https://github.com/agents-x-project/TIR-Bench) <!-- 11-25 -->
- [**DSI-Bench: A Benchmark for Dynamic Spatial Intelligence** ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.18873) <!-- 10-25 -->
- [**Spatial-DISE: A Unified Benchmark for Evaluating Spatial Reasoning in Vision-Language Models** ![Paper][venue-iclr]](https://arxiv.org/abs/2510.13394) [![Star](https://img.shields.io/github/stars/shinmohuang/SpatialDise.svg?style=social&label=Star)](https://github.com/shinmohuang/SpatialDise) <!-- 10-25 -->
- [**Planning with Reasoning using Vision Language World Model** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.02722) <!-- 09-25 -->
- [**Embodied-R1: Reinforced Embodied Reasoning for General Robotic Manipulation** ![Paper][venue-iclr]](https://arxiv.org/abs/2508.13998) <!-- 08-25 -->
- [**VLM4D: Towards Spatiotemporal Awareness in Vision Language Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2508.02095) <!-- 08-25 -->
- [**InternSpatial: A Comprehensive Dataset for Spatial Reasoning in Vision-Language Models** ![Paper][venue-iclr]](https://arxiv.org/abs/2506.18385) <!-- 06-25 -->
- [**OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models** ![Paper][venue-iclr]](https://arxiv.org/abs/2506.03135) [![Star](https://img.shields.io/github/stars/qizekun/OmniSpatial.svg?style=social&label=Star)](https://github.com/qizekun/OmniSpatial) <!-- 06-25 -->
- [**MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence** ![Paper][venue-iclr]](https://arxiv.org/abs/2505.23764) <!-- 05-25 -->
- [**Seeing from Another Perspective: Evaluating Multi-View Understanding in MLLMs** ![Paper][venue-aaai]](https://arxiv.org/abs/2504.15280) [![Star](https://img.shields.io/github/stars/Chenyu-Wang567/All-Angles-Bench.svg?style=social&label=Star)](https://github.com/Chenyu-Wang567/All-Angles-Bench) <!-- 04-25 -->
- [**Open3D-VQA: A Benchmark for Comprehensive Spatial Reasoning with Multimodal Large Language Model in Open Space** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.11094) [![Star](https://img.shields.io/github/stars/EmbodiedCity/Open3D-VQA.code.svg?style=social&label=Star)](https://github.com/EmbodiedCity/Open3D-VQA.code) <!-- 03-25 -->
- [**STI-Bench: Are MLLMs Ready for Precise Spatial-Temporal World Understanding?** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.23765) <!-- 03-25 -->
- [**iVISPAR - An Interactive Visual-Spatial Reasoning Benchmark for VLMs** ![Paper][venue-emnlp]](https://arxiv.org/abs/2502.03214) [![Star](https://img.shields.io/github/stars/SharkyBamboozle/iVISPAR.svg?style=social&label=Star)](https://github.com/SharkyBamboozle/iVISPAR) <!-- 02-25 -->
- [**SpatialCoT: Advancing Spatial Reasoning through Coordinate Alignment and Chain-of-Thought for Embodied Task Planning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.10074) <!-- 01-25 -->

**2024**

- [**Thinking in Space: How Multimodal Large Language Models See, Remember, and Recall Spaces** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.14171) [![Star](https://img.shields.io/github/stars/vision-x-nyu/thinking-in-space.svg?style=social&label=Star)](https://github.com/vision-x-nyu/thinking-in-space) <!-- 12-24 -->

**2023**

- [**RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control** ![Paper][venue-corl]](https://arxiv.org/abs/2307.15818) <!-- 07-23 -->
- [**Describe, Explain, Plan and Select: Interactive Planning with Large Language Models Enables Open-World Multi-Task Agents** ![Paper][venue-neurips]](https://arxiv.org/abs/2302.01560) [![Star](https://img.shields.io/github/stars/CraftJarvis/MC-Planner.svg?style=social&label=Star)](https://github.com/CraftJarvis/MC-Planner) <!-- 02-23 -->
- [**Mastering Diverse Domains through World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2301.04104) [![Star](https://img.shields.io/github/stars/danijar/dreamerv3.svg?style=social&label=Star)](https://github.com/danijar/dreamerv3) <!-- 01-23 -->

<a name="sec-7-3-8"></a>

#### 7.3.8. World-Model-based Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-28.jpg" width="72%" alt="Figure 7.28 — World-model-based spatial reasoning read as tool use: (i) a spatial query &lt;i&gt;q&lt;/i&gt; with context &lt;i&gt;c&lt;/i&gt; and optional actions &lt;i&gt;a">
</p>
<p align="center"><sub><b>Figure 7.28.</b> World-model-based spatial reasoning read as tool use: (i) a spatial query <i>q</i> with context <i>c</i> and optional actions <i>a</i><sub>0:<i>T</i>−1</sub>, (ii) a pretrained world model (constructed and trained as in §8.6) whose predictive feedback <i>f</i> takes four possibly overlapping forms, namely (a) future observations, (b) future states, (c) action-conditioned trajectories, and (d) predictive latents, and (iii) a readout <i>y</i> = <i>g</i>(<i>c</i>, <i>f</i>) that gives an inferred relation (understanding) or a selected plan (planning).</sub></p>

**2026**

- [**From Word to World: Can Large Language Models be Implicit Text-based World Models?** ![Paper][venue-acl]](https://aclanthology.org/2026.acl-long.366/) [![Star](https://img.shields.io/github/stars/X1AOX1A/Word2World.svg?style=social&label=Star)](https://github.com/X1AOX1A/Word2World) <!-- 26 -->
- [**World2VLM: Distilling World Model Imagination into VLMs for Dynamic Spatial Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.26934) [![Star](https://img.shields.io/github/stars/WanyueZhang-ai/World2VLM.svg?style=social&label=Star)](https://github.com/WanyueZhang-ai/World2VLM) <!-- 04-26 -->
- [**When and How Much to Imagine: Adaptive Test-Time Scaling with World Models for Visual Spatial Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.08236) <!-- 02-26 -->

**2025**

- [**Probing the effectiveness of World Models for Spatial Reasoning through Test-time Scaling** ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.05809) [![Star](https://img.shields.io/github/stars/chandar-lab/visa-for-mindjourney.svg?style=social&label=Star)](https://github.com/chandar-lab/visa-for-mindjourney) <!-- 12-25 -->
- [**SpatialDreamer: Incentivizing Spatial Reasoning via Active Mental Imagery** ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.07733) <!-- 12-25 -->
- [**VL-JEPA: Joint Embedding Predictive Architecture for Vision-language** ![Paper][venue-iclr]](https://arxiv.org/abs/2512.10942) <!-- 12-25 -->
- [**Think with 3D: Geometric Imagination Grounded Spatial Reasoning from Limited Views** ![Paper][venue-cvpr]](https://arxiv.org/abs/2510.18632) [![Star](https://img.shields.io/github/stars/zhangquanchen/3DThinker.svg?style=social&label=Star)](https://github.com/zhangquanchen/3DThinker) <!-- 10-25 -->
- [**VAGEN: Reinforcing World Model Reasoning for Multi-Turn VLM Agents** ![Paper][venue-neurips]](https://arxiv.org/abs/2510.16907) [![Star](https://img.shields.io/github/stars/mll-lab-nu/VAGEN.svg?style=social&label=Star)](https://github.com/mll-lab-nu/VAGEN) <!-- 10-25 -->
- [**DreamArt: Generating Interactable Articulated Objects from a Single Image** ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.05763) <!-- 07-25 -->
- [**V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.09985) [![Star](https://img.shields.io/github/stars/facebookresearch/vjepa2.svg?style=social&label=Star)](https://github.com/facebookresearch/vjepa2) <!-- 06-25 -->
- [**VMem: Consistent Interactive Video Scene Generation with Surfel-Indexed View Memory** ![Paper][venue-iccv]](https://arxiv.org/abs/2506.18903) [![Star](https://img.shields.io/github/stars/runjiali-rl/vmem.svg?style=social&label=Star)](https://github.com/runjiali-rl/vmem) <!-- 06-25 -->
- [**DreamGen: Unlocking Generalization in Robot Learning through Video World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.12705) [![Star](https://img.shields.io/github/stars/NVIDIA/GR00T-Dreams.svg?style=social&label=Star)](https://github.com/NVIDIA/GR00T-Dreams) <!-- 05-25 -->
- [**Force Prompting: Video Generation Models Can Learn And Generalize Physics-based Control Signals** ![Paper][venue-neurips]](https://arxiv.org/abs/2505.19386) [![Star](https://img.shields.io/github/stars/brown-palm/force-prompting.svg?style=social&label=Star)](https://github.com/brown-palm/force-prompting) <!-- 05-25 -->
- [**Learning 3D Persistent Embodied World Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2505.05495) <!-- 05-25 -->
- [**TesserAct: Learning 4D Embodied World Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2504.20995) <!-- 04-25 -->
- [**Articulate That Object Part (ATOP): 3D Part Articulation via Text and Motion Personalization** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.07278) <!-- 02-25 -->

**2023**

- [**Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture** ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.08243) [![Star](https://img.shields.io/github/stars/facebookresearch/ijepa.svg?style=social&label=Star)](https://github.com/facebookresearch/ijepa) <!-- 01-23 -->

<a name="sec-7-4"></a>

### 7.4. Hybrid Spatial Reasoning

<p align="center">
  <img src="assets/figures/fig-7-30.jpg" width="72%" alt="Figure 7.30 — Illustration of the agentic hybrid orchestration pattern: a foundation-model controller dynamically selects perception, world-mode">
</p>
<p align="center"><sub><b>Figure 7.30.</b> Illustration of the agentic hybrid orchestration pattern: a foundation-model controller dynamically selects perception, world-modeling, symbolic-reasoning, memory, and action tools within a closed-loop perceive–reason–act–reflect cycle.</sub></p>

**2025**

- [**Towards Long-Horizon Vision-Language-Action System: Reasoning, Acting and Memory** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.00643) <!-- 25 -->
- [**DrawingBench: Evaluating Spatial Reasoning and UI Interaction Capabilities of Large Language Models through Mouse-Based Drawing Tasks** ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.01174) [![Star](https://img.shields.io/github/stars/hyunjun1121/DrawingBench.svg?style=social&label=Star)](https://github.com/hyunjun1121/DrawingBench) <!-- 12-25 -->
- [**Neuro-Symbolic Spatial Reasoning in Segmentation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.15841) <!-- 10-25 -->
- [**Mind Meets Space: Rethinking Agentic Spatial Intelligence from a Neuroscience-inspired Perspective** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.09154) <!-- 09-25 -->
- [**ChronoLLM: Customizing Language Models for Physics-Based Simulation Code Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.13975) <!-- 08-25 -->
- [**MSNav: Zero-Shot Vision-and-Language Navigation with Dynamic Memory and LLM Spatial Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.16654) <!-- 08-25 -->
- [**See it. Say it. Sorted: Agentic System for Compositional Diagram Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.15222) [![Star](https://img.shields.io/github/stars/hantaoZhangrichard/see_it_say_it_sorted.svg?style=social&label=Star)](https://github.com/hantaoZhangrichard/see_it_say_it_sorted) <!-- 08-25 -->
- [**Embodied-R: Collaborative Framework for Activating Embodied Spatial Reasoning in Foundation Models via Reinforcement Learning** ![Paper][venue-acmmm]](https://arxiv.org/abs/2504.12680) [![Star](https://img.shields.io/github/stars/EmbodiedCity/Embodied-R.code.svg?style=social&label=Star)](https://github.com/EmbodiedCity/Embodied-R.code) <!-- 04-25 -->
- [**PhysVLM: Enabling Visual Language Models to Understand Robotic Physical Reachability** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.08481) [![Star](https://img.shields.io/github/stars/jetteezhou/PhysVLM.svg?style=social&label=Star)](https://github.com/jetteezhou/PhysVLM) <!-- 03-25 -->

**2024**

- [**LLMPhy: Parameter-Identifiable Physical Reasoning Combining Large Language Models and Physics Engines** ![Paper][venue-arxiv]](https://arxiv.org/abs/2411.08027) <!-- 11-24 -->

<a name="sec-7-5"></a>

### 7.5. Spatial Reasoning Benchmarks

**Physical Focused Spatial Reasoning**

| Benchmark | Year | Number | Modality | View | Perspective | Data source | Task |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [IntPhys](https://arxiv.org/abs/1803.07616) · [Code](https://github.com/rronan/IntPhys-Baselines) | 2018 | 15k / 4.3k | 3D | Single | Exo | Synthetic | VoE plausibility |
| [IntPhys 2](https://arxiv.org/abs/2506.09849) | 2025 | 1,416 | 3D | Single | Exo | Synthetic | VoE plausibility |
| [Physion](https://arxiv.org/abs/2106.08261) | 2021 | ≈1.2k | 3D | Single | Exo | Synthetic | Physical prediction / choice |
| [Physion++](https://arxiv.org/abs/2306.15668) | 2023 | ≈10k | 3D | Single | Exo | Synthetic | Physical prediction / choice |
| [Physical Concepts Dataset](https://doi.org/10.1038/s41562-022-01394-8) | 2022 | 300k | 3D | Single | Exo | Synthetic | Classification |
| [Physics-IQ](https://arxiv.org/abs/2501.09038) · [Code](https://github.com/google-deepmind/physics-IQ-benchmark) | 2025 | 396 | Video | Single | Exo | Real | Generative physical prediction |
| [SPhyR](https://arxiv.org/abs/2505.16048) | 2025 | 1,296 | Image | Single | Undeclared | Synthetic | Physical prediction / infill |

**Vision-Based Spatial Reasoning**

| Benchmark | Year | Number | Modality | View | Perspective | Data source | Task |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [CLEVR](https://arxiv.org/abs/1612.06890) | 2017 | 853k | Image | Single | Exo | Simulation | VQA |
| [VSR](https://arxiv.org/abs/2205.00363) · [Code](https://github.com/cambridgeltl/visual-spatial-reasoning) | 2023 | 10,972 | Image | Single | Exo | Real | VQA |
| [What's Up](https://arxiv.org/abs/2310.19785) · [Code](https://github.com/amitakamath/whatsup_vlms) | 2023 | ≈8,000 | Image | Single | Exo | Real | VQA |
| [RocketScience](https://arxiv.org/abs/2509.02175) · [Code](https://github.com/nilshoehing/rocketscience) | 2025 | 482 | Image | Single | Exo | Real | VQA |
| [SpaRE](https://arxiv.org/abs/2504.20648) | 2025 | 3.4M | Image | Single | Exo | Real/Sim | VQA |
| [RealWorldQA](https://x.ai/news/grok-1.5v) | 2024 | 765 | Image | Single | Ego | Real | VQA |
| [3DSRBench](https://arxiv.org/abs/2412.07825) | 2025 | 2,772 | Image | Single | Exo | Real/Sim | VQA |
| [InternSpatial-Bench](https://arxiv.org/abs/2506.18385) | 2025 | 6,008 | Image | Single | Exo | Real | VQA |
| [OmniSpatial](https://arxiv.org/abs/2506.03135) · [Code](https://github.com/qizekun/OmniSpatial) | 2025 | ≈8,400 | Image | Single | Ego / Exo | Real | VQA |
| [Spatial457](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Spatial457_A_Diagnostic_Benchmark_for_6D_Spatial_Reasoning_of_Large_CVPR_2025_paper.html) | 2025 | 23,752 | Image | Single | Undeclared | Real | VQA |
| [All-Angles Bench](https://arxiv.org/abs/2504.15280) · [Code](https://github.com/Chenyu-Wang567/All-Angles-Bench) | 2025 | ≈2,100 | Image | Multi | Undeclared | Real | VQA |
| [EmbSpatial-Bench](https://arxiv.org/abs/2406.05756) | 2024 | 3,640 | Image | Single | Ego | Real | VQA |
| [MMSI-Bench](https://arxiv.org/abs/2505.23764) | 2025 | 1,000 | Image | Multi | Undeclared | Real | VQA |
| [MindCube](https://arxiv.org/abs/2506.21458) · [Code](https://github.com/mll-lab-nu/MindCube) | 2025 | 21,154 | Image | Multi | Undeclared | Simulation | VQA |
| [BLINK](https://arxiv.org/abs/2404.12390) | 2024 | 3,807 | Image | Single | Exo | Real | VQA |
| [NuScenes-SpatialQA](https://arxiv.org/abs/2504.03164) | 2025 | 3.3M+ | Video | Single / Multi | Ego / Exo | Real | VQA |
| [VSI-Bench](https://arxiv.org/abs/2412.14171) · [Code](https://github.com/vision-x-nyu/thinking-in-space) | 2025 | 5,130 | Video | Single | Ego | Real | VQA |
| [HiSpace](https://arxiv.org/abs/2612.00948) · [Code](https://github.com/fleurs03/humans-in-space) | 2026 | 6,000 | Video | Single | Exo | Real | VQA |
| [VLM4D](https://arxiv.org/abs/2508.02095) | 2025 | ≈1,800 | Video | Single | Ego / Exo | Real | VQA |
| [STI-Bench](https://arxiv.org/abs/2503.23765) | 2025 | 2,064 | Video | Single | Ego / Exo | Real | VQA |
| [DSI-Bench](https://arxiv.org/abs/2510.18873) | 2025 | ≈1,700 | Video | Single | Undeclared | Real | VQA |
| [SITE](https://arxiv.org/abs/2505.05456) | 2025 | 8,068 | Video | Single | Undeclared | Real/Sim | VQA |
| [RoboSpatial](https://arxiv.org/abs/2411.16537) | 2025 | 3M | Image/3D | Single | Ego | Real/Sim | VQA |
| [OSD](https://arxiv.org/abs/2406.01584) | 2024 | Undeclared | Image | Single | Exo | Real | VQA |
| [SpatialVLM](https://arxiv.org/abs/2401.12168) | 2024 | 2B | Image | Single | Exo | Real/Sim | VQA |
| [ProVision](https://arxiv.org/abs/2412.07012) · [Code](https://github.com/JieyuZ2/ProVision) | 2024 | 65k | Image | Single | Exo | Simulation | VQA |
| [WhatIsWhere](https://www.ijcai.org/Abstract/16/483) | 2016 | 6,000 | Image | Single | Exo | Real | VQA |
| [SURDS](https://arxiv.org/abs/2411.13112) · [Code](https://github.com/XiandaGuo/Drive-MLLM) | 2024 | 9,250 | Image | Single | Ego | Real | VQA |
| [EarthSpatialBench](https://arxiv.org/abs/2602.15918) | 2026 | 325k+ | Image | Single | Exo | Real | VQA |
| [PureSpace](https://doi.org/10.1109/cvprf71909.2026.00194) | 2026 | 1,200 | Image | Single | Undeclared | Simulation | VQA |
| [SAT](https://arxiv.org/abs/2412.07755) | 2025 | 175k / 150 | Image | Multi | Ego / Exo | Simulation | VQA |
| [SpatiaLQA](https://arxiv.org/abs/2602.20901) · [Code](https://github.com/xieyc99/SpatiaLQA) | 2026 | 9,605 | Image | Single | Exo | Real | VQA |
| [Q-Spatial++](https://arxiv.org/abs/2409.09788) · [Code](https://github.com/andrewliao11/Q-Spatial-Bench-code) · [SVQA-R1](https://arxiv.org/abs/2506.01371) | 2024 / 2025 | 101 | Image | Single | Exo | Real | VQA |

**3D Focused Spatial Reasoning**

| Benchmark | Year | Number | Modality | View | Perspective | Data source | Task |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [ScanQA](https://arxiv.org/abs/2112.10482) · [Code](https://github.com/ATR-DBI/ScanQA) | 2022 | 41,363 | 3D | Multi | Exo | Real (ScanNet) | 3D VQA |
| [SQA3D](https://arxiv.org/abs/2210.07474) | 2022 | 33,460 | 3D | Single | Ego | Real (ScanNet) | 3D VQA |
| [MMScan QA](https://arxiv.org/abs/2406.09401) · [Code](https://github.com/Sage-PhysicalAI/EmbodiedScan) | 2024 | 295K | 3D+Image | Single / Multi | Exo | Real (EmbodiedScan) | 3D VQA |
| [OpenEQA](https://doi.org/10.1109/CVPR52733.2024.01560) · [Code](https://github.com/facebookresearch/open-eqa) | 2024 | 1,632 | Video/3D | Single | Ego | Real (HM3D, ScanNet) | Embodied QA (EM / A splits) |
| [Space3D-Bench](https://arxiv.org/abs/2408.16662) | 2024 | 1,000 | 3D | Single | Ego | Real (Replica) | 3D QA |
| [Scan2Cap](https://arxiv.org/abs/2012.02206) | 2021 | 39,775 | 3D | Multi | Exo | Real (ScanNet) | 3D Captioning |
| [MMScan Captioning](https://arxiv.org/abs/2406.09401) · [Code](https://github.com/Sage-PhysicalAI/EmbodiedScan) | 2024 | 172k | 3D+Image | Single / Multi | Exo | Real (EmbodiedScan) | 3D Captioning |
| [ScanRefer](https://arxiv.org/abs/1912.08830) · [Code](https://github.com/daveredrum/ScanRefer) | 2020 | 51,583 | 3D | Multi | Exo | Real (ScanNet) | 3D Grounding |
| [Multi3DRefer](https://arxiv.org/abs/2309.05251) | 2023 | 42,735 | 3D | Multi | Exo | Real (ScanNet) | 3D Grounding |
| [SR3D](https://doi.org/10.1007/978-3-030-58452-8_25) · [Code](https://github.com/referit3d/referit3d) | 2020 | 83,572 | 3D | Multi | Exo | Real (ScanNet) | 3D Grounding |
| [NR3D](https://doi.org/10.1007/978-3-030-58452-8_25) · [Code](https://github.com/referit3d/referit3d) | 2020 | 41,503 | 3D | Multi | Exo | Real (ScanNet) | 3D Grounding |
| [SpaceEra++](https://arxiv.org/abs/2607.01784) | 2026 | 925k | Video/3D | Multi | Ego | Synthetic | 3D VQA |
| [Ego3D-Bench](https://arxiv.org/abs/2509.06266) | 2025 | 8,600+ | Image | Multi | Ego | Real | VQA |
| [SpatialScore](https://arxiv.org/abs/2505.17012) | 2025 | 28,093 (Hard: 1,400) | Image/3D | Multi | Undeclared | Real/Sim | VQA |
| [iVISPAR](https://arxiv.org/abs/2502.03214) · [Code](https://github.com/SharkyBamboozle/iVISPAR) | 2025 | 300 | 3D Env | Single | Exo | Simulation | Interactive reasoning |

**Robot**

| Benchmark | Year | Number | Modality | View | Perspective | Data source | Task |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [AI2-THOR](https://arxiv.org/abs/1712.05474) | 2017 | 120 (Scenes) | 3D Env | Multi | Ego | Simulation | Nav/Manip |
| [TDW](https://arxiv.org/abs/2007.04954) | 2020 | Infinite | 3D Env | Multi | Ego / Exo | Simulation | Physical Sim |
| [Habitat 2.0](https://arxiv.org/abs/2106.14405) · [Code](https://github.com/facebookresearch/habitat-lab) | 2021 | 100 (Scenes) | 3D Env | Multi | Ego | Simulation | Navigation |
| [iGibson 2.0](https://arxiv.org/abs/2108.03272) | 2021 | 15 (Scenes) | 3D Env | Multi | Ego | Simulation | Interactive Nav |
| [Habitat 3.0](https://arxiv.org/abs/2310.13724) | 2023 | 211 (Scenes) | 3D Env | Multi | Ego | Simulation | Social Nav |
| [R2R](https://arxiv.org/abs/1711.07280) · [Code](https://github.com/peteanderson80/Matterport3DSimulator) | 2018 | 21,567 | Image/Path | Multi | Ego | Real | Navigation |
| [RxR](https://arxiv.org/abs/2010.07954) | 2020 | 126,069 | Image/Path | Multi | Ego | Real | Navigation |

<a name="sec-8"></a>

## 8. Spatial Reconstruction and Generation

[Read Chapter 8](https://spatial-agi.github.io/read/chapter-8/) · [Chapter references](bib/chapters/08.md) · [本章中文清单](README.zh-CN.md#sec-8)

<a name="sec-8-1"></a>

### 8.1. 2D Spatial Generation

<a name="sec-8-1-1"></a>

#### 8.1.1. Text-to-image Generation

<p align="center">
  <img src="assets/figures/fig-8-1.jpg" width="60%" alt="Figure 8.1 — The latent-generator view of text-to-image generation">
</p>
<p align="center"><sub><b>Figure 8.1.</b> The latent-generator view of text-to-image generation. Top: the shared pipeline, the encoder <i>E</i> and the dashed paths are used only in training.</sub></p>

**2025**

- [**WISE: A World Knowledge-Informed Semantic Evaluation for Text-to-Image Generation** ![Paper][venue-icml]](https://arxiv.org/abs/2503.07265) [![Star](https://img.shields.io/github/stars/PKU-YuanGroup/WISE.svg?style=social&label=Star)](https://github.com/PKU-YuanGroup/WISE) <!-- 03-25 -->

**2024**

- [**GenAI-Bench: Evaluating and Improving Compositional Text-to-Visual Generation** ![Paper][venue-cvprw]](https://arxiv.org/abs/2406.13743) [![Star](https://img.shields.io/github/stars/linzhiqiu/t2v_metrics.svg?style=social&label=Star)](https://github.com/linzhiqiu/t2v_metrics) <!-- 06-24 -->
- [**Evaluating Text-to-Visual Generation with Image-to-Text Generation** ![Paper][venue-eccv]](https://arxiv.org/abs/2404.01291) [![Star](https://img.shields.io/github/stars/linzhiqiu/t2v_metrics.svg?style=social&label=Star)](https://github.com/linzhiqiu/t2v_metrics) <!-- 04-24 -->
- [**Getting it Right: Improving Spatial Consistency in Text-to-Image Models** ![Paper][venue-eccv]](https://arxiv.org/abs/2404.01197) [![Star](https://img.shields.io/github/stars/SPRIGHT-T2I/SPRIGHT.svg?style=social&label=Star)](https://github.com/SPRIGHT-T2I/SPRIGHT) <!-- 04-24 -->

**2023**

- [**Holistic Evaluation of Text-to-Image Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2311.04287) [![Star](https://img.shields.io/github/stars/stanford-crfm/helm.svg?style=social&label=Star)](https://github.com/stanford-crfm/helm) <!-- 11-23 -->
- [**GenEval: An object-focused framework for evaluating text-to-image alignment** ![Paper][venue-neurips]](https://arxiv.org/abs/2310.11513) [![Star](https://img.shields.io/github/stars/djghosh13/geneval.svg?style=social&label=Star)](https://github.com/djghosh13/geneval) <!-- 10-23 -->
- [**Pick-a-Pic: An Open Dataset of User Preferences for Text-to-Image Generation** ![Paper][venue-neurips]](https://arxiv.org/abs/2305.01569) [![Star](https://img.shields.io/github/stars/yuvalkirstain/PickScore.svg?style=social&label=Star)](https://github.com/yuvalkirstain/PickScore) <!-- 05-23 -->
- [**HRS-Bench: Holistic, Reliable and Scalable Benchmark for Text-to-Image Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2304.05390) [![Star](https://img.shields.io/github/stars/eslambakr/HRS_benchmark.svg?style=social&label=Star)](https://github.com/eslambakr/HRS_benchmark) <!-- 04-23 -->
- [**ImageReward: Learning and Evaluating Human Preferences for Text-to-Image Generation** ![Paper][venue-neurips]](https://arxiv.org/abs/2304.05977) [![Star](https://img.shields.io/github/stars/zai-org/ImageReward.svg?style=social&label=Star)](https://github.com/zai-org/ImageReward) <!-- 04-23 -->
- [**Consistency Models** ![Paper][venue-icml]](https://arxiv.org/abs/2303.01469) [![Star](https://img.shields.io/github/stars/openai/consistency_models.svg?style=social&label=Star)](https://github.com/openai/consistency_models) <!-- 03-23 -->
- [**TIFA: Accurate and Interpretable Text-to-Image Faithfulness Evaluation with Question Answering** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.11897) [![Star](https://img.shields.io/github/stars/Yushi-Hu/tifa.svg?style=social&label=Star)](https://github.com/Yushi-Hu/tifa) <!-- 03-23 -->

**2022**

- [**Benchmarking Spatial Relationships in Text-to-Image Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2212.10015) [![Star](https://img.shields.io/github/stars/microsoft/VISOR.svg?style=social&label=Star)](https://github.com/microsoft/VISOR) <!-- 12-22 -->
- [**Scalable Diffusion Models with Transformers** ![Paper][venue-iccv]](https://arxiv.org/abs/2212.09748) [![Star](https://img.shields.io/github/stars/facebookresearch/DiT.svg?style=social&label=Star)](https://github.com/facebookresearch/DiT) <!-- 12-22 -->
- [**LAION-5B: An open large-scale dataset for training next generation image-text models** ![Paper][venue-neurips]](https://arxiv.org/abs/2210.08402) [![Star](https://img.shields.io/github/stars/mlfoundations/open_clip.svg?style=social&label=Star)](https://github.com/mlfoundations/open_clip) <!-- 10-22 -->

**2021**

- [**High-Resolution Image Synthesis with Latent Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.10752) [![Star](https://img.shields.io/github/stars/CompVis/latent-diffusion.svg?style=social&label=Star)](https://github.com/CompVis/latent-diffusion) <!-- 12-21 -->

**Before 2020**

- [**Generative adversarial nets** ![Paper][venue-neurips]](https://papers.nips.cc/paper_files/paper/2014/hash/f033ed80deb0234979a61f95710dbe25-Abstract.html) [![Star](https://img.shields.io/github/stars/goodfeli/adversarial.svg?style=social&label=Star)](https://github.com/goodfeli/adversarial) <!-- 14 -->

<a name="sec-8-1-2"></a>

#### 8.1.2. 2D Spatial-aware Image Generation

<p align="center">
  <img src="assets/figures/fig-8-2.jpg" width="60%" alt="Figure 8.2 — Five mechanisms for injecting a spatial condition κ(&lt;i&gt;c&lt;/i&gt;) into a text-to-image denoiser: (a) side-branch control (ControlNet),">
</p>
<p align="center"><sub><b>Figure 8.2.</b> Five mechanisms for injecting a spatial condition κ(<i>c</i>) into a text-to-image denoiser: (a) side-branch control (ControlNet), (b) lightweight adapters (T2I-Adapter), (c) gated grounding (GLIGEN), (d) layout-aware cross-attention (LayoutDiffusion), and (e) inference-time guidance (BoxDiff).</sub></p>

**2024**

- [**Mastering Text-to-Image Diffusion: Recaptioning, Planning, and Generating with Multimodal LLMs** ![Paper][venue-icml]](https://arxiv.org/abs/2401.11708) [![Star](https://img.shields.io/github/stars/YangLing0818/RPG-DiffusionMaster.svg?style=social&label=Star)](https://github.com/YangLing0818/RPG-DiffusionMaster) <!-- 01-24 -->

**2023**

- [**SDXL: Improving Latent Diffusion Models for High-Resolution Image Synthesis** ![Paper][venue-iclr]](https://arxiv.org/abs/2307.01952) [![Star](https://img.shields.io/github/stars/Stability-AI/generative-models.svg?style=social&label=Star)](https://github.com/Stability-AI/generative-models) <!-- 07-23 -->
- [**BoxDiff: Text-to-Image Synthesis with Training-Free Box-Constrained Diffusion** ![Paper][venue-iccv]](https://arxiv.org/abs/2307.10816) [![Star](https://img.shields.io/github/stars/showlab/BoxDiff.svg?style=social&label=Star)](https://github.com/showlab/BoxDiff) <!-- 07-23 -->
- [**LayoutGPT: Compositional Visual Planning and Generation with Large Language Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2305.15393) [![Star](https://img.shields.io/github/stars/UCSB-AI/LayoutGPT.svg?style=social&label=Star)](https://github.com/UCSB-AI/LayoutGPT) <!-- 05-23 -->
- [**LayoutDiffusion: Controllable Diffusion Model for Layout-to-Image Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.17189) [![Star](https://img.shields.io/github/stars/ZGCTroy/LayoutDiffusion.svg?style=social&label=Star)](https://github.com/ZGCTroy/LayoutDiffusion) <!-- 03-23 -->
- [**T2I-Adapter: Learning Adapters to Dig Out More Controllable Ability for Text-to-Image Diffusion Models** ![Paper][venue-aaai]](https://arxiv.org/abs/2302.08453) [![Star](https://img.shields.io/github/stars/TencentARC/T2I-Adapter.svg?style=social&label=Star)](https://github.com/TencentARC/T2I-Adapter) <!-- 02-23 -->
- [**MultiDiffusion: Fusing Diffusion Paths for Controlled Image Generation** ![Paper][venue-icml]](https://arxiv.org/abs/2302.08113) [![Star](https://img.shields.io/github/stars/omerbt/MultiDiffusion.svg?style=social&label=Star)](https://github.com/omerbt/MultiDiffusion) <!-- 02-23 -->
- [**GLIGEN: Open-Set Grounded Text-to-Image Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.07093) [![Star](https://img.shields.io/github/stars/gligen/GLIGEN.svg?style=social&label=Star)](https://github.com/gligen/GLIGEN) <!-- 01-23 -->

**Before 2020**

- [**Deformable GANs for Pose-based Human Image Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/1801.00055) [![Star](https://img.shields.io/github/stars/AliaksandrSiarohin/pose-gan.svg?style=social&label=Star)](https://github.com/AliaksandrSiarohin/pose-gan) <!-- 12-17 -->

<a name="sec-8-1-3"></a>

#### 8.1.3. 2D Spatial Inpainting & Editing

<p align="center">
  <img src="assets/figures/fig-8-3.jpg" width="60%" alt="Figure 8.3 — Local 2D editing with context preservation (top) and five editing mechanisms: (a) masked denoising, where &lt;i&gt;M&lt;/i&gt; = 1 marks the e">
</p>
<p align="center"><sub><b>Figure 8.3.</b> Local 2D editing with context preservation (top) and five editing mechanisms: (a) masked denoising, where <i>M</i> = 1 marks the editable region, (b) inversion and rewrite, (c) instruction-tuned editing, (d) exemplar / reference-guided editing, and (e) drag-based optimization.</sub></p>

**2023**

- [**Emu Edit: Precise Image Editing via Recognition and Generation Tasks** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.10089) <!-- 11-23 -->
- [**DragDiffusion: Harnessing Diffusion Models for Interactive Point-Based Image Editing** ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.14435) [![Star](https://img.shields.io/github/stars/Yujun-Shi/DragDiffusion.svg?style=social&label=Star)](https://github.com/Yujun-Shi/DragDiffusion) <!-- 06-23 -->
- [**MagicBrush: A Manually Annotated Dataset for Instruction-Guided Image Editing** ![Paper][venue-neurips]](https://arxiv.org/abs/2306.10012) [![Star](https://img.shields.io/github/stars/OSU-NLP-Group/MagicBrush.svg?style=social&label=Star)](https://github.com/OSU-NLP-Group/MagicBrush) <!-- 06-23 -->
- [**Drag Your GAN: Interactive Point-based Manipulation on the Generative Image Manifold** ![Paper][venue-siggraph]](https://arxiv.org/abs/2305.10973) [![Star](https://img.shields.io/github/stars/XingangPan/DragGAN.svg?style=social&label=Star)](https://github.com/XingangPan/DragGAN) <!-- 05-23 -->

**2022**

- [**InstructPix2Pix: Learning to Follow Image Editing Instructions** ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.09800) [![Star](https://img.shields.io/github/stars/timothybrooks/instruct-pix2pix.svg?style=social&label=Star)](https://github.com/timothybrooks/instruct-pix2pix) <!-- 11-22 -->
- [**Null-text Inversion for Editing Real Images using Guided Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.09794) [![Star](https://img.shields.io/github/stars/google/prompt-to-prompt.svg?style=social&label=Star)](https://github.com/google/prompt-to-prompt/blob/main/null_text_w_ptp.ipynb) <!-- 11-22 -->
- [**Imagic: Text-Based Real Image Editing with Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2210.09276) <!-- 10-22 -->
- [**Prompt-to-Prompt Image Editing with Cross-Attention Control** ![Paper][venue-iclr]](https://arxiv.org/abs/2208.01626) [![Star](https://img.shields.io/github/stars/google/prompt-to-prompt.svg?style=social&label=Star)](https://github.com/google/prompt-to-prompt) <!-- 08-22 -->

<a name="sec-8-2"></a>

### 8.2. 3D Spatial Reconstruction and Generation

<a name="sec-8-2-1"></a>

#### 8.2.1. 3D Object Synthesis

<p align="center">
  <img src="assets/figures/fig-8-5.jpg" width="60%" alt="Figure 8.5 — Four paradigm families for 3D object synthesis: (P1) 3D-native generation, (P2) distillation from a frozen 2D diffusion prior (SDS">
</p>
<p align="center"><sub><b>Figure 8.5.</b> Four paradigm families for 3D object synthesis: (P1) 3D-native generation, (P2) distillation from a frozen 2D diffusion prior (SDS), (P3) multi-view generation with a fine-tuned prior, then lifting to 3D, and (P4) learned direct-to-3D routes, by one-pass reconstruction or iterative 3D latent sampling.</sub></p>

**2025**

- [**AR-1-to-3: Single Image to Consistent 3D Object via Next-View Prediction** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.02438) <!-- 25 -->
- [**T23D-QA: An Open Dataset and Benchmark for Text-driven 3D Generation Quality Assessment** ![Paper][venue-acmmm]](https://doi.org/10.1145/3746027.3758302) <!-- 25 -->
- [**Hunyuan3D-Omni: A Unified Framework for Controllable Generation of 3D Assets** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.21245) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/Hunyuan3D-Omni.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/Hunyuan3D-Omni) <!-- 09-25 -->
- [**Gen3DEval: Using vLLMs for Automatic Evaluation of Generated 3D Objects** ![Paper][venue-cvpr]](https://arxiv.org/abs/2504.08125) <!-- 04-25 -->
- [**High-fidelity 3D Object Generation from Single Image with RGBN-Volume Gaussian Reconstruction Model** ![Paper][venue-cvpr]](https://arxiv.org/abs/2504.01512) <!-- 04-25 -->
- [**Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.12202) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/Hunyuan3D-2.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) <!-- 01-25 -->
- [**SPAR3D: Stable Point-Aware Reconstruction of 3D Objects from Single Images** ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.04689) <!-- 01-25 -->

**2024**

- [**GaussianDreamer: Fast Generation from Text to 3D Gaussians by Bridging 2D and 3D Diffusion Models** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.00649) [![Star](https://img.shields.io/github/stars/hustvl/GaussianDreamer.svg?style=social&label=Star)](https://github.com/hustvl/GaussianDreamer) <!-- 24 -->
- [**Benchmarking and Learning Multi-Dimensional Quality Evaluator for Text-To-3D Generation** ![Paper][venue-iccv]](https://arxiv.org/abs/2412.11170) <!-- 12-24 -->
- [**GT23D-Bench: A Comprehensive General Text-to-3D Generation Benchmark** ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.09997) <!-- 12-24 -->
- [**Structured 3D Latents for Scalable and Versatile 3D Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.01506) [![Star](https://img.shields.io/github/stars/microsoft/TRELLIS.svg?style=social&label=Star)](https://github.com/microsoft/TRELLIS) <!-- 12-24 -->
- [**Hunyuan3D 1.0: A Unified Framework for Text-to-3D and Image-to-3D Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2411.02293) <!-- 11-24 -->
- [**3DTopia-XL: Scaling High-quality 3D Asset Generation via Primitive Diffusion** ![Paper][venue-cvpr]](https://arxiv.org/abs/2409.12957) [![Star](https://img.shields.io/github/stars/3DTopia/3DTopia-XL.svg?style=social&label=Star)](https://github.com/3DTopia/3DTopia-XL) <!-- 09-24 -->
- [**Meta 3D Gen** ![Paper][venue-arxiv]](https://arxiv.org/abs/2407.02599) <!-- 07-24 -->
- [**CLAY: A Controllable Large-scale Generative Model for Creating High-quality 3D Assets** ![Paper][venue-tog]](https://arxiv.org/abs/2406.13897) <!-- 05-24 -->
- [**InstantMesh: Efficient 3D Mesh Generation from a Single Image with Sparse-view Large Reconstruction Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2404.07191) [![Star](https://img.shields.io/github/stars/TencentARC/InstantMesh.svg?style=social&label=Star)](https://github.com/TencentARC/InstantMesh) <!-- 04-24 -->
- [**TripoSR: Fast 3D Object Reconstruction from a Single Image** ![Paper][venue-arxiv]](https://arxiv.org/abs/2403.02151) [![Star](https://img.shields.io/github/stars/VAST-AI-Research/TripoSR.svg?style=social&label=Star)](https://github.com/VAST-AI-Research/TripoSR) <!-- 03-24 -->
- [**CRM: Single Image to 3D Textured Mesh with Convolutional Reconstruction Model** ![Paper][venue-eccv]](https://arxiv.org/abs/2403.05034) <!-- 03-24 -->
- [**LGM: Large Multi-view Gaussian Model for High-Resolution 3D Content Creation** ![Paper][venue-eccv]](https://arxiv.org/abs/2402.05054) [![Star](https://img.shields.io/github/stars/3DTopia/LGM.svg?style=social&label=Star)](https://github.com/3DTopia/LGM) <!-- 02-24 -->

**2023**

- [**LRM: Large Reconstruction Model for Single Image to 3D** ![Paper][venue-iclr]](https://arxiv.org/abs/2311.04400) [![Star](https://img.shields.io/github/stars/3DTopia/OpenLRM.svg?style=social&label=Star)](https://github.com/3DTopia/OpenLRM) <!-- 11-23 -->
- [**Zero123++: a Single Image to Consistent Multi-view Diffusion Base Model** ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.15110) [![Star](https://img.shields.io/github/stars/SUDO-AI-3D/zero123plus.svg?style=social&label=Star)](https://github.com/SUDO-AI-3D/zero123plus) <!-- 10-23 -->
- [**Objaverse-XL: A Universe of 10M+ 3D Objects** ![Paper][venue-neurips]](https://arxiv.org/abs/2307.05663) [![Star](https://img.shields.io/github/stars/allenai/objaverse-xl.svg?style=social&label=Star)](https://github.com/allenai/objaverse-xl) <!-- 07-23 -->
- [**ProlificDreamer: High-Fidelity and Diverse Text-to-3D Generation with Variational Score Distillation** ![Paper][venue-neurips]](https://arxiv.org/abs/2305.16213) [![Star](https://img.shields.io/github/stars/threestudio-project/threestudio.svg?style=social&label=Star)](https://github.com/threestudio-project/threestudio) <!-- 05-23 -->
- [**Zero-1-to-3: Zero-shot One Image to 3D Object** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.11328) [![Star](https://img.shields.io/github/stars/cvlab-columbia/zero123.svg?style=social&label=Star)](https://github.com/cvlab-columbia/zero123) <!-- 03-23 -->

**2022**

- [**Objaverse: A Universe of Annotated 3D Objects** ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.08051) <!-- 12-22 -->
- [**DreamFusion: Text-to-3D using 2D Diffusion** ![Paper][venue-iclr]](https://arxiv.org/abs/2209.14988) <!-- 09-22 -->
- [**Google Scanned Objects: A High-Quality Dataset of 3D Scanned Household Items** ![Paper][venue-icra]](https://arxiv.org/abs/2204.11918) <!-- 04-22 -->

<a name="sec-8-2-2"></a>

#### 8.2.2. 3D Scene Synthesis

<p align="center">
  <img src="assets/figures/fig-8-7.jpg" width="60%" alt="Figure 8.7 — Four paradigm families for 3D scene synthesis: (a) layout- or scene-graph-conditioned placement of objects, (b) view-to-3D reconst">
</p>
<p align="center"><sub><b>Figure 8.7.</b> Four paradigm families for 3D scene synthesis: (a) layout- or scene-graph-conditioned placement of objects, (b) view-to-3D reconstruction into a radiance field or 3D Gaussians, (c) view-to-view synthesis with no explicit 3D, and (d) video-model-based synthesis along a camera path.</sub></p>

**2025**

- [**CausNVS: Autoregressive Multi-view Diffusion for Flexible 3D Novel View Synthesis** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.06579) <!-- 09-25 -->
- [**GEN3C: 3D-Informed World-Consistent Video Generation with Precise Camera Control** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.03751) [![Star](https://img.shields.io/github/stars/nv-tlabs/GEN3C.svg?style=social&label=Star)](https://github.com/nv-tlabs/GEN3C) <!-- 03-25 -->
- [**Generative Gaussian Splatting: Generating 3D Scenes with Video Diffusion Priors** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.13272) <!-- 03-25 -->
- [**Stable Virtual Camera: Generative View Synthesis with Diffusion Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.14489) <!-- 03-25 -->

**2024**

- [**CAT4D: Create Anything in 4D with Multi-View Video Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2411.18613) <!-- 11-24 -->
- [**MVSplat360: Feed-Forward 360 Scene Synthesis from Sparse Views** ![Paper][venue-neurips]](https://arxiv.org/abs/2411.04924) [![Star](https://img.shields.io/github/stars/donydchen/mvsplat360.svg?style=social&label=Star)](https://github.com/donydchen/mvsplat360) <!-- 11-24 -->
- [**ViewCrafter: Taming Video Diffusion Models for High-fidelity Novel View Synthesis** ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.02048) <!-- 09-24 -->
- [**CityCraft: A Real Crafter for 3D City Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2406.04983) <!-- 06-24 -->
- [**Diffusion for World Modeling: Visual Details Matter in Atari** ![Paper][venue-neurips]](https://arxiv.org/abs/2405.12399) [![Star](https://img.shields.io/github/stars/eloialonso/diamond.svg?style=social&label=Star)](https://github.com/eloialonso/diamond) <!-- 05-24 -->
- [**MVSplat: Efficient 3D Gaussian Splatting from Sparse Multi-view Images** ![Paper][venue-eccv]](https://arxiv.org/abs/2403.14627) [![Star](https://img.shields.io/github/stars/donydchen/mvsplat.svg?style=social&label=Star)](https://github.com/donydchen/mvsplat) <!-- 03-24 -->
- [**GALA3D: Towards Text-to-3D Complex Scene Generation via Layout-guided Generative Gaussian Splatting** ![Paper][venue-icml]](https://arxiv.org/abs/2402.07207) <!-- 02-24 -->

**2023**

- [**MotionCtrl: A Unified and Flexible Motion Controller for Video Generation** ![Paper][venue-siggraph]](https://arxiv.org/abs/2312.03641) [![Star](https://img.shields.io/github/stars/TencentARC/MotionCtrl.svg?style=social&label=Star)](https://github.com/TencentARC/MotionCtrl) <!-- 12-23 -->
- [**PixelSplat: 3D Gaussian Splats from Image Pairs for Scalable Generalizable 3D Reconstruction** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.12337) [![Star](https://img.shields.io/github/stars/dcharatan/pixelsplat.svg?style=social&label=Star)](https://github.com/dcharatan/pixelsplat) <!-- 12-23 -->

**Before 2020**

- [**Stereo magnification: learning view synthesis using multiplane images** ![Paper][venue-tog]](https://arxiv.org/abs/1805.09817) [![Star](https://img.shields.io/github/stars/google/stereo-magnification.svg?style=social&label=Star)](https://github.com/google/stereo-magnification) <!-- 05-18 -->

<a name="sec-8-2-3"></a>

#### 8.2.3. 3D Scene Reconstruction

<p align="center">
  <img src="assets/figures/fig-8-9.jpg" width="60%" alt="Figure 8.9 — Three paradigm families for 3D scene reconstruction: (P1) iterative per-scene optimization, (P2) feed-forward reconstruction with ">
</p>
<p align="center"><sub><b>Figure 8.9.</b> Three paradigm families for 3D scene reconstruction: (P1) iterative per-scene optimization, (P2) feed-forward reconstruction with weights shared across scenes, and (P3) generative completion of unseen (hatched) regions from a learned prior.</sub></p>

**2025**

- [**Rayzer: a Self-Supervised Large View Synthesis Model** ![Paper][venue-iccv]](https://arxiv.org/abs/2505.00702) <!-- 05-25 -->
- [**LaRI: Layered Ray Intersections for Single-view 3D Geometric Reasoning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.18424) <!-- 04-25 -->
- [**Bolt3D: Generating 3D Scenes in Seconds** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.14445) <!-- 03-25 -->
- [**VGGT: Visual Geometry Grounded Transformer** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.11651) [![Star](https://img.shields.io/github/stars/facebookresearch/vggt.svg?style=social&label=Star)](https://github.com/facebookresearch/vggt) <!-- 03-25 -->
- [**TripoSG: High-Fidelity 3D Shape Synthesis using Large-Scale Rectified Flow Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.06608) [![Star](https://img.shields.io/github/stars/VAST-AI-Research/TripoSG.svg?style=social&label=Star)](https://github.com/VAST-AI-Research/TripoSG) <!-- 02-25 -->
- [**FLARE: Feed-forward Geometry, Appearance and Camera Estimation from Uncalibrated Sparse Views** ![Paper][venue-cvpr]](https://arxiv.org/abs/2502.12138) <!-- 02-25 -->
- [**Continuous 3D Perception Model with Persistent State** ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.12387) [![Star](https://img.shields.io/github/stars/CUT3R/CUT3R.svg?style=social&label=Star)](https://github.com/CUT3R/CUT3R) <!-- 01-25 -->
- [**Fast3R: Towards 3D Reconstruction of 1000+ Images in One Forward Pass** ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.13928) [![Star](https://img.shields.io/github/stars/facebookresearch/fast3r.svg?style=social&label=Star)](https://github.com/facebookresearch/fast3r) <!-- 01-25 -->

**2024**

- [**No Pose, No Problem: Surprisingly Simple 3D Gaussian Splats from Sparse Unposed Images** ![Paper][venue-iclr]](https://arxiv.org/abs/2410.24207) [![Star](https://img.shields.io/github/stars/cvg/NoPoSplat.svg?style=social&label=Star)](https://github.com/cvg/NoPoSplat) <!-- 10-24 -->
- [**Flash3D: Feed-Forward Generalisable 3D Scene Reconstruction from a Single Image** ![Paper][venue-3dv]](https://arxiv.org/abs/2406.04343) [![Star](https://img.shields.io/github/stars/eldar/flash3d.svg?style=social&label=Star)](https://github.com/eldar/flash3d) <!-- 06-24 -->
- [**LRM-Zero: Training Large Reconstruction Models with Synthesized Data** ![Paper][venue-neurips]](https://arxiv.org/abs/2406.09371) [![Star](https://img.shields.io/github/stars/desaixie/zeroverse.svg?style=social&label=Star)](https://github.com/desaixie/zeroverse) <!-- 06-24 -->
- [**CAT3D: Create Anything in 3D with Multi-View Diffusion Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2405.10314) <!-- 05-24 -->

**2023**

- [**GeoMVSNet: Learning Multi-View Stereo with Geometry Perception** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.02060) [![Star](https://img.shields.io/github/stars/doubleZ0108/GeoMVSNet.svg?style=social&label=Star)](https://github.com/doubleZ0108/GeoMVSNet) <!-- 23 -->
- [**MuRF: Multi-Baseline Radiance Fields** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.04565) [![Star](https://img.shields.io/github/stars/autonomousvision/murf.svg?style=social&label=Star)](https://github.com/autonomousvision/murf) <!-- 12-23 -->
- [**Splatter Image: Ultra-Fast Single-View 3D Reconstruction** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.13150) [![Star](https://img.shields.io/github/stars/szymanowiczs/splatter-image.svg?style=social&label=Star)](https://github.com/szymanowiczs/splatter-image) <!-- 12-23 -->
- [**XCube: Large-Scale 3D Generative Modeling using Sparse Voxel Hierarchies** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.03806) [![Star](https://img.shields.io/github/stars/nv-tlabs/XCube.svg?style=social&label=Star)](https://github.com/nv-tlabs/XCube) <!-- 12-23 -->
- [**Depth-Regularized Optimization for 3D Gaussian Splatting in Few-Shot Images** ![Paper][venue-cvprw]](https://arxiv.org/abs/2311.13398) [![Star](https://img.shields.io/github/stars/robot0321/DepthRegularizedGS.svg?style=social&label=Star)](https://github.com/robot0321/DepthRegularizedGS) <!-- 11-23 -->
- [**Stable Video Diffusion: Scaling Latent Video Diffusion Models to Large Datasets** ![Paper][venue-arxiv]](https://arxiv.org/abs/2311.15127) [![Star](https://img.shields.io/github/stars/Stability-AI/generative-models.svg?style=social&label=Star)](https://github.com/Stability-AI/generative-models) <!-- 11-23 -->
- [**ZeroNVS: Zero-Shot 360-Degree View Synthesis from a Single Image** ![Paper][venue-cvpr]](https://arxiv.org/abs/2310.17994) [![Star](https://img.shields.io/github/stars/kylesargent/ZeroNVS.svg?style=social&label=Star)](https://github.com/kylesargent/ZeroNVS) <!-- 10-23 -->
- [**ScanNet++: A High-Fidelity Dataset of 3D Indoor Scenes** ![Paper][venue-iccv]](https://arxiv.org/abs/2308.11417) <!-- 08-23 -->
- [**FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning** ![Paper][venue-iclr]](https://arxiv.org/abs/2307.08691) [![Star](https://img.shields.io/github/stars/Dao-AILab/flash-attention.svg?style=social&label=Star)](https://github.com/Dao-AILab/flash-attention) <!-- 07-23 -->
- [**LightGlue: Local Feature Matching at Light Speed** ![Paper][venue-iccv]](https://arxiv.org/abs/2306.13643) [![Star](https://img.shields.io/github/stars/cvg/LightGlue.svg?style=social&label=Star)](https://github.com/cvg/LightGlue) <!-- 06-23 -->
- [**Michelangelo: Conditional 3D Shape Generation based on Shape-Image-Text Aligned Latent Representation** ![Paper][venue-neurips]](https://arxiv.org/abs/2306.17115) [![Star](https://img.shields.io/github/stars/NeuralCarver/Michelangelo.svg?style=social&label=Star)](https://github.com/NeuralCarver/Michelangelo) <!-- 06-23 -->
- [**Explicit Correspondence Matching for Generalizable Neural Radiance Fields** ![Paper][venue-tpami]](https://arxiv.org/abs/2304.12294) [![Star](https://img.shields.io/github/stars/donydchen/matchnerf.svg?style=social&label=Star)](https://github.com/donydchen/matchnerf) <!-- 04-23 -->
- [**Make-It-3D: High-Fidelity 3D Creation from A Single Image with Diffusion Prior** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.14184) [![Star](https://img.shields.io/github/stars/junshutang/Make-It-3D.svg?style=social&label=Star)](https://github.com/junshutang/Make-It-3D) <!-- 03-23 -->

**2021**

- [**Plenoxels: Radiance Fields without Neural Networks** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.05131) [![Star](https://img.shields.io/github/stars/sxyu/svox2.svg?style=social&label=Star)](https://github.com/sxyu/svox2) <!-- 12-21 -->
- [**Mip-NeRF 360: Unbounded Anti-Aliased Neural Radiance Fields** ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.12077) <!-- 11-21 -->

**Before 2020**

- [**Scene Representation Networks: Continuous 3D-Structure-Aware Neural Scene Representations** ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2019/hash/b5dc4e5d9b495d0196f61d45b26ef33e-Abstract.html) [![Star](https://img.shields.io/github/stars/vsitzmann/scene-representation-networks.svg?style=social&label=Star)](https://github.com/vsitzmann/scene-representation-networks) <!-- 19 -->
- [**Local light field fusion: practical view synthesis with prescriptive sampling guidelines** ![Paper][venue-tog]](https://doi.org/10.1145/3306346.3322980) [![Star](https://img.shields.io/github/stars/Fyusion/LLFF.svg?style=social&label=Star)](https://github.com/Fyusion/LLFF) <!-- 19 -->
- [**GeoNet: Unsupervised Learning of Dense Depth, Optical Flow and Camera Pose** ![Paper][venue-cvpr]](https://arxiv.org/abs/1803.02276) [![Star](https://img.shields.io/github/stars/yzcjtr/GeoNet.svg?style=social&label=Star)](https://github.com/yzcjtr/GeoNet) <!-- 03-18 -->
- [**Tanks and Temples: Benchmarking large-scale scene reconstruction** ![Paper][venue-tog]](https://doi.org/10.1145/3072959.3073599) [![Star](https://img.shields.io/github/stars/isl-org/TanksAndTemples.svg?style=social&label=Star)](https://github.com/isl-org/TanksAndTemples) <!-- 17 -->
- [**Building Rome in a day** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2009.5459148) <!-- 09 -->

<a name="sec-8-2-4"></a>

#### 8.2.4. 3D Panorama Synthesis

<p align="center">
  <img src="assets/figures/fig-8-10.jpg" width="60%" alt="Figure 8.10 — The four method families of 3D panorama synthesis, linked by a panoramic intermediate (top): (a) panoramic image synthesis, (b) pa">
</p>
<p align="center"><sub><b>Figure 8.10.</b> The four method families of 3D panorama synthesis, linked by a panoramic intermediate (top): (a) panoramic image synthesis, (b) panoramic video generation, (c) panoramic 3D reconstruction, and (d) panorama-based 3D scene generation.</sub></p>

**2026**

- [**OmniDrag: Enabling Motion Control for Omnidirectional Image-to-Video Generation** ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-025-02629-7) <!-- 26 -->

**2025**

- [**Marble: A Multimodal World Model** ![Paper][venue-world-labs]](https://worldlabs.ai/blog/marble-world-model) <!-- 25 -->
- [**DreamCube: RGB-D Panorama Generation via Multi-Plane Synchronization** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.02311) <!-- 25 -->
- [**PanoDiT: Panoramic Videos Generation with Diffusion Transformer** ![Paper][venue-aaai]](https://doi.org/10.1609/aaai.v39i10.33089) <!-- 25 -->
- [**Spherical Manifold Guided Diffusion Model for Panoramic Image Generation** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Sun_Spherical_Manifold_Guided_Diffusion_Model_for_Panoramic_Image_Generation_CVPR_2025_paper.html) [![Star](https://img.shields.io/github/stars/chronos123/SMGD.svg?style=social&label=Star)](https://github.com/chronos123/SMGD) <!-- 25 -->
- [**JoPano: Unified Panorama Generation via Joint Modeling** ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.06885) [![Star](https://img.shields.io/github/stars/VIPL-GENUN/JoPano.svg?style=social&label=Star)](https://github.com/VIPL-GENUN/JoPano) <!-- 12-25 -->
- [**PanFlow: Decoupled Motion Control for Panoramic Video Generation** ![Paper][venue-aaai]](https://arxiv.org/abs/2512.00832) [![Star](https://img.shields.io/github/stars/chengzhag/PanFlow.svg?style=social&label=Star)](https://github.com/chengzhag/PanFlow) <!-- 11-25 -->
- [**PanoLora: Bridging Perspective and Panoramic Video Generation with LoRA Adaptation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.11092) <!-- 09-25 -->
- [**PanoWorld-X: Generating Explorable Panoramic Worlds via Sphere-Aware Video Diffusion** ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.24997) <!-- 09-25 -->
- [**Matrix-3D: Omnidirectional Explorable 3D World Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.08086) [![Star](https://img.shields.io/github/stars/SkyworkAI/Matrix-3D.svg?style=social&label=Star)](https://github.com/SkyworkAI/Matrix-3D) <!-- 08-25 -->
- [**Seam360GS: Seamless 360° Gaussian Splatting from Real-World Omnidirectional Images** ![Paper][venue-iccv]](https://arxiv.org/abs/2508.20080) <!-- 08-25 -->
- [**TiP4GEN: Text to Immersive Panorama 4D Scene Generation** ![Paper][venue-acmmm]](https://arxiv.org/abs/2508.12415) <!-- 08-25 -->
- [**HunyuanWorld 1.0: Generating Immersive, Explorable, and Interactive 3D Worlds from Words or Pixels** ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.21809) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanWorld-1.0.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) <!-- 07-25 -->
- [**TanDiT: Tangent-Plane Diffusion Transformer for High-Quality 360° Panorama Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.21681) <!-- 06-25 -->
- [**ViewPoint: Panoramic Video Generation with Pretrained Diffusion Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2506.23513) <!-- 06-25 -->
- [**Conditional Panoramic Image Generation via Masked Autoregressive Modeling** ![Paper][venue-neurips]](https://arxiv.org/abs/2505.16862) <!-- 05-25 -->
- [**PanoWan: Lifting Diffusion Video Generation Models to 360° with Latitude/Longitude-aware Mechanisms** ![Paper][venue-neurips]](https://arxiv.org/abs/2505.22016) <!-- 05-25 -->
- [**SphereDiff: Tuning-free 360° Static and Dynamic Panorama Generation via Spherical Latent Representation** ![Paper][venue-aaai]](https://arxiv.org/abs/2504.14396) [![Star](https://img.shields.io/github/stars/pmh9960/SphereDiff.svg?style=social&label=Star)](https://github.com/pmh9960/SphereDiff) <!-- 04-25 -->
- [**Beyond the Frame: Generating 360° Panoramic Videos from Perspective Videos** ![Paper][venue-iccv]](https://arxiv.org/abs/2504.07940) <!-- 04-25 -->
- [**HoloTime: Taming Video Diffusion Models for Panoramic 4D Scene Generation** ![Paper][venue-acmmm]](https://arxiv.org/abs/2504.21650) [![Star](https://img.shields.io/github/stars/PKU-YuanGroup/HoloTime.svg?style=social&label=Star)](https://github.com/PKU-YuanGroup/HoloTime) <!-- 04-25 -->
- [**Panorama Generation From NFoV Image Done Right** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.18420) [![Star](https://img.shields.io/github/stars/iSEE-Laboratory/PanoDecouple.svg?style=social&label=Star)](https://github.com/iSEE-Laboratory/PanoDecouple) <!-- 03-25 -->
- [**CubeDiff: Repurposing Diffusion-Based Image Models for Panorama Generation** ![Paper][venue-iclr]](https://arxiv.org/abs/2501.17162) <!-- 01-25 -->

**2024**

- [**DynamicScaler: Seamless and Scalable Video Generation for Panoramic Scenes** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.11100) [![Star](https://img.shields.io/github/stars/sh-Lin/DynamicScaler.svg?style=social&label=Star)](https://github.com/sh-Lin/DynamicScaler) <!-- 12-24 -->
- [**GenEx: Generating an Explorable World** ![Paper][venue-iclr]](https://arxiv.org/abs/2412.09624) <!-- 12-24 -->
- [**Imagine360: Immersive 360 Video Generation from Perspective Anchor** ![Paper][venue-neurips]](https://arxiv.org/abs/2412.03552) [![Star](https://img.shields.io/github/stars/3DTopia/Imagine360.svg?style=social&label=Star)](https://github.com/3DTopia/Imagine360) <!-- 12-24 -->
- [**PanSplat: 4K Panorama Synthesis with Feed-Forward Gaussian Splatting** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.12096) [![Star](https://img.shields.io/github/stars/chengzhag/PanSplat.svg?style=social&label=Star)](https://github.com/chengzhag/PanSplat) <!-- 12-24 -->
- [**From an Image to a Scene: Learning to Imagine the World from a Million 360° Videos** ![Paper][venue-neurips]](https://arxiv.org/abs/2412.07770) <!-- 12-24 -->
- [**DiffPano: Scalable and Consistent Text to Panorama Generation with Spherical Epipolar-Aware Diffusion** ![Paper][venue-neurips]](https://arxiv.org/abs/2410.24203) [![Star](https://img.shields.io/github/stars/zju3dv/DiffPano.svg?style=social&label=Star)](https://github.com/zju3dv/DiffPano) <!-- 10-24 -->
- [**LayerPano3D: Layered 3D Panorama for Hyper-Immersive Scene Generation** ![Paper][venue-siggraph]](https://arxiv.org/abs/2408.13252) <!-- 08-24 -->
- [**Taming Stable Diffusion for Text to 360° Panorama Image Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.07949) [![Star](https://img.shields.io/github/stars/chengzhag/PanFusion.svg?style=social&label=Star)](https://github.com/chengzhag/PanFusion) <!-- 04-24 -->
- [**360DVD: Controllable Panorama Video Generation with 360-Degree Video Diffusion Model** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.06578) <!-- 01-24 -->

**2023**

- [**MVDiffusion: Enabling Holistic Multi-view Image Generation with Correspondence-Aware Diffusion** ![Paper][venue-neurips]](https://arxiv.org/abs/2307.01097) [![Star](https://img.shields.io/github/stars/Tangshitao/MVDiffusion.svg?style=social&label=Star)](https://github.com/Tangshitao/MVDiffusion) <!-- 07-23 -->

**2022**

- [**Text2Light: Zero-Shot Text-Driven HDR Panorama Generation** ![Paper][venue-tog]](https://doi.org/10.1145/3550454.3555447) <!-- 22 -->

**2020**

- [**Denoising Diffusion Probabilistic Models** ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html) [![Star](https://img.shields.io/github/stars/hojonathanho/diffusion.svg?style=social&label=Star)](https://github.com/hojonathanho/diffusion) <!-- 20 -->

<a name="sec-8-2-5"></a>

#### 8.2.5. 3D Scene Editing

<p align="center">
  <img src="assets/figures/fig-8-12.jpg" width="60%" alt="Figure 8.12 — Five method families for 3D scene editing: (a) 2D-lifted iterative editing, (b) multi-view-consistent guidance, (c) 3D-native prim">
</p>
<p align="center"><sub><b>Figure 8.12.</b> Five method families for 3D scene editing: (a) 2D-lifted iterative editing, (b) multi-view-consistent guidance, (c) 3D-native primitive editing, (d) LLM-integrated editing, and (e) efficient and training-free editing.</sub></p>

**2025**

- [**Feedforward 3D Editing via Text-Steerable Image-to-3D** ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.13678) [![Star](https://img.shields.io/github/stars/ziqi-ma/Steer3D.svg?style=social&label=Star)](https://github.com/ziqi-ma/Steer3D) <!-- 12-25 -->
- [**Towards Scalable and Consistent 3D Editing** ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.02994) [![Star](https://img.shields.io/github/stars/LVLab-SMU/3DEditFormer.svg?style=social&label=Star)](https://github.com/LVLab-SMU/3DEditFormer) <!-- 10-25 -->
- [**GaussEdit: Adaptive 3D Scene Editing With Text and Image Prompts** ![Paper][venue-tvcg]](https://arxiv.org/abs/2509.26055) <!-- 09-25 -->
- [**LL3M: Large Language 3D Modelers** ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.08228) [![Star](https://img.shields.io/github/stars/threedle/ll3m.svg?style=social&label=Star)](https://github.com/threedle/ll3m) <!-- 08-25 -->
- [**VoxHammer: Training-Free Precise and Coherent 3D Editing in Native 3D Space** ![Paper][venue-3dv]](https://arxiv.org/abs/2508.19247) [![Star](https://img.shields.io/github/stars/Nelipot-Lee/VoxHammer.svg?style=social&label=Star)](https://github.com/Nelipot-Lee/VoxHammer) <!-- 08-25 -->
- [**InterGSEdit: Interactive 3D Gaussian Splatting Editing with 3D Geometry-Consistent Attention Prior** ![Paper][venue-iccv]](https://arxiv.org/abs/2507.04961) <!-- 07-25 -->
- [**ShapeLLM-Omni: A Native Multimodal LLM for 3D Generation and Understanding** ![Paper][venue-neurips]](https://arxiv.org/abs/2506.01853) [![Star](https://img.shields.io/github/stars/JAMESYJL/ShapeLLM-Omni.svg?style=social&label=Star)](https://github.com/JAMESYJL/ShapeLLM-Omni) <!-- 06-25 -->
- [**CMD: Controllable Multiview Diffusion for 3D Editing and Progressive Generation** ![Paper][venue-siggraph]](https://arxiv.org/abs/2505.07003) <!-- 05-25 -->
- [**ARAP-GS: Drag-driven As-Rigid-As-Possible 3D Gaussian Splatting Editing with Diffusion Prior** ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.12788) <!-- 04-25 -->
- [**Morpheus: Text-Driven 3D Gaussian Splat Shape and Color Stylization** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.02009) <!-- 03-25 -->

**2024**

- [**CTRL-D: Controllable Dynamic 3D Scene Editing with Personalized 2D Diffusion** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.01792) <!-- 12-24 -->
- [**View-Consistent 3D Editing with Gaussian Splatting** ![Paper][venue-eccv]](https://arxiv.org/abs/2403.11868) <!-- 03-24 -->
- [**SAGD: Boundary-Enhanced Segment Anything in 3D Gaussian via Gaussian Decomposition** ![Paper][venue-paper]](https://arxiv.org/abs/2401.17857) [![Star](https://img.shields.io/github/stars/XuHu0529/SAGS.svg?style=social&label=Star)](https://github.com/XuHu0529/SAGS) <!-- 01-24 -->
- [**GPT-4V(ision) is a Human-Aligned Evaluator for Text-to-3D Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.04092) [![Star](https://img.shields.io/github/stars/3DTopia/GPTEval3D.svg?style=social&label=Star)](https://github.com/3DTopia/GPTEval3D) <!-- 01-24 -->

**2023**

- [**Free-Editor: Zero-Shot Text-Driven 3D Scene Editing** ![Paper][venue-eccv]](https://arxiv.org/abs/2312.13663) [![Star](https://img.shields.io/github/stars/nazmul-karim170/Free-Editor.svg?style=social&label=Star)](https://github.com/nazmul-karim170/Free-Editor) <!-- 12-23 -->
- [**GaussianEditor: Swift and Controllable 3D Editing with Gaussian Splatting** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.14521) [![Star](https://img.shields.io/github/stars/buaacyw/GaussianEditor.svg?style=social&label=Star)](https://github.com/buaacyw/GaussianEditor) <!-- 11-23 -->

<a name="sec-8-3"></a>

### 8.3. Video Spatial Generation

<a name="sec-8-3-1"></a>

#### 8.3.1. Text-to-Video Generation

<p align="center">
  <img src="assets/figures/fig-8-13.jpg" width="60%" alt="Figure 8.13 — Three mechanisms for text-to-video generation: (a) a GAN with spatial and temporal critics, a representative rather than universal">
</p>
<p align="center"><sub><b>Figure 8.13.</b> Three mechanisms for text-to-video generation: (a) a GAN with spatial and temporal critics, a representative rather than universal design, (b) autoregressive prediction of discrete space–time tokens, with pale cells as generated context and the blue cell as the next token, and (c) diffusion with factorized spatial / temporal attention, where <i>s</i> is the sampling step and <i>t</i> is video time.</sub></p>

**2025**

- [**From Slow Bidirectional to Fast Autoregressive Video Diffusion Models** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Yin_From_Slow_Bidirectional_to_Fast_Autoregressive_Video_Diffusion_Models_CVPR_2025_paper.html) <!-- 25 -->
- [**MAGI-1: Autoregressive Video Generation at Scale** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.13211) <!-- 05-25 -->
- [**Wan: Open and Advanced Large-Scale Video Generative Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.20314) [![Star](https://img.shields.io/github/stars/Wan-Video/Wan2.1.svg?style=social&label=Star)](https://github.com/Wan-Video/Wan2.1) <!-- 03-25 -->
- [**Step-Video-T2V Technical Report: The Practice, Challenges, and Future of Video Foundation Model** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.10248) [![Star](https://img.shields.io/github/stars/stepfun-ai/Step-Video-T2V.svg?style=social&label=Star)](https://github.com/stepfun-ai/Step-Video-T2V) <!-- 02-25 -->
- [**Cosmos World Foundation Model Platform for Physical AI** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.03575) [![Star](https://img.shields.io/github/stars/nvidia-cosmos/cosmos-predict1.svg?style=social&label=Star)](https://github.com/nvidia-cosmos/cosmos-predict1) <!-- 01-25 -->

**2024**

- [**Video generation models as world simulators** ![Paper][venue-openai]](https://openai.com/index/video-generation-models-as-world-simulators/) <!-- 24 -->
- [**HunyuanVideo: A Systematic Framework For Large Video Generative Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.03603) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/HunyuanVideo) <!-- 12-24 -->
- [**Open-Sora: Democratizing Efficient Video Production for All** ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.20404) [![Star](https://img.shields.io/github/stars/hpcaitech/Open-Sora.svg?style=social&label=Star)](https://github.com/hpcaitech/Open-Sora) <!-- 12-24 -->
- [**Movie Gen: A Cast of Media Foundation Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2410.13720) [![Star](https://img.shields.io/github/stars/facebookresearch/MovieGenBench.svg?style=social&label=Star)](https://github.com/facebookresearch/MovieGenBench) <!-- 10-24 -->
- [**CogVideoX: Text-to-Video Diffusion Models with An Expert Transformer** ![Paper][venue-iclr]](https://arxiv.org/abs/2408.06072) [![Star](https://img.shields.io/github/stars/zai-org/CogVideo.svg?style=social&label=Star)](https://github.com/zai-org/CogVideo) <!-- 08-24 -->
- [**MiraData: A Large-Scale Video Dataset with Long Durations and Structured Captions** ![Paper][venue-neurips]](https://arxiv.org/abs/2407.06358) <!-- 07-24 -->
- [**Panda-70M: Captioning 70M Videos with Multiple Cross-Modality Teachers** ![Paper][venue-cvpr]](https://arxiv.org/abs/2402.19479) <!-- 02-24 -->
- [**VideoCrafter2: Overcoming Data Limitations for High-Quality Video Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.09047) [![Star](https://img.shields.io/github/stars/AILab-CVC/VideoCrafter.svg?style=social&label=Star)](https://github.com/AILab-CVC/VideoCrafter) <!-- 01-24 -->

**2023**

- [**VBench: Comprehensive Benchmark Suite for Video Generative Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.17982) [![Star](https://img.shields.io/github/stars/Vchitect/VBench.svg?style=social&label=Star)](https://github.com/Vchitect/VBench) <!-- 11-23 -->
- [**VideoCrafter1: Open Diffusion Models for High-Quality Video Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.19512) [![Star](https://img.shields.io/github/stars/AILab-CVC/VideoCrafter.svg?style=social&label=Star)](https://github.com/AILab-CVC/VideoCrafter) <!-- 10-23 -->
- [**Align Your Latents: High-Resolution Video Synthesis with Latent Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2304.08818) <!-- 04-23 -->

**2022**

- [**CogVideo: Large-scale Pretraining for Text-to-Video Generation via Transformers** ![Paper][venue-iclr]](https://arxiv.org/abs/2205.15868) [![Star](https://img.shields.io/github/stars/zai-org/CogVideo.svg?style=social&label=Star)](https://github.com/zai-org/CogVideo) <!-- 05-22 -->

<a name="sec-8-3-2"></a>

#### 8.3.2. Spatial Controlled Video Generation

<p align="center">
  <img src="assets/figures/fig-8-14.jpg" width="60%" alt="Figure 8.14 — Six spatial-control channels for video generation, (a)–(f), which can be selected or combined, and an example injection route (rig">
</p>
<p align="center"><sub><b>Figure 8.14.</b> Six spatial-control channels for video generation, (a)–(f), which can be selected or combined, and an example injection route (right) in which a trainable adapter adds residual features to a frozen video backbone.</sub></p>

**2025**

- [**ControlVideo: conditional control for one-shot text-driven video editing and beyond** ![Paper][venue-scis]](https://doi.org/10.1007/s11432-023-4184-4) <!-- 25 -->
- [**HunyuanPortrait: Implicit Condition Control for Enhanced Portrait Animation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.18860) [![Star](https://img.shields.io/github/stars/kkakkkka/HunyuanPortrait.svg?style=social&label=Star)](https://github.com/kkakkkka/HunyuanPortrait) <!-- 03-25 -->
- [**TASTE-Rob: Advancing Video Generation of Task-Oriented Hand-Object Interaction for Generalizable Robotic Manipulation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.11423) <!-- 03-25 -->
- [**Vidsketch: Hand-drawn sketch-driven video generation with diffusion control** ![Paper][venue-neural-networks]](https://arxiv.org/abs/2502.01101) [![Star](https://img.shields.io/github/stars/CSfufu/VidSketch.svg?style=social&label=Star)](https://github.com/CSfufu/VidSketch) <!-- 02-25 -->
- [**LayerAnimate: Layer-level Control for Animation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.08295) <!-- 01-25 -->

**2024**

- [**DisPose: Disentangling Pose Guidance for Controllable Human Image Animation** ![Paper][venue-iclr]](https://arxiv.org/abs/2412.09349) [![Star](https://img.shields.io/github/stars/lihxxx/DisPose.svg?style=social&label=Star)](https://github.com/lihxxx/DisPose) <!-- 12-24 -->
- [**DreamForge: Motion-Aware Autoregressive Video Generation for Multi-View Driving Scenes** ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.04003) [![Star](https://img.shields.io/github/stars/PJLab-ADG/DriveArena.svg?style=social&label=Star)](https://github.com/PJLab-ADG/DriveArena) <!-- 09-24 -->
- [**ControlNeXt: Powerful and Efficient Control for Image and Video Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.06070) [![Star](https://img.shields.io/github/stars/JIA-Lab-research/ControlNeXt.svg?style=social&label=Star)](https://github.com/JIA-Lab-research/ControlNeXt) <!-- 08-24 -->
- [**EchoMimic: Lifelike Audio-Driven Portrait Animations through Editable Landmark Conditions** ![Paper][venue-arxiv]](https://arxiv.org/abs/2407.08136) [![Star](https://img.shields.io/github/stars/antgroup/echomimic.svg?style=social&label=Star)](https://github.com/antgroup/echomimic) <!-- 07-24 -->
- [**LivePortrait: Efficient Portrait Animation with Stitching and Retargeting Control** ![Paper][venue-arxiv]](https://arxiv.org/abs/2407.03168) [![Star](https://img.shields.io/github/stars/KlingAIResearch/LivePortrait.svg?style=social&label=Star)](https://github.com/KlingAIResearch/LivePortrait) <!-- 07-24 -->
- [**Ctrl-V: Higher Fidelity Video Generation with Bounding-Box Controlled Object Motion** ![Paper][venue-tmlr]](https://arxiv.org/abs/2406.05630) [![Star](https://img.shields.io/github/stars/oooolga/Ctrl-V.svg?style=social&label=Star)](https://github.com/oooolga/Ctrl-V) <!-- 06-24 -->
- [**Champ: Controllable and Consistent Human Image Animation with 3D Parametric Guidance** ![Paper][venue-eccv]](https://arxiv.org/abs/2403.14781) [![Star](https://img.shields.io/github/stars/fudan-generative-vision/champ.svg?style=social&label=Star)](https://github.com/fudan-generative-vision/champ) <!-- 03-24 -->

**2023**

- [**MagicPose: Realistic Human Poses and Facial Expressions Retargeting with Identity-aware Diffusion** ![Paper][venue-icml]](https://arxiv.org/abs/2311.12052) [![Star](https://img.shields.io/github/stars/Boese0601/MagicDance.svg?style=social&label=Star)](https://github.com/Boese0601/MagicDance) <!-- 11-23 -->
- [**DynamiCrafter: Animating Open-Domain Images with Video Diffusion Priors** ![Paper][venue-eccv]](https://arxiv.org/abs/2310.12190) [![Star](https://img.shields.io/github/stars/Doubiiu/DynamiCrafter.svg?style=social&label=Star)](https://github.com/Doubiiu/DynamiCrafter) <!-- 10-23 -->
- [**HumanSD: A Native Skeleton-Guided Diffusion Model for Human Image Generation** ![Paper][venue-iccv]](https://arxiv.org/abs/2304.04269) [![Star](https://img.shields.io/github/stars/IDEA-Research/HumanSD.svg?style=social&label=Star)](https://github.com/IDEA-Research/HumanSD) <!-- 04-23 -->
- [**Human-Art: A Versatile Human-Centric Dataset Bridging Natural and Artificial Scenes** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.02760) [![Star](https://img.shields.io/github/stars/IDEA-Research/HumanArt.svg?style=social&label=Star)](https://github.com/IDEA-Research/HumanArt) <!-- 03-23 -->
- [**Adding Conditional Control to Text-to-Image Diffusion Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2302.05543) [![Star](https://img.shields.io/github/stars/lllyasviel/ControlNet.svg?style=social&label=Star)](https://github.com/lllyasviel/ControlNet) <!-- 02-23 -->

**2020**

- [**First Order Motion Model for Image Animation** ![Paper][venue-neurips]](https://arxiv.org/abs/2003.00196) [![Star](https://img.shields.io/github/stars/AliaksandrSiarohin/first-order-model.svg?style=social&label=Star)](https://github.com/AliaksandrSiarohin/first-order-model) <!-- 02-20 -->

<a name="sec-8-3-3"></a>

#### 8.3.3. Temporal Controlled Video Generation

<p align="center">
  <img src="assets/figures/fig-8-15.jpg" width="60%" alt="Figure 8.15 — Four temporal-control channels for video generation, (a)–(d), and two alternative ways of applying them (right): warping noise or ">
</p>
<p align="center"><sub><b>Figure 8.15.</b> Four temporal-control channels for video generation, (a)–(d), and two alternative ways of applying them (right): warping noise or latents, and encoding the signal as conditioning features.</sub></p>

**2025**

- [**CameraCtrl II: Dynamic Scene Exploration via Camera-Controlled Video Diffusion Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.10592) <!-- 03-25 -->
- [**MagicMotion: Controllable Video Generation with Dense-to-Sparse Trajectory Guidance** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.16421) [![Star](https://img.shields.io/github/stars/quanhaol/MagicMotion.svg?style=social&label=Star)](https://github.com/quanhaol/MagicMotion) <!-- 03-25 -->
- [**Recammaster: Camera-Controlled Generative Rendering From a Single Video** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.11647) [![Star](https://img.shields.io/github/stars/KlingAIResearch/ReCamMaster.svg?style=social&label=Star)](https://github.com/KlingAIResearch/ReCamMaster) <!-- 03-25 -->
- [**TrajectoryCrafter: Redirecting Camera Trajectory for Monocular Videos via Diffusion Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.05638) <!-- 03-25 -->
- [**MotionMatcher: Motion Customization of Text-to-Video Diffusion Models via Motion Feature Matching** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.13234) <!-- 02-25 -->
- [**CineMaster: A 3D-Aware and Controllable Framework for Cinematic Text-to-Video Generation** ![Paper][venue-siggraph]](https://arxiv.org/abs/2502.08639) <!-- 02-25 -->
- [**Motionagent: Fine-Grained Controllable Video Generation via Motion Field Agent** ![Paper][venue-iccv]](https://arxiv.org/abs/2502.03207) <!-- 02-25 -->
- [**MotionCanvas: Cinematic Shot Design with Controllable Image-to-Video Generation** ![Paper][venue-siggraph]](https://arxiv.org/abs/2502.04299) <!-- 02-25 -->
- [**Diffusion as Shader: 3D-aware Video Diffusion for Versatile Video Generation Control** ![Paper][venue-siggraph]](https://arxiv.org/abs/2501.03847) [![Star](https://img.shields.io/github/stars/IGL-HKUST/DiffusionAsShader.svg?style=social&label=Star)](https://github.com/IGL-HKUST/DiffusionAsShader) <!-- 01-25 -->
- [**Go-with-the-Flow: Motion-Controllable Video Diffusion Models Using Real-Time Warped Noise** ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.08331) [![Star](https://img.shields.io/github/stars/Eyeline-Labs/Go-with-the-Flow.svg?style=social&label=Star)](https://github.com/Eyeline-Labs/Go-with-the-Flow) <!-- 01-25 -->
- [**GS-DiT: Advancing Video Generation with Pseudo 4D Gaussian Fields through Efficient Dense 3D Point Tracking** ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.02690) <!-- 01-25 -->

**2024**

- [**Tora: Trajectory-oriented Diffusion Transformer for Video Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2407.21705) [![Star](https://img.shields.io/github/stars/alibaba/Tora.svg?style=social&label=Star)](https://github.com/alibaba/Tora) <!-- 07-24 -->
- [**MOFA-Video: Controllable Image Animation via Generative Motion Field Adaptions in Frozen Image-to-Video Diffusion Model** ![Paper][venue-eccv]](https://arxiv.org/abs/2405.20222) [![Star](https://img.shields.io/github/stars/MyNiuuu/MOFA-Video.svg?style=social&label=Star)](https://github.com/MyNiuuu/MOFA-Video) <!-- 05-24 -->
- [**CameraCtrl: Enabling Camera Control for Text-to-Video Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2404.02101) [![Star](https://img.shields.io/github/stars/hehao13/CameraCtrl.svg?style=social&label=Star)](https://github.com/hehao13/CameraCtrl) <!-- 04-24 -->

**2023**

- [**VMC: Video Motion Customization Using Temporal Attention Adaption for Text-to-Video Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.00845) [![Star](https://img.shields.io/github/stars/HyeonHo99/Video-Motion-Customization.svg?style=social&label=Star)](https://github.com/HyeonHo99/Video-Motion-Customization) <!-- 12-23 -->
- [**MotionDirector: Motion Customization of Text-to-Video Diffusion Models** ![Paper][venue-eccv]](https://arxiv.org/abs/2310.08465) [![Star](https://img.shields.io/github/stars/showlab/MotionDirector.svg?style=social&label=Star)](https://github.com/showlab/MotionDirector) <!-- 10-23 -->

**2020**

- [**RAFT: Recurrent All-Pairs Field Transforms for Optical Flow** ![Paper][venue-eccv]](https://arxiv.org/abs/2003.12039) [![Star](https://img.shields.io/github/stars/princeton-vl/RAFT.svg?style=social&label=Star)](https://github.com/princeton-vl/RAFT) <!-- 03-20 -->

<a name="sec-8-3-4"></a>

#### 8.3.4. Other Controlled Video Generation

<p align="center">
  <img src="assets/figures/fig-8-16.jpg" width="60%" alt="Figure 8.16 — Further control modalities for video generation, (a)–(e), each with its own encoder &lt;i&gt;E&lt;/i&gt;&lt;sub&gt;&lt;i&gt;k&lt;/i&gt;&lt;/sub&gt; implementing κ&lt;sub">
</p>
<p align="center"><sub><b>Figure 8.16.</b> Further control modalities for video generation, (a)–(e), each with its own encoder <i>E</i><sub><i>k</i></sub> implementing κ<sub><i>k</i></sub>, and (f) alternative ways of fusing <i>K</i> ≥ 1 encoded conditions.</sub></p>

**2025**

- [**Frame Guidance: Training-Free Guidance for Frame-Level Control in Video Diffusion Models** ![Paper][venue-iclr]](https://arxiv.org/abs/2506.07177) [![Star](https://img.shields.io/github/stars/agwmon/frame-guidance.svg?style=social&label=Star)](https://github.com/agwmon/frame-guidance) <!-- 06-25 -->
- [**OmniVDiff: Omni Controllable Video Diffusion for Generation and Understanding** ![Paper][venue-aaai]](https://arxiv.org/abs/2504.10825) <!-- 04-25 -->
- [**FullDiT: Multi-Task Video Generative Foundation Model with Full Attention** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.19907) <!-- 03-25 -->
- [**MagicInfinite: Generating Infinite Talking Videos with Your Words and Voice** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.05978) <!-- 03-25 -->
- [**Cafe-Talk: Generating 3D Talking Face Animation with Multimodal Coarse- and Fine-grained Control** ![Paper][venue-iclr]](https://arxiv.org/abs/2503.14517) <!-- 03-25 -->
- [**SayAnything: Audio-Driven Lip Synchronization with Conditional Video Diffusion** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.11515) <!-- 02-25 -->
- [**OmniHuman-1: Rethinking the Scaling-Up of One-Stage Conditioned Human Animation Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2502.01061) <!-- 02-25 -->

**2024**

- [**MuseTalk: Real-Time High-Fidelity Video Dubbing via Spatio-Temporal Sampling** ![Paper][venue-arxiv]](https://arxiv.org/abs/2410.10122) [![Star](https://img.shields.io/github/stars/TMElyralab/MuseTalk.svg?style=social&label=Star)](https://github.com/TMElyralab/MuseTalk) <!-- 10-24 -->
- [**UniVST: A Unified Framework for Training-Free Localized Video Style Transfer** ![Paper][venue-tpami]](https://arxiv.org/abs/2410.20084) [![Star](https://img.shields.io/github/stars/QuanjianSong/UniVST.svg?style=social&label=Star)](https://github.com/QuanjianSong/UniVST) <!-- 10-24 -->
- [**MegActor: Harness the Power of Raw Video for Vivid Portrait Animation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2405.20851) [![Star](https://img.shields.io/github/stars/megvii-research/megactor.svg?style=social&label=Star)](https://github.com/megvii-research/megactor) <!-- 05-24 -->
- [**MotionCraft: Physics-Based Zero-Shot Video Generation** ![Paper][venue-neurips]](https://arxiv.org/abs/2405.13557) [![Star](https://img.shields.io/github/stars/mezzelfo/MotionCraft.svg?style=social&label=Star)](https://github.com/mezzelfo/MotionCraft) <!-- 05-24 -->
- [**AniPortrait: Audio-Driven Synthesis of Photorealistic Portrait Animation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2403.17694) [![Star](https://img.shields.io/github/stars/Zejun-Yang/AniPortrait.svg?style=social&label=Star)](https://github.com/Zejun-Yang/AniPortrait) <!-- 03-24 -->
- [**Audio-Synchronized Visual Animation** ![Paper][venue-eccv]](https://arxiv.org/abs/2403.05659) [![Star](https://img.shields.io/github/stars/lzhangbj/ASVA.svg?style=social&label=Star)](https://github.com/lzhangbj/ASVA) <!-- 03-24 -->
- [**Fresco: Spatial-Temporal Correspondence for Zero-Shot Video Translation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.12962) [![Star](https://img.shields.io/github/stars/williamyang1991/FRESCO.svg?style=social&label=Star)](https://github.com/williamyang1991/FRESCO) <!-- 03-24 -->

**2023**

- [**DreamTalk: When Emotional Talking Head Generation Meets Diffusion Probabilistic Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2312.09767) [![Star](https://img.shields.io/github/stars/ali-vilab/dreamtalk.svg?style=social&label=Star)](https://github.com/ali-vilab/dreamtalk) <!-- 12-23 -->
- [**StyleCrafter: Enhancing Stylized Text-to-Video Generation with Style Adapter** ![Paper][venue-siggraph-asia]](https://arxiv.org/abs/2312.00330) [![Star](https://img.shields.io/github/stars/GongyeLiu/StyleCrafter.svg?style=social&label=Star)](https://github.com/GongyeLiu/StyleCrafter) <!-- 12-23 -->

<a name="sec-8-3-5"></a>

#### 8.3.5. Video Editing

<p align="center">
  <img src="assets/figures/fig-8-17.jpg" width="60%" alt="Figure 8.17 — Five overlapping video-editing paradigms, (a)–(e), applied to one task (top): restyling a driving clip while preserving its layout">
</p>
<p align="center"><sub><b>Figure 8.17.</b> Five overlapping video-editing paradigms, (a)–(e), applied to one task (top): restyling a driving clip while preserving its layout and motion.</sub></p>

**2025**

- [**IVEBench: Modern Benchmark Suite for Instruction-Guided Video Editing Assessment** ![Paper][venue-iclr]](https://arxiv.org/abs/2510.11647) [![Star](https://img.shields.io/github/stars/RyanChenYN/IVEBench.svg?style=social&label=Star)](https://github.com/RyanChenYN/IVEBench) <!-- 10-25 -->
- [**EditVerse: Unifying Image and Video Editing and Generation with In-Context Learning** ![Paper][venue-iclr]](https://arxiv.org/abs/2509.20360) <!-- 09-25 -->
- [**UNIC: Unified In-Context Video Editing** ![Paper][venue-iclr]](https://arxiv.org/abs/2506.04216) <!-- 06-25 -->
- [**FiVE-Bench: A Fine-Grained Video Editing Benchmark for Evaluating Emerging Diffusion and Rectified Flow Models** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.13684) <!-- 03-25 -->
- [**VideoPainter: Any-length Video Inpainting and Editing with Plug-and-Play Context Control** ![Paper][venue-siggraph]](https://arxiv.org/abs/2503.05639) [![Star](https://img.shields.io/github/stars/TencentARC/VideoPainter.svg?style=social&label=Star)](https://github.com/TencentARC/VideoPainter) <!-- 03-25 -->

**2024**

- [**AnyV2V: A Tuning-Free Framework For Any Video-to-Video Editing Tasks** ![Paper][venue-tmlr]](https://arxiv.org/abs/2403.14468) [![Star](https://img.shields.io/github/stars/TIGER-AI-Lab/AnyV2V.svg?style=social&label=Star)](https://github.com/TIGER-AI-Lab/AnyV2V) <!-- 03-24 -->

**2023**

- [**Direct Inversion: Boosting Diffusion-based Editing with 3 Lines of Code** ![Paper][venue-iclr]](https://arxiv.org/abs/2310.01506) [![Star](https://img.shields.io/github/stars/cure-lab/PnPInversion.svg?style=social&label=Star)](https://github.com/cure-lab/PnPInversion) <!-- 10-23 -->
- [**FateZero: Fusing Attentions for Zero-shot Text-based Video Editing** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09535) [![Star](https://img.shields.io/github/stars/ChenyangQiQi/FateZero.svg?style=social&label=Star)](https://github.com/ChenyangQiQi/FateZero) <!-- 03-23 -->
- [**Text2Video-Zero: Text-to-Image Diffusion Models are Zero-Shot Video Generators** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.13439) [![Star](https://img.shields.io/github/stars/Picsart-AI-Research/Text2Video-Zero.svg?style=social&label=Star)](https://github.com/Picsart-AI-Research/Text2Video-Zero) <!-- 03-23 -->

<a name="sec-8-4"></a>

### 8.4. Motion Generation

<a name="sec-8-4-1"></a>

#### 8.4.1. Human Motion Generation

<p align="center">
  <img src="assets/figures/fig-8-19.jpg" width="60%" alt="Figure 8.19 — Two-axis organization of human motion generation: the conditioning modality (left), encoded by κ, and the learning paradigm (right">
</p>
<p align="center"><sub><b>Figure 8.19.</b> Two-axis organization of human motion generation: the conditioning modality (left), encoded by κ, and the learning paradigm (right), either a regressor that returns one estimate or a generative model that returns alternative samples, shown with diffusion.</sub></p>

**2023**

- [**MoMask: Generative Masked Modeling of 3D Human Motions** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.00063) [![Star](https://img.shields.io/github/stars/EricGuo5513/momask-codes.svg?style=social&label=Star)](https://github.com/EricGuo5513/momask-codes) <!-- 11-23 -->
- [**QPGesture: Quantization-Based and Phase-Guided Motion Matching for Natural Speech-Driven Gesture Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2305.11094) [![Star](https://img.shields.io/github/stars/YoungSeng/QPGesture.svg?style=social&label=Star)](https://github.com/YoungSeng/QPGesture) <!-- 05-23 -->
- [**CIRCLE: Capture In Rich Contextual Environments** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.17912) [![Star](https://img.shields.io/github/stars/Stanford-TML/circle_dataset.svg?style=social&label=Star)](https://github.com/Stanford-TML/circle_dataset) <!-- 03-23 -->
- [**GestureDiffuCLIP: Gesture Diffusion Model with CLIP Latents** ![Paper][venue-tog]](https://arxiv.org/abs/2303.14613) <!-- 03-23 -->
- [**Music-Driven Group Choreography** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.12337) [![Star](https://img.shields.io/github/stars/aioz-ai/AIOZ-GDANCE.svg?style=social&label=Star)](https://github.com/aioz-ai/AIOZ-GDANCE) <!-- 03-23 -->
- [**Taming Diffusion Models for Audio-Driven Co-Speech Gesture Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.09119) [![Star](https://img.shields.io/github/stars/Advocate99/DiffGesture.svg?style=social&label=Star)](https://github.com/Advocate99/DiffGesture) <!-- 03-23 -->
- [**T2M-GPT: Generating Human Motion from Textual Descriptions with Discrete Representations** ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.06052) [![Star](https://img.shields.io/github/stars/Mael-zys/T2M-GPT.svg?style=social&label=Star)](https://github.com/Mael-zys/T2M-GPT) <!-- 01-23 -->

**2022**

- [**Generating Diverse and Natural 3D Human Motions from Text** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52688.2022.00509) [![Star](https://img.shields.io/github/stars/EricGuo5513/text-to-motion.svg?style=social&label=Star)](https://github.com/EricGuo5513/text-to-motion) <!-- 22 -->
- [**You Never Stop Dancing: Non-freezing Dance Generation via Bank-constrained Manifold Projection** ![Paper][venue-neurips]](https://papers.nips.cc/paper_files/paper/2022/hash/40bfe6177e8aed33c982264cf9e6e62c-Abstract-Conference.html) <!-- 22 -->
- [**Executing your Commands via Motion Diffusion in Latent Space** ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.04048) [![Star](https://img.shields.io/github/stars/ChenFengYe/motion-latent-diffusion.svg?style=social&label=Star)](https://github.com/ChenFengYe/motion-latent-diffusion) <!-- 12-22 -->
- [**Generating Holistic 3D Human Motion from Speech** ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.04420) [![Star](https://img.shields.io/github/stars/yhw-yhw/TalkSHOW.svg?style=social&label=Star)](https://github.com/yhw-yhw/TalkSHOW) <!-- 12-22 -->
- [**EDGE: Editable Dance Generation From Music** ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.10658) [![Star](https://img.shields.io/github/stars/Stanford-TML/EDGE.svg?style=social&label=Star)](https://github.com/Stanford-TML/EDGE) <!-- 11-22 -->
- [**HUMANISE: Language-conditioned Human Motion Generation in 3D Scenes** ![Paper][venue-neurips]](https://arxiv.org/abs/2210.09729) [![Star](https://img.shields.io/github/stars/Silverster98/HUMANISE.svg?style=social&label=Star)](https://github.com/Silverster98/HUMANISE) <!-- 10-22 -->
- [**FLAME: Free-Form Language-Based Motion Synthesis & Editing** ![Paper][venue-aaai]](https://arxiv.org/abs/2209.00349) [![Star](https://img.shields.io/github/stars/kakaobrain/flame.svg?style=social&label=Star)](https://github.com/kakaobrain/flame) <!-- 09-22 -->
- [**Human Motion Diffusion Model** ![Paper][venue-iclr]](https://arxiv.org/abs/2209.14916) [![Star](https://img.shields.io/github/stars/GuyTevet/motion-diffusion-model.svg?style=social&label=Star)](https://github.com/GuyTevet/motion-diffusion-model) <!-- 09-22 -->
- [**Towards Diverse and Natural Scene-aware 3D Human Motion Synthesis** ![Paper][venue-cvpr]](https://arxiv.org/abs/2205.13001) <!-- 05-22 -->
- [**BEAT: A Large-Scale Semantic and Emotional Multi-modal Dataset for Conversational Gestures Synthesis** ![Paper][venue-eccv]](https://arxiv.org/abs/2203.05297) <!-- 03-22 -->
- [**MotionCLIP: Exposing Human Motion Generation to CLIP Space** ![Paper][venue-eccv]](https://arxiv.org/abs/2203.08063) [![Star](https://img.shields.io/github/stars/GuyTevet/MotionCLIP.svg?style=social&label=Star)](https://github.com/GuyTevet/MotionCLIP) <!-- 03-22 -->

**2021**

- [**AI Choreographer: Music Conditioned 3D Dance Generation with AIST++** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV48922.2021.01315) <!-- 21 -->
- [**GOAL: Generating 4D Whole-Body Motion for Hand-Object Grasping** ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.11454) [![Star](https://img.shields.io/github/stars/otaheri/GOAL.svg?style=social&label=Star)](https://github.com/otaheri/GOAL) <!-- 12-21 -->
- [**SAGA: Stochastic Whole-Body Grasping with Contact** ![Paper][venue-eccv]](https://arxiv.org/abs/2112.10103) <!-- 12-21 -->
- [**Stochastic Scene-Aware Motion Prediction** ![Paper][venue-iccv]](https://arxiv.org/abs/2108.08284) <!-- 08-21 -->
- [**BABEL: Bodies, Action and Behavior With English Labels** ![Paper][venue-cvpr]](https://arxiv.org/abs/2106.09696) [![Star](https://img.shields.io/github/stars/abhinanda-punnakkal/BABEL.svg?style=social&label=Star)](https://github.com/abhinanda-punnakkal/BABEL) <!-- 06-21 -->

**2020**

- [**Action2Motion: Conditioned Generation of 3D Human Motions** ![Paper][venue-acmmm]](https://arxiv.org/abs/2007.15240) [![Star](https://img.shields.io/github/stars/EricGuo5513/action-to-motion.svg?style=social&label=Star)](https://github.com/EricGuo5513/action-to-motion) <!-- 07-20 -->
- [**Long-Term Human Motion Prediction with Scene Context** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.03672) [![Star](https://img.shields.io/github/stars/ZheC/GTA-IM-Dataset.svg?style=social&label=Star)](https://github.com/ZheC/GTA-IM-Dataset) <!-- 07-20 -->
- [**Structure-Aware Human-Action Generation** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.01971) [![Star](https://img.shields.io/github/stars/PingYu-iris/SA-GCN.svg?style=social&label=Star)](https://github.com/PingYu-iris/SA-GCN) <!-- 07-20 -->
- [**Style Transfer for Co-speech Gesture Animation: A Multi-speaker Conditional-Mixture Approach** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.12553) [![Star](https://img.shields.io/github/stars/chahuja/mix-stage.svg?style=social&label=Star)](https://github.com/chahuja/mix-stage) <!-- 07-20 -->

**Before 2020**

- [**Learning Individual Styles of Conversational Gesture** ![Paper][venue-cvpr]](https://arxiv.org/abs/1906.04160) [![Star](https://img.shields.io/github/stars/amirbar/speech2gesture.svg?style=social&label=Star)](https://github.com/amirbar/speech2gesture) <!-- 06-19 -->

<a name="sec-8-4-2"></a>

#### 8.4.2. Animal Motion Generation

<p align="center">
  <img src="assets/figures/fig-8-20.jpg" width="60%" alt="Figure 8.20 — Abstract cross-species motion generation: human and animal corpora support a shared representation, species-dependent modulation a">
</p>
<p align="center"><sub><b>Figure 8.20.</b> Abstract cross-species motion generation: human and animal corpora support a shared representation, species-dependent modulation adapts features, and an action-conditioned sampler produces motion for the selected skeleton.</sub></p>

**2025**

- [**AniMo: Species-Aware Model for Text-Driven Animal Motion Generation** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_AniMo_Species-Aware_Model_for_Text-Driven_Animal_Motion_Generation_CVPR_2025_paper.html) <!-- 25 -->
- [**X-MoGen: Unified Motion Generation Across Humans and Animals** ![Paper][venue-aaai]](https://arxiv.org/abs/2508.05162) <!-- 08-25 -->

**2024**

- [**Benchmarking Monocular 3D Dog Pose Estimation Using In-The-Wild Motion Capture Data** ![Paper][venue-arxiv]](https://arxiv.org/abs/2406.14412) <!-- 06-24 -->
- [**Motion Avatar: Generate Human and Animal Avatars with Arbitrary Motion** ![Paper][venue-bmvc]](https://arxiv.org/abs/2405.11286) [![Star](https://img.shields.io/github/stars/steve-zeyu-zhang/MotionAvatar.svg?style=social&label=Star)](https://github.com/steve-zeyu-zhang/MotionAvatar) <!-- 05-24 -->

**2023**

- [**OmniMotionGPT: Animal Motion Generation with Limited Data** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.18303) <!-- 11-23 -->
- [**Single Motion Diffusion** ![Paper][venue-iclr]](https://arxiv.org/abs/2302.05905) [![Star](https://img.shields.io/github/stars/SinMDM/SinMDM.svg?style=social&label=Star)](https://github.com/SinMDM/SinMDM) <!-- 02-23 -->

**2021**

- [**4DComplete: Non-Rigid Motion Estimation Beyond the Observable Surface** ![Paper][venue-iccv]](https://arxiv.org/abs/2105.01905) [![Star](https://img.shields.io/github/stars/rabbityl/DeformingThings4D.svg?style=social&label=Star)](https://github.com/rabbityl/DeformingThings4D) <!-- 05-21 -->

**2020**

- [**RGBD-Dog: Predicting Canine Pose from RGBD Sensors** ![Paper][venue-cvpr]](https://arxiv.org/abs/2004.07788) [![Star](https://img.shields.io/github/stars/CAMERA-Bath/RGBD-Dog.svg?style=social&label=Star)](https://github.com/CAMERA-Bath/RGBD-Dog) <!-- 04-20 -->

<a name="sec-8-4-3"></a>

#### 8.4.3. Vehicle Motion Planning

<p align="center">
  <img src="assets/figures/fig-8-21.jpg" width="72%" alt="Figure 8.21 — Vehicle motion planning as conditional trajectory generation: a vectorized encoder represents map polylines and agent interactions">
</p>
<p align="center"><sub><b>Figure 8.21.</b> Vehicle motion planning as conditional trajectory generation: a vectorized encoder represents map polylines and agent interactions, and a multimodal decoder generates candidate futures.</sub></p>

**2023**

- [**MotionDiffuser: Controllable Multi-Agent Motion Prediction Using Diffusion** ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.03083) <!-- 06-23 -->

**2022**

- [**Trajectory Prediction for Autonomous Driving Using Spatial-Temporal Graph Attention Transformer** ![Paper][venue-t--its]](https://doi.org/10.1109/TITS.2022.3164450) <!-- 22 -->
- [**Wayformer: Motion Forecasting via Simple & Efficient Attention Networks** ![Paper][venue-icra]](https://arxiv.org/abs/2207.05844) <!-- 07-22 -->

**2021**

- [**DenseTNT: End-to-end Trajectory Prediction from Dense Goal Sets** ![Paper][venue-iccv]](https://arxiv.org/abs/2108.09640) <!-- 08-21 -->

**2020**

- [**Trajectron++: Dynamically-Feasible Trajectory Forecasting with Heterogeneous Data** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58523-5_40) [![Star](https://img.shields.io/github/stars/StanfordASL/Trajectron-plus-plus.svg?style=social&label=Star)](https://github.com/StanfordASL/Trajectron-plus-plus) <!-- 20 -->
- [**Learning Lane Graph Representations for Motion Forecasting** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.13732) [![Star](https://img.shields.io/github/stars/uber-research/LaneGCN.svg?style=social&label=Star)](https://github.com/uber-research/LaneGCN) <!-- 07-20 -->

**Before 2020**

- [**Argoverse: 3D Tracking and Forecasting With Rich Maps** ![Paper][venue-cvpr]](https://arxiv.org/abs/1911.02620) [![Star](https://img.shields.io/github/stars/argoverse/argoverse-api.svg?style=social&label=Star)](https://github.com/argoverse/argoverse-api) <!-- 11-19 -->
- [**Social GAN: Socially Acceptable Trajectories With Generative Adversarial Networks** ![Paper][venue-cvpr]](https://arxiv.org/abs/1803.10892) [![Star](https://img.shields.io/github/stars/agrimgupta92/sgan.svg?style=social&label=Star)](https://github.com/agrimgupta92/sgan) <!-- 03-18 -->

<a name="sec-8-4-4"></a>

#### 8.4.4. Motion Editing

<p align="center">
  <img src="assets/figures/fig-8-22.jpg" width="60%" alt="Figure 8.22 — Four motion-editing mechanisms: (a) reinsert known states while infilling missing frames, (b) guide denoising with root-path or jo">
</p>
<p align="center"><sub><b>Figure 8.22.</b> Four motion-editing mechanisms: (a) reinsert known states while infilling missing frames, (b) guide denoising with root-path or joint targets, (c) optimize initial noise through a fixed decoder using an edit loss, and (d) edit source motion from text, using a learned editor or iterative primitive edits.</sub></p>

**2024**

- [**MotionFix: Text-Driven 3D Human Motion Editing** ![Paper][venue-siggraph-asia]](https://arxiv.org/abs/2408.00712) <!-- 08-24 -->
- [**Flexible Motion In-betweening with Diffusion Models** ![Paper][venue-siggraph]](https://arxiv.org/abs/2405.11126) <!-- 05-24 -->

**2023**

- [**Guided Motion Diffusion for Controllable Human Motion Synthesis** ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51070.2023.00205) <!-- 23 -->
- [**Iterative Motion Editing with Natural Language** ![Paper][venue-siggraph]](https://arxiv.org/abs/2312.11538) <!-- 12-23 -->
- [**Optimizing Diffusion Noise Can Serve As Universal Motion Priors** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.11994) <!-- 12-23 -->
- [**OmniControl: Control Any Joint at Any Time for Human Motion Generation** ![Paper][venue-iclr]](https://arxiv.org/abs/2310.08580) [![Star](https://img.shields.io/github/stars/neu-3dvi/OmniControl.svg?style=social&label=Star)](https://github.com/neu-3dvi/OmniControl) <!-- 10-23 -->
- [**Human Motion Diffusion as a Generative Prior** ![Paper][venue-iclr]](https://arxiv.org/abs/2303.01418) [![Star](https://img.shields.io/github/stars/priorMDM/priorMDM.svg?style=social&label=Star)](https://github.com/priorMDM/priorMDM) <!-- 03-23 -->

**2021**

- [**Robust motion in-betweening** ![Paper][venue-tog]](https://arxiv.org/abs/2102.04942) [![Star](https://img.shields.io/github/stars/ubisoft/ubisoft-laforge-animation-dataset.svg?style=social&label=Star)](https://github.com/ubisoft/ubisoft-laforge-animation-dataset) <!-- 02-21 -->

<a name="sec-8-5"></a>

### 8.5. 4D Spatial Generation

<p align="center">
  <img src="assets/figures/fig-8-23.jpg" width="60%" alt="Figure 8.23 — 4D spatial generation by conditioning input, (a)–(e), with two representative strategies: (i) score distillation from a frozen dif">
</p>
<p align="center"><sub><b>Figure 8.23.</b> 4D spatial generation by conditioning input, (a)–(e), with two representative strategies: (i) score distillation from a frozen diffusion prior (dashed: SDS feedback), and (ii) generating video or multiview targets, then reconstructing a dynamic 3D asset.</sub></p>

**2025**

- [**Moving Light Adaptive Colonoscopy Reconstruction via Illumination-Attenuation-Aware 3D Gaussian Splatting** ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.18739) [![Star](https://img.shields.io/github/stars/haowang020110/ColIAGS.svg?style=social&label=Star)](https://github.com/haowang020110/ColIAGS) <!-- 10-25 -->

**2024**

- [**3D-Consistent Human Avatars with Sparse Inputs via Gaussian Splatting and Contrastive Learning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.09663) <!-- 08-24 -->
- [**Topology-aware Human Avatars with Semantically-guided Gaussian Splatting** ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.09665) <!-- 08-24 -->

**2023**

- [**Vid2Avatar: 3D Avatar Reconstruction from Videos in the Wild via Self-supervised Scene Decomposition** ![Paper][venue-cvpr]](https://arxiv.org/abs/2302.11566) [![Star](https://img.shields.io/github/stars/MoyGcc/vid2avatar.svg?style=social&label=Star)](https://github.com/MoyGcc/vid2avatar) <!-- 02-23 -->

<a name="sec-8-5-1"></a>

#### 8.5.1. Text-to-4D Generation

**2025**

- [**TextMesh4D: Zero-shot Text-to-4D Mesh Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.24121) <!-- 06-25 -->

**2024**

- [**Efficient Physics Simulation for 3D Scenes via MLLM-Guided Gaussian Splatting** ![Paper][venue-iccv]](https://arxiv.org/abs/2411.12789) <!-- 11-24 -->
- [**AvatarGO: Zero-shot 4D Human-Object Interaction Generation and Animation** ![Paper][venue-iclr]](https://arxiv.org/abs/2410.07164) <!-- 10-24 -->
- [**CT4D: Consistent Text-to-4D Generation with Animatable Meshes** ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.08342) <!-- 08-24 -->
- [**Comp4D: LLM-Guided Compositional 4D Scene Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2403.16993) <!-- 03-24 -->

**2023**

- [**Align Your Gaussians: Text-to-4D with Dynamic 3D Gaussians and Composed Diffusion Models** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.13763) <!-- 12-23 -->
- [**4D-fy: Text-to-4D Generation Using Hybrid Score Distillation Sampling** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.17984) [![Star](https://img.shields.io/github/stars/sherwinbahmani/4dfy.svg?style=social&label=Star)](https://github.com/sherwinbahmani/4dfy) <!-- 11-23 -->
- [**A Unified Approach for Text-and Image-Guided 4D Scene Generation** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.16854) <!-- 11-23 -->
- [**Deformable 3D Gaussians for High-Fidelity Monocular Dynamic Scene Reconstruction** ![Paper][venue-cvpr]](https://arxiv.org/abs/2309.13101) [![Star](https://img.shields.io/github/stars/ingra14m/Deformable-3D-Gaussians.svg?style=social&label=Star)](https://github.com/ingra14m/Deformable-3D-Gaussians) <!-- 09-23 -->
- [**Text-To-4D Dynamic Scene Generation** ![Paper][venue-icml]](https://arxiv.org/abs/2301.11280) <!-- 01-23 -->

**2022**

- [**AvatarCLIP: zero-shot text-driven generation and animation of 3D avatars** ![Paper][venue-tog]](https://arxiv.org/abs/2205.08535) [![Star](https://img.shields.io/github/stars/hongfz16/AvatarCLIP.svg?style=social&label=Star)](https://github.com/hongfz16/AvatarCLIP) <!-- 05-22 -->

<a name="sec-8-5-2"></a>

#### 8.5.2. Image-to-4D Generation

**2025**

- [**Free4D: Tuning-Free 4D Scene Generation with Spatial-Temporal Consistency** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.20785) [![Star](https://img.shields.io/github/stars/TQTQliu/Free4D.svg?style=social&label=Star)](https://github.com/TQTQliu/Free4D) <!-- 03-25 -->

**2024**

- [**360-degree Human Video Generation with 4D Diffusion Transformer** ![Paper][venue-tog]](https://doi.org/10.1145/3687980) <!-- 24 -->
- [**GenXD: Generating Any 3D and 4D Scenes** ![Paper][venue-iclr]](https://arxiv.org/abs/2411.02319) <!-- 11-24 -->
- [**Disco4D: Disentangled 4D Human Generation and Animation from a Single Image** ![Paper][venue-cvpr]](https://arxiv.org/abs/2409.17280) <!-- 09-24 -->
- [**EG4D: Explicit Generation of 4D Object without Score Distillation** ![Paper][venue-iclr]](https://arxiv.org/abs/2405.18132) [![Star](https://img.shields.io/github/stars/jasongzy/EG4D.svg?style=social&label=Star)](https://github.com/jasongzy/EG4D) <!-- 05-24 -->
- [**Diffusion2: Dynamic 3D Content Generation via Score Composition of Video and Multi-view Diffusion Models** ![Paper][venue-iclr]](https://arxiv.org/abs/2404.02148) [![Star](https://img.shields.io/github/stars/LogosIntelligenceLab/diffusion-square.svg?style=social&label=Star)](https://github.com/LogosIntelligenceLab/diffusion-square) <!-- 04-24 -->

**2023**

- [**DreamGaussian4D: Generative 4D Gaussian Splatting** ![Paper][venue-arxiv]](https://arxiv.org/abs/2312.17142) [![Star](https://img.shields.io/github/stars/jiawei-ren/dreamgaussian4d.svg?style=social&label=Star)](https://github.com/jiawei-ren/dreamgaussian4d) <!-- 12-23 -->
- [**Animate124: Animating One Image to 4D Dynamic Scene** ![Paper][venue-arxiv]](https://arxiv.org/abs/2311.14603) <!-- 11-23 -->

<a name="sec-8-5-3"></a>

#### 8.5.3. Video-to-4D Generation

**2025**

- [**V2M4: 4D Mesh Animation Reconstruction from a Single Monocular Video** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.09631) [![Star](https://img.shields.io/github/stars/WindVChen/V2M4.svg?style=social&label=Star)](https://github.com/WindVChen/V2M4) <!-- 03-25 -->

**2024**

- [**DreamMesh4D: Video-to-4D Generation with Sparse-Controlled Gaussian-Mesh Hybrid Representation** ![Paper][venue-neurips]](https://arxiv.org/abs/2410.06756) <!-- 10-24 -->
- [**L4GM: Large 4D Gaussian Reconstruction Model** ![Paper][venue-neurips]](https://arxiv.org/abs/2406.10324) <!-- 06-24 -->
- [**4Diffusion: Multi-view Video Diffusion Model for 4D Generation** ![Paper][venue-neurips]](https://arxiv.org/abs/2405.20674) <!-- 05-24 -->
- [**SC4D: Sparse-Controlled Video-to-4D Generation and Motion Transfer** ![Paper][venue-eccv]](https://arxiv.org/abs/2404.03736) [![Star](https://img.shields.io/github/stars/JarrentWu1031/SC4D.svg?style=social&label=Star)](https://github.com/JarrentWu1031/SC4D) <!-- 04-24 -->
- [**Efficient4D: Fast Dynamic 3D Object Generation from a Single-view Video** ![Paper][venue-ijcv]](https://arxiv.org/abs/2401.08742) [![Star](https://img.shields.io/github/stars/LogosIntelligenceLab/Efficient4D.svg?style=social&label=Star)](https://github.com/LogosIntelligenceLab/Efficient4D) <!-- 01-24 -->

**2023**

- [**4DGen: Grounded 4D Content Generation with Spatial-temporal Consistency** ![Paper][venue-arxiv]](https://arxiv.org/abs/2312.17225) <!-- 12-23 -->
- [**Consistent4D: Consistent 360° Dynamic Object Generation from Monocular Video** ![Paper][venue-iclr]](https://arxiv.org/abs/2311.02848) <!-- 11-23 -->

<a name="sec-8-5-4"></a>

#### 8.5.4. 3D-to-4D Generation

**2025**

- [**Puppeteer: Rig and Animate Your 3D Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2508.10898) [![Star](https://img.shields.io/github/stars/Seed3D/Puppeteer.svg?style=social&label=Star)](https://github.com/Seed3D/Puppeteer) <!-- 08-25 -->
- [**AnimateAnyMesh: A Feed-Forward 4D Foundation Model for Text-Driven Universal Mesh Animation** ![Paper][venue-iccv]](https://arxiv.org/abs/2506.09982) <!-- 06-25 -->
- [**MagicArticulate: Make Your 3D Models Articulation-Ready** ![Paper][venue-cvpr]](https://arxiv.org/abs/2502.12135) [![Star](https://img.shields.io/github/stars/Seed3D/MagicArticulate.svg?style=social&label=Star)](https://github.com/Seed3D/MagicArticulate) <!-- 02-25 -->
- [**RigAnything: Template-Free Autoregressive Rigging for Diverse 3D Assets** ![Paper][venue-tog]](https://arxiv.org/abs/2502.09615) [![Star](https://img.shields.io/github/stars/Isabella98Liu/RigAnything.svg?style=social&label=Star)](https://github.com/Isabella98Liu/RigAnything) <!-- 02-25 -->

**2024**

- [**ElastoGen: 4D Generative Elastodynamics** ![Paper][venue-aaai]](https://arxiv.org/abs/2405.15056) <!-- 05-24 -->

**2023**

- [**HyperDiffusion: Generating Implicit Neural Fields with Weight-Space Diffusion** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.17015) [![Star](https://img.shields.io/github/stars/Rgtemze/HyperDiffusion.svg?style=social&label=Star)](https://github.com/Rgtemze/HyperDiffusion) <!-- 03-23 -->

**2022**

- [**Sparse to Dense Dynamic 3D Facial Expression Generation** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52688.2022.01974) <!-- 22 -->

<a name="sec-8-5-5"></a>

#### 8.5.5. Multi-conditional 4D Generation

**2024**

- [**Sketch-2-4D: Sketch driven dynamic 3D scene generation** ![Paper][venue-graph-model]](https://doi.org/10.1016/j.gmod.2024.101231) <!-- 24 -->
- [**Phy124: Fast Physics-Driven 4D Content Generation from a Single Image** ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.07179) <!-- 09-24 -->
- [**MagicDrive3D: Controllable 3D Generation for Any-View Rendering in Street Scenes** ![Paper][venue-wacv]](https://arxiv.org/abs/2405.14475) <!-- 05-24 -->

<a name="sec-8-6"></a>

### 8.6. World Modeling

<p align="center">
  <img src="assets/figures/fig-8-24.jpg" width="72%" alt="Figure 8.24 — Three paradigms of world modeling, all instances of the transition &lt;i&gt;Ŝ&lt;/i&gt;(&lt;i&gt;t&lt;/i&gt;+1) = &lt;i&gt;W&lt;/i&gt;&lt;sub&gt;θ&lt;/sub&gt;(&lt;i&gt;S&lt;/i&gt;(&lt;i&gt;t&lt;/i&gt;),">
</p>
<p align="center"><sub><b>Figure 8.24.</b> Three paradigms of world modeling, all instances of the transition <i>Ŝ</i>(<i>t</i>+1) = <i>W</i><sub>θ</sub>(<i>S</i>(<i>t</i>), <i>A</i>(<i>t</i>), <i>O</i>(<i>t</i>)), differing in what they predict: (a) a latent state, (b) future observations, and (c) another agent’s mental state and next action.</sub></p>

**2025**

- [**Embodied AI Agents: Modeling the World** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.22355) <!-- 06-25 -->

<a name="sec-8-6-1"></a>

#### 8.6.1. Representation World Model

**2026**

- [**From Word to World: Can Large Language Models be Implicit Text-based World Models?** ![Paper][venue-acl]](https://aclanthology.org/2026.acl-long.366/) [![Star](https://img.shields.io/github/stars/X1AOX1A/Word2World.svg?style=social&label=Star)](https://github.com/X1AOX1A/Word2World) <!-- 26 -->
- [**LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels** ![Paper][venue-arxiv]](https://arxiv.org/abs/2603.19312) [![Star](https://img.shields.io/github/stars/lucas-maes/le-wm.svg?style=social&label=Star)](https://github.com/lucas-maes/le-wm) <!-- 03-26 -->

**2025**

- [**LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics** ![Paper][venue-arxiv]](https://arxiv.org/abs/2511.08544) [![Star](https://img.shields.io/github/stars/galilai-group/lejepa.svg?style=social&label=Star)](https://github.com/galilai-group/lejepa) <!-- 11-25 -->
- [**LLM-JEPA: Large Language Models Meet Joint Embedding Predictive Architectures** ![Paper][venue-iclr]](https://arxiv.org/abs/2509.14252) [![Star](https://img.shields.io/github/stars/galilai-group/llm-jepa.svg?style=social&label=Star)](https://github.com/galilai-group/llm-jepa) <!-- 09-25 -->
- [**Back to the Features: DINO as a Foundation for Video World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.19468) <!-- 07-25 -->
- [**AETHER: Geometric-Aware Unified World Modeling** ![Paper][venue-iccv]](https://arxiv.org/abs/2503.18945) <!-- 03-25 -->

**2024**

- [**Revisiting Feature Prediction for Learning Visual Representations from Video** ![Paper][venue-tmlr]](https://arxiv.org/abs/2404.08471) [![Star](https://img.shields.io/github/stars/facebookresearch/jepa.svg?style=social&label=Star)](https://github.com/facebookresearch/jepa) <!-- 02-24 -->

**2023**

- [**UniWorld: Autonomous Driving Pre-training via World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2308.07234) <!-- 08-23 -->
- [**Learning to Model the World With Language** ![Paper][venue-icml]](https://arxiv.org/abs/2308.01399) <!-- 07-23 -->

<a name="sec-8-6-2"></a>

#### 8.6.2. Generative World Model

**2026**

- [**Ψ-0.6: Adaptive Streams of Thought in a Unified Vision-Language World Model** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.32177) <!-- 10-26 -->
- [**Atlas: A World Model for Spatial Intelligence** ![Paper][venue-project]](https://www.worldlabs.ai/blog/atlas) <!-- 26 -->
- [**Code2Worlds-2: Physically Plausible Agent Harness for Embodied World Simulation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.17651) [![Star](https://img.shields.io/github/stars/AIGeeksGroup/Code2Worlds-2.svg?style=social&label=Star)](https://github.com/AIGeeksGroup/Code2Worlds-2) <!-- 10-26 -->
- [**ChronoAgentic: A Code-based Multi-Agent World Simulator for Physically Grounded Simulation Construction** ![Paper][venue-arxiv]](https://arxiv.org/abs/2605.14398) <!-- 05-26 -->
- [**Code2Worlds: Empowering Coding LLMs for 4D World Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.11757) [![Star](https://img.shields.io/github/stars/AIGeeksGroup/Code2Worlds.svg?style=social&label=Star)](https://github.com/AIGeeksGroup/Code2Worlds) <!-- 02-26 -->

**2025**

- [**Emu3.5: Native Multimodal Models are World Learners** ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.26583) [![Star](https://img.shields.io/github/stars/baaivision/Emu3.5.svg?style=social&label=Star)](https://github.com/baaivision/Emu3.5) <!-- 10-25 -->

**2024**

- [**DriveArena: A Closed-Loop Generative Simulation Platform for Autonomous Driving** ![Paper][venue-iccv]](https://arxiv.org/abs/2408.00415) [![Star](https://img.shields.io/github/stars/PJLab-ADG/DriveArena.svg?style=social&label=Star)](https://github.com/PJLab-ADG/DriveArena) <!-- 08-24 -->
- [**OccSora: 4D Occupancy Generation Models as World Simulators for Autonomous Driving** ![Paper][venue-tip]](https://arxiv.org/abs/2405.20337) [![Star](https://img.shields.io/github/stars/wzzheng/OccSora.svg?style=social&label=Star)](https://github.com/wzzheng/OccSora) <!-- 05-24 -->
- [**Generating Code World Models with Large Language Models Guided by Monte Carlo Tree Search** ![Paper][venue-neurips]](https://arxiv.org/abs/2405.15383) [![Star](https://img.shields.io/github/stars/nicoladainese96/code-world-models.svg?style=social&label=Star)](https://github.com/nicoladainese96/code-world-models) <!-- 05-24 -->

**2023**

- [**OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving** ![Paper][venue-eccv]](https://arxiv.org/abs/2311.16038) [![Star](https://img.shields.io/github/stars/wzzheng/OccWorld.svg?style=social&label=Star)](https://github.com/wzzheng/OccWorld) <!-- 11-23 -->
- [**GenSim: Generating Robotic Simulation Tasks via Large Language Models** ![Paper][venue-iclr]](https://arxiv.org/abs/2310.01361) [![Star](https://img.shields.io/github/stars/liruiw/GenSim.svg?style=social&label=Star)](https://github.com/liruiw/GenSim) <!-- 10-23 -->

<a name="sec-8-6-3"></a>

#### 8.6.3. Mental World Modeling

**2026**

- [**Mental World Modeling** ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.27201) [![Star](https://img.shields.io/github/stars/mental-world/Mentis.svg?style=social&label=Star)](https://github.com/mental-world/Mentis) <!-- 07-26 -->

**2024**

- [**MMToM-QA: Multimodal Theory of Mind Question Answering** ![Paper][venue-acl]](https://arxiv.org/abs/2401.08743) [![Star](https://img.shields.io/github/stars/chuanyangjin/MMToM-QA.svg?style=social&label=Star)](https://github.com/chuanyangjin/MMToM-QA) <!-- 01-24 -->

**2023**

- [**Understanding Social Reasoning in Language Models with Language Models** ![Paper][venue-neurips]](https://arxiv.org/abs/2306.15448) <!-- 06-23 -->

**Before 2020**

- [**Revisiting the Evaluation of Theory of Mind through Question Answering** ![Paper][venue-emnlp]](https://doi.org/10.18653/v1/D19-1598) <!-- 19 -->
- [**The Belief-Desire-Intention Model of Agency** ![Paper][venue-aamas]](https://doi.org/10.1007/3-540-49057-4_1) <!-- 98 -->
- [**Theory of mind development and social understanding** ![Paper][venue-cognition-%26-emotion]](https://doi.org/10.1080/02699939508409006) <!-- 95 -->
- [**Mental Models: Concepts for Human-Computer Interaction Research** ![Paper][venue-int-j-man-mach-stud]](https://doi.org/10.1006/imms.1993.1028) <!-- 93 -->
- [**In the Theoretician's Laboratory: Thought Experimenting as Mental Modeling** ![Paper][venue-paper]](https://doi.org/10.1086/psaprocbienmeetp.1992.2.192843) <!-- 93 -->

<a name="sec-8-7"></a>

### 8.7. Programmatic and Symbolic Spatial Generation

<p align="center">
  <img src="assets/figures/fig-8-25.jpg" width="82%" alt="Figure 8.25 — Three paradigm families for programmatic spatial generation, all producing a program ρ that a deterministic renderer &lt;i&gt;R&lt;/i&gt; exec">
</p>
<p align="center"><sub><b>Figure 8.25.</b> Three paradigm families for programmatic spatial generation, all producing a program ρ that a deterministic renderer <i>R</i> executes: (P1) rule- and grammar-based procedural generation, (P2) symbolic graphics programs and domain-specific languages, and (P3) language-to-program synthesis by an LLM planner.</sub></p>

**2025**

- [**From Programs to Poses: Factored Real-World Scene Generation via Learned Program Libraries** ![Paper][venue-neurips]](https://arxiv.org/abs/2510.10292) <!-- 10-25 -->
- [**DesignCoder: Hierarchy-aware and self-correcting UI code generation with large language models** ![Paper][venue-inf-softw-technol]](https://arxiv.org/abs/2506.13663) <!-- 06-25 -->
- [**Building Intelligent Agents with Neuro-Symbolic Concepts** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.06191) <!-- 05-25 -->

**2024**

- [**The Scene Language: Representing Scenes with Programs, Words, and Embeddings** ![Paper][venue-cvpr]](https://arxiv.org/abs/2410.16770) <!-- 10-24 -->
- [**Learning to Synthesize Graphics Programs for Geometric Artworks** ![Paper][venue-icpr]](https://arxiv.org/abs/2410.15768) <!-- 10-24 -->

**2023**

- [**Holodeck: Language Guided Generation of 3D Embodied AI Environments** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.09067) [![Star](https://img.shields.io/github/stars/allenai/Holodeck.svg?style=social&label=Star)](https://github.com/allenai/Holodeck) <!-- 12-23 -->
- [**Efficient Symbolic Policy Learning with Differentiable Symbolic Expression** ![Paper][venue-neurips]](https://arxiv.org/abs/2311.02104) [![Star](https://img.shields.io/github/stars/jmguo96/ESPL.svg?style=social&label=Star)](https://github.com/jmguo96/ESPL) <!-- 11-23 -->

**2020**

- [**ShapeAssembly: learning to generate programs for 3D shape structure synthesis** ![Paper][venue-tog]](https://arxiv.org/abs/2009.08026) [![Star](https://img.shields.io/github/stars/rkjones4/ShapeAssembly.svg?style=social&label=Star)](https://github.com/rkjones4/ShapeAssembly) <!-- 09-20 -->

---

<a name="sec-P4"></a>

# 🤖 Part IV · Applications

<p align="center">
  <img src="assets/part4.jpg" width="90%" alt="Applications in robotics, extended reality, geospatial systems, biomedicine and assistive technology.">
</p>
<p align="center"><sub><b>Figure IV.</b> Applications in robotics, extended reality, geospatial systems, biomedicine and assistive technology.</sub></p>

<a name="sec-9"></a>

## 9. Spatial Intelligence for Embodied Systems

[Read Chapter 9](https://spatial-agi.github.io/read/chapter-9/) · [Chapter references](bib/chapters/09.md) · [本章中文清单](README.zh-CN.md#sec-9)

<a name="sec-9-1"></a>

### 9.1. Robotic Manipulation

<p align="center">
  <img src="assets/figures/fig-9-1.jpg" width="60%" alt="Figure 9.1 — Spatial intelligence for robotic manipulation, illustrated by placing a mug in an open drawer: four complementary spatial capabili">
</p>
<p align="center"><sub><b>Figure 9.1.</b> Spatial intelligence for robotic manipulation, illustrated by placing a mug in an open drawer: four complementary spatial capabilities link multimodal inputs to 6-DoF actions, and execution returns new observations for replanning.</sub></p>

**2026**

- [**RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.36791) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnWorld-Latent.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnWorld-Latent) <!-- 10-26 -->
- [**RynnVLA-Latent: Scaling Robotic Manipulation Foundation Models with 3D-Grounded Latent Actions** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.34356) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnVLA-Latent.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnVLA-Latent) <!-- 10-26 -->
- [**RynnWorld-4D: 4D Embodied World Models for Robotic Manipulation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.06559) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnWorld-4D.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnWorld-4D) <!-- 07-26 -->
- [**RynnWorld-Teleop: An Action-Conditioned World Model for Digital Teleoperation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.06558) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnWorld-Teleop.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnWorld-Teleop) <!-- 07-26 -->
- [**MolmoAct2: Action Reasoning Models for Real-world Deployment** ![Paper][venue-arxiv]](https://arxiv.org/abs/2605.02881) [![Star](https://img.shields.io/github/stars/allenai/molmoact2.svg?style=social&label=Star)](https://github.com/allenai/molmoact2) <!-- 05-26 -->

**2025**

- [**Differentiable Particle Optimization for Fast Sequential Manipulation** ![Paper][venue-icra]](https://arxiv.org/abs/2510.07674) <!-- 10-25 -->
- [**High-Fidelity Simulated Data Generation for Real-World Zero-Shot Robotic Manipulation Learning With Gaussian Splatting** ![Paper][venue-ra--l]](https://arxiv.org/abs/2510.10637) <!-- 10-25 -->
- [**Using VLM Reasoning to Constrain Task and Motion Planning** ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.25548) <!-- 10-25 -->
- [**Joint Model-based Model-free Diffusion for Planning with Constraints** ![Paper][venue-corl]](https://arxiv.org/abs/2509.08775) <!-- 09-25 -->
- [**MolmoAct: Action Reasoning Models that can Reason in Space** ![Paper][venue-icra]](https://arxiv.org/abs/2508.07917) [![Star](https://img.shields.io/github/stars/allenai/molmoact.svg?style=social&label=Star)](https://github.com/allenai/molmoact) <!-- 08-25 -->
- [**OG-VLA: Orthographic Image Generation for 3D-Aware Vision-Language Action Model** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.01196) <!-- 06-25 -->
- [**GraspMolmo: Generalizable Task-Oriented Grasping via Large-Scale Synthetic Data Generation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.13441) [![Star](https://img.shields.io/github/stars/abhaybd/GraspMolmo.svg?style=social&label=Star)](https://github.com/abhaybd/GraspMolmo) <!-- 05-25 -->
- [**AnyPlace: Learning Generalized Object Placement for Robot Manipulation** ![Paper][venue-corl]](https://arxiv.org/abs/2502.04531) <!-- 02-25 -->
- [**Point Policy: Unifying Observations and Actions with Key Points for Robot Manipulation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.20391) [![Star](https://img.shields.io/github/stars/siddhanthaldar/Point-Policy.svg?style=social&label=Star)](https://github.com/siddhanthaldar/Point-Policy) <!-- 02-25 -->
- [**SpatialVLA: Exploring Spatial Representations for Visual-Language-Action Model** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.15830) [![Star](https://img.shields.io/github/stars/SpatialVLA/SpatialVLA.svg?style=social&label=Star)](https://github.com/SpatialVLA/SpatialVLA) <!-- 01-25 -->

**2024**

- [**Track2Act: Predicting Point Tracks from Internet Videos Enables Generalizable Robot Manipulation** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-73116-7_18) <!-- 24 -->
- [**AffordDP: Generalizable Diffusion Policy with Transferable Affordance** ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.03142) <!-- 12-24 -->
- [**P3-PO: Prescriptive Point Priors for Visuo-Spatial Generalization of Robot Policies** ![Paper][venue-icra]](https://arxiv.org/abs/2412.06784) <!-- 12-24 -->
- [**RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins (Early Version)** ![Paper][venue-eccvw]](https://arxiv.org/abs/2409.02920) [![Star](https://img.shields.io/github/stars/RoboTwin-Platform/RoboTwin.svg?style=social&label=Star)](https://github.com/RoboTwin-Platform/RoboTwin/tree/early_version) <!-- 09-24 -->
- [**OpenVLA: An Open-Source Vision-Language-Action Model** ![Paper][venue-corl]](https://arxiv.org/abs/2406.09246) [![Star](https://img.shields.io/github/stars/openvla/openvla.svg?style=social&label=Star)](https://github.com/openvla/openvla) <!-- 06-24 -->
- [**Octo: An Open-Source Generalist Robot Policy** ![Paper][venue-rss]](https://arxiv.org/abs/2405.12213) [![Star](https://img.shields.io/github/stars/octo-models/octo.svg?style=social&label=Star)](https://github.com/octo-models/octo) <!-- 05-24 -->
- [**Robo-ABC: Affordance Generalization Beyond Categories via Semantic Correspondence for Robot Manipulation** ![Paper][venue-eccv]](https://arxiv.org/abs/2401.07487) <!-- 01-24 -->

**2023**

- [**M2T2: Multi-Task Masked Transformer for Object-centric Pick and Place** ![Paper][venue-corl]](https://arxiv.org/abs/2311.00926) <!-- 11-23 -->

**2021**

- [**ManiSkill: Generalizable Manipulation Skill Benchmark with Large-Scale Demonstrations** ![Paper][venue-neurips]](https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/eda80a3d5b344bc40f3bc04f65b7a357-Abstract-round2.html) [![Star](https://img.shields.io/github/stars/haosulab/ManiSkill-Learn.svg?style=social&label=Star)](https://github.com/haosulab/ManiSkill-Learn) <!-- 21 -->
- [**Isaac Gym: High Performance GPU Based Physics Simulation For Robot Learning** ![Paper][venue-neurips]](https://arxiv.org/abs/2108.10470) [![Star](https://img.shields.io/github/stars/Denys88/rl_games.svg?style=social&label=Star)](https://github.com/Denys88/rl_games) <!-- 08-21 -->
- [**Where2Act: From Pixels to Actions for Articulated 3D Objects** ![Paper][venue-iccv]](https://arxiv.org/abs/2101.02692) [![Star](https://img.shields.io/github/stars/daerduoCarey/where2act.svg?style=social&label=Star)](https://github.com/daerduoCarey/where2act) <!-- 01-21 -->

**2020**

- [**SAPIEN: A SimulAted Part-Based Interactive ENvironment** ![Paper][venue-cvpr]](https://arxiv.org/abs/2003.08515) [![Star](https://img.shields.io/github/stars/haosulab/SAPIEN.svg?style=social&label=Star)](https://github.com/haosulab/SAPIEN) <!-- 03-20 -->

**Before 2020**

- [**kPAM: KeyPoint Affordances for Category-Level Robotic Manipulation** ![Paper][venue-paper]](https://arxiv.org/abs/1903.06684) [![Star](https://img.shields.io/github/stars/manuelli/kpam.svg?style=social&label=Star)](https://github.com/manuelli/kpam) <!-- 03-19 -->

<a name="sec-9-2"></a>

### 9.2. Autonomous Driving

<p align="center">
  <img src="assets/figures/fig-9-7.jpg" width="60%" alt="Figure 9.7 — Closed-loop spatial intelligence for autonomous driving: complementary sensor streams feed perception and localization and mapping">
</p>
<p align="center"><sub><b>Figure 9.7.</b> Closed-loop spatial intelligence for autonomous driving: complementary sensor streams feed perception and localization and mapping, whose scene and ego/map state drive decision, planning, and trajectory tracking, vehicle–environment interaction returns new observations.</sub></p>

**2023**

- [**Planning-oriented Autonomous Driving** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.01712) [![Star](https://img.shields.io/github/stars/OpenDriveLab/UniAD.svg?style=social&label=Star)](https://github.com/OpenDriveLab/UniAD) <!-- 23 -->
- [**SparseBEV: High-Performance Sparse 3D Object Detection from Multi-Camera Videos** ![Paper][venue-iccv]](https://arxiv.org/abs/2308.09244) [![Star](https://img.shields.io/github/stars/MCG-NJU/SparseBEV.svg?style=social&label=Star)](https://github.com/MCG-NJU/SparseBEV) <!-- 08-23 -->
- [**SurroundOcc: Multi-Camera 3D Occupancy Prediction for Autonomous Driving** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09551) [![Star](https://img.shields.io/github/stars/weiyithu/SurroundOcc.svg?style=social&label=Star)](https://github.com/weiyithu/SurroundOcc) <!-- 03-23 -->
- [**Tri-Perspective View for Vision-Based 3D Semantic Occupancy Prediction** ![Paper][venue-cvpr]](https://arxiv.org/abs/2302.07817) [![Star](https://img.shields.io/github/stars/wzzheng/TPVFormer.svg?style=social&label=Star)](https://github.com/wzzheng/TPVFormer) <!-- 02-23 -->
- [**Fast-BEV: A Fast and Strong Bird's-Eye View Perception Baseline** ![Paper][venue-tpami]](https://arxiv.org/abs/2301.12511) [![Star](https://img.shields.io/github/stars/Sense-GVT/Fast-BEV.svg?style=social&label=Star)](https://github.com/Sense-GVT/Fast-BEV) <!-- 01-23 -->

**2022**

- [**Motion Transformer with Global Intention Localization and Local Movement Refinement** ![Paper][venue-neurips]](https://arxiv.org/abs/2209.13508) [![Star](https://img.shields.io/github/stars/sshaoshuai/MTR.svg?style=social&label=Star)](https://github.com/sshaoshuai/MTR) <!-- 09-22 -->
- [**TransFuser: Imitation With Transformer-Based Sensor Fusion for Autonomous Driving** ![Paper][venue-tpami]](https://arxiv.org/abs/2205.15997) [![Star](https://img.shields.io/github/stars/autonomousvision/transfuser.svg?style=social&label=Star)](https://github.com/autonomousvision/transfuser) <!-- 05-22 -->
- [**SePiCo: Semantic-Guided Pixel Contrast for Domain Adaptive Semantic Segmentation** ![Paper][venue-tpami]](https://arxiv.org/abs/2204.08808) [![Star](https://img.shields.io/github/stars/BIT-DA/SePiCo.svg?style=social&label=Star)](https://github.com/BIT-DA/SePiCo) <!-- 04-22 -->

**2020**

- [**The ApolloScape Open Dataset for Autonomous Driving and Its Application** ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2019.2926463) [![Star](https://img.shields.io/github/stars/pengwangucla/DeLS-3D.svg?style=social&label=Star)](https://github.com/pengwangucla/DeLS-3D) <!-- 20 -->

**Before 2020**

- [**Are we ready for autonomous driving? The KITTI vision benchmark suite** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2012.6248074) <!-- 12 -->

<a name="sec-9-3"></a>

### 9.3. Wearable AI System

<p align="center">
  <img src="assets/figures/fig-9-11.jpg" width="60%" alt="Figure 9.11 — The wearable AI system as a body-centric loop: on-body signals are modeled into kinematic and biomechanical state (T1), interprete">
</p>
<p align="center"><sub><b>Figure 9.11.</b> The wearable AI system as a body-centric loop: on-body signals are modeled into kinematic and biomechanical state (T1), interpreted into activity and intent (T2), and acted on through haptic, exoskeleton, and safety channels (T3), used separately or together.</sub></p>

**2025**

- [**A generic non-invasive neuromotor interface for human-computer interaction** ![Paper][venue-nature]](https://doi.org/10.1038/s41586-025-09255-w) <!-- 25 -->

**2024**

- [**Ultra Inertial Poser: Scalable Motion Capture and Tracking from Sparse Inertial Sensors and Ultra-Wideband Ranging** ![Paper][venue-siggraph]](https://arxiv.org/abs/2404.19541) [![Star](https://img.shields.io/github/stars/eth-siplab/UltraInertialPoser.svg?style=social&label=Star)](https://github.com/eth-siplab/UltraInertialPoser) <!-- 04-24 -->

**2023**

- [**Aria Digital Twin: A New Benchmark Dataset for Egocentric 3D Machine Perception** ![Paper][venue-iccv]](https://arxiv.org/abs/2306.06362) <!-- 06-23 -->
- [**EgoLocate: Real-time Motion Capture, Localization, and Mapping with Sparse Body-mounted Sensors** ![Paper][venue-tog]](https://arxiv.org/abs/2305.01599) <!-- 05-23 -->

**2022**

- [**HOI4D: A 4D Egocentric Dataset for Category-Level Human-Object Interaction** ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.01577) [![Star](https://img.shields.io/github/stars/leolyliu/HOI4D-Instructions.svg?style=social&label=Star)](https://github.com/leolyliu/HOI4D-Instructions) <!-- 03-22 -->
- [**Physical Inertial Poser (PIP): Physics-aware Real-time Human Motion Tracking from Sparse Inertial Sensors** ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.08528) <!-- 03-22 -->

**2021**

- [**Learning human–environment interactions using conformal tactile textiles** ![Paper][venue-nature-electronics]](https://doi.org/10.1038/s41928-021-00558-0) <!-- 21 -->
- [**Ego4D: Around the World in 3, 000 Hours of Egocentric Video** ![Paper][venue-cvpr]](https://arxiv.org/abs/2110.07058) [![Star](https://img.shields.io/github/stars/facebookresearch/Ego4d.svg?style=social&label=Star)](https://github.com/facebookresearch/Ego4d) <!-- 10-21 -->
- [**TransPose: real-time 3D human translation and pose estimation with six inertial sensors** ![Paper][venue-tog]](https://arxiv.org/abs/2105.04605) [![Star](https://img.shields.io/github/stars/Xinyu-Yi/TransPose.svg?style=social&label=Star)](https://github.com/Xinyu-Yi/TransPose) <!-- 05-21 -->

**Before 2020**

- [**Deep inertial poser: learning to reconstruct human pose from sparse inertial measurements in real time** ![Paper][venue-tog]](https://arxiv.org/abs/1810.04703) [![Star](https://img.shields.io/github/stars/eth-ait/dip18.svg?style=social&label=Star)](https://github.com/eth-ait/dip18) <!-- 10-18 -->
- [**The TUM VI Benchmark for Evaluating Visual-Inertial Odometry** ![Paper][venue-iros]](https://arxiv.org/abs/1804.06120) <!-- 04-18 -->
- [**Electromyography data for non-invasive naturally-controlled robotic hand prostheses** ![Paper][venue-scientific-data]](https://doi.org/10.1038/sdata.2014.53) <!-- 14 -->

<a name="sec-9-4"></a>

### 9.4. Aerial Agents

<p align="center">
  <img src="assets/figures/fig-9-15.jpg" width="72%" alt="Figure 9.15 — Spatial intelligence for aerial agents as a closed loop from multi-tier aerial sensing (satellite, HAPS, UAV, GNSS, onboard sensor">
</p>
<p align="center"><sub><b>Figure 9.15.</b> Spatial intelligence for aerial agents as a closed loop from multi-tier aerial sensing (satellite, HAPS, UAV, GNSS, onboard sensors), through three complementary core capabilities, to flight plans with 6-DoF pose targets and downstream flight control.</sub></p>

**2025**

- [**Next-Generation LLM for UAV: From Natural Language to Autonomous Flight** ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.21739) <!-- 10-25 -->
- [**AeroDuo: Aerial Duo for UAV-based Vision and Language Navigation** ![Paper][venue-acmmm]](https://arxiv.org/abs/2508.15232) <!-- 08-25 -->
- [**AirV2X: Unified Air-Ground Vehicle-to-Everything Collaboration** ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.19283) [![Star](https://img.shields.io/github/stars/taco-group/AirV2X-Perception.svg?style=social&label=Star)](https://github.com/taco-group/AirV2X-Perception) <!-- 06-25 -->
- [**Towards Autonomous UAV Visual Object Search in City Space: Benchmark and Agentic Methodology** ![Paper][venue-aaai]](https://arxiv.org/abs/2505.08765) <!-- 05-25 -->
- [**AirVista-II: An Agentic System for Embodied UAVs Toward Dynamic Scene Semantic Understanding** ![Paper][venue-smc]](https://arxiv.org/abs/2504.09583) <!-- 04-25 -->
- [**Openfly: A comprehensive platform for aerial vision-language navigation** ![Paper][venue-iclr]](https://arxiv.org/abs/2502.18041) <!-- 02-25 -->

**2024**

- [**Towards Realistic UAV Vision-Language Navigation: Platform, Benchmark, and Methodology** ![Paper][venue-iclr]](https://arxiv.org/abs/2410.07087) <!-- 10-24 -->
- [**NavRL: Learning Safe Flight in Dynamic Environments** ![Paper][venue-ra--l]](https://arxiv.org/abs/2409.15634) [![Star](https://img.shields.io/github/stars/Zhefan-Xu/NavRL.svg?style=social&label=Star)](https://github.com/Zhefan-Xu/NavRL) <!-- 09-24 -->
- [**CityNav: A Large-Scale Dataset for Real-World Aerial Navigation** ![Paper][venue-arxiv]](https://arxiv.org/abs/2406.14240) <!-- 06-24 -->
- [**YOLOv9: Learning What You Want to Learn Using Programmable Gradient Information** ![Paper][venue-eccv]](https://arxiv.org/abs/2402.13616) [![Star](https://img.shields.io/github/stars/WongKinYiu/yolov9.svg?style=social&label=Star)](https://github.com/WongKinYiu/yolov9) <!-- 02-24 -->

**2023**

- [**Context-Aware Pretraining for Efficient Blind Image Decomposition** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.01744) <!-- 23 -->
- [**Towards Natural Language-Guided Drones: GeoText-1652 Benchmark with Spatial Relation Matching** ![Paper][venue-eccv]](https://arxiv.org/abs/2311.12751) [![Star](https://img.shields.io/github/stars/MultimodalGeo/GeoText-1652.svg?style=social&label=Star)](https://github.com/MultimodalGeo/GeoText-1652) <!-- 11-23 -->
- [**AerialVLN: Vision-and-Language Navigation for UAVs** ![Paper][venue-iccv]](https://arxiv.org/abs/2308.06735) [![Star](https://img.shields.io/github/stars/AirVLN/AirVLN.svg?style=social&label=Star)](https://github.com/AirVLN/AirVLN) <!-- 08-23 -->
- [**Boosting 3-DoF Ground-to-Satellite Camera Localization Accuracy via Geometry-Guided Cross-View Transformer** ![Paper][venue-iccv]](https://arxiv.org/abs/2307.08015) [![Star](https://img.shields.io/github/stars/YujiaoShi/Boosting3DoFAccuracy.svg?style=social&label=Star)](https://github.com/YujiaoShi/Boosting3DoFAccuracy) <!-- 07-23 -->
- [**Adaptive Rotated Convolution for Rotated Object Detection** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.07820) [![Star](https://img.shields.io/github/stars/LeapLabTHU/ARC.svg?style=social&label=Star)](https://github.com/LeapLabTHU/ARC) <!-- 03-23 -->
- [**Large Selective Kernel Network for Remote Sensing Object Detection** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09030) [![Star](https://img.shields.io/github/stars/zcablii/LSKNet.svg?style=social&label=Star)](https://github.com/zcablii/LSKNet) <!-- 03-23 -->
- [**Sample4Geo: Hard Negative Sampling For Cross-View Geo-Localisation** ![Paper][venue-iccv]](https://arxiv.org/abs/2303.11851) [![Star](https://img.shields.io/github/stars/Skyy93/Sample4Geo.svg?style=social&label=Star)](https://github.com/Skyy93/Sample4Geo) <!-- 03-23 -->

**2022**

- [**Joint Representation Learning and Keypoint Detection for Cross-View Geo-Localization** ![Paper][venue-tip]](https://doi.org/10.1109/TIP.2022.3175601) <!-- 22 -->
- [**Detection and Tracking Meet Drones Challenge** ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2021.3119563) <!-- 22 -->
- [**SegNeXt: Rethinking Convolutional Attention Design for Semantic Segmentation** ![Paper][venue-neurips]](https://arxiv.org/abs/2209.08575) <!-- 09-22 -->
- [**More ConvNets in the 2020s: Scaling up Kernels Beyond 51x51 using Sparsity** ![Paper][venue-iclr]](https://arxiv.org/abs/2207.03620) [![Star](https://img.shields.io/github/stars/VITA-Group/SLaK.svg?style=social&label=Star)](https://github.com/VITA-Group/SLaK) <!-- 07-22 -->
- [**Multiple-environment Self-adaptive Network for aerial-view geo-localization** ![Paper][venue-pattern-recognition]](https://arxiv.org/abs/2204.08381) [![Star](https://img.shields.io/github/stars/wtyhub/MuseNet.svg?style=social&label=Star)](https://github.com/wtyhub/MuseNet) <!-- 04-22 -->
- [**SUES-200: A Multi-Height Multi-Scene Cross-View Image Benchmark Across Drone and Satellite** ![Paper][venue-tcsvt]](https://arxiv.org/abs/2204.10704) [![Star](https://img.shields.io/github/stars/Reza-Zhu/SUES-200-Benchmark.svg?style=social&label=Star)](https://github.com/Reza-Zhu/SUES-200-Benchmark) <!-- 04-22 -->
- [**Beyond Cross-view Image Retrieval: Highly Accurate Vehicle Localization Using Satellite Image** ![Paper][venue-cvpr]](https://arxiv.org/abs/2204.04752) [![Star](https://img.shields.io/github/stars/YujiaoShi/HighlyAccurate.svg?style=social&label=Star)](https://github.com/YujiaoShi/HighlyAccurate) <!-- 04-22 -->
- [**Scaling Up Your Kernels to 31×31: Revisiting Large Kernel Design in CNNs** ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.06717) [![Star](https://img.shields.io/github/stars/MegEngine/RepLKNet.svg?style=social&label=Star)](https://github.com/MegEngine/RepLKNet) <!-- 03-22 -->
- [**TransGeo: Transformer Is All You Need for Cross-view Image Geo-localization** ![Paper][venue-cvpr]](https://arxiv.org/abs/2204.00097) [![Star](https://img.shields.io/github/stars/Jeff-Zilence/TransGeo2022.svg?style=social&label=Star)](https://github.com/Jeff-Zilence/TransGeo2022) <!-- 03-22 -->

**2021**

- [**Learning High-Precision Bounding Box for Rotated Object Detection via Kullback-Leibler Divergence** ![Paper][venue-neurips]](https://arxiv.org/abs/2106.01883) [![Star](https://img.shields.io/github/stars/yangxue0827/RotationDetection.svg?style=social&label=Star)](https://github.com/yangxue0827/RotationDetection) <!-- 06-21 -->
- [**UAV-Human: A Large Benchmark for Human Behavior Understanding With Unmanned Aerial Vehicles** ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00946) [![Star](https://img.shields.io/github/stars/sutdcv/UAV-Human.svg?style=social&label=Star)](https://github.com/sutdcv/UAV-Human) <!-- 04-21 -->
- [**ReDet: A Rotation-Equivariant Detector for Aerial Object Detection** ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.07733) [![Star](https://img.shields.io/github/stars/csuhan/ReDet.svg?style=social&label=Star)](https://github.com/csuhan/ReDet) <!-- 03-21 -->
- [**Object Detection in Aerial Images: A Large-Scale Benchmark and Challenges** ![Paper][venue-tpami]](https://arxiv.org/abs/2102.12219) [![Star](https://img.shields.io/github/stars/dingjiansw101/AerialDetection.svg?style=social&label=Star)](https://github.com/dingjiansw101/AerialDetection) <!-- 02-21 -->
- [**Rethinking Rotated Object Detection with Gaussian Wasserstein Distance Loss** ![Paper][venue-icml]](https://arxiv.org/abs/2101.11952) [![Star](https://img.shields.io/github/stars/yangxue0827/RotationDetection.svg?style=social&label=Star)](https://github.com/yangxue0827/RotationDetection) <!-- 01-21 -->

**2020**

- [**Each Part Matters: Local Patterns Facilitate Cross-View Geo-Localization** ![Paper][venue-tcsvt]](https://arxiv.org/abs/2008.11646) [![Star](https://img.shields.io/github/stars/wtyhub/LPN.svg?style=social&label=Star)](https://github.com/wtyhub/LPN) <!-- 08-20 -->
- [**University-1652: A Multi-view Multi-source Benchmark for Drone-based Geo-localization** ![Paper][venue-acmmm]](https://arxiv.org/abs/2002.12186) [![Star](https://img.shields.io/github/stars/layumi/University1652-Baseline.svg?style=social&label=Star)](https://github.com/layumi/University1652-Baseline) <!-- 02-20 -->

**Before 2020**

- [**Optimal Feature Transport for Cross-View Image Geo-Localization** ![Paper][venue-aaai]](https://arxiv.org/abs/1907.05021) [![Star](https://img.shields.io/github/stars/YujiaoShi/cross_view_localization_CVFT.svg?style=social&label=Star)](https://github.com/YujiaoShi/cross_view_localization_CVFT) <!-- 07-19 -->
- [**Lending Orientation to Neural Networks for Cross-View Geo-Localization** ![Paper][venue-cvpr]](https://arxiv.org/abs/1903.12351) [![Star](https://img.shields.io/github/stars/Liumouliu/OriCNN.svg?style=social&label=Star)](https://github.com/Liumouliu/OriCNN) <!-- 03-19 -->
- [**DOTA: A Large-Scale Dataset for Object Detection in Aerial Images** ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.10398) <!-- 11-17 -->
- [**Cross-View Image Matching for Geo-Localization in Urban Environments** ![Paper][venue-cvpr]](https://arxiv.org/abs/1703.07815) <!-- 03-17 -->
- [**Predicting Ground-Level Scene Layout from Aerial Imagery** ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.02709) <!-- 12-16 -->
- [**Localizing and Orienting Street Views Using Overhead Imagery** ![Paper][venue-eccv]](https://arxiv.org/abs/1608.00161) <!-- 07-16 -->
- [**Learning deep representations for ground-to-aerial geolocalization** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7299135) <!-- 15 -->

<a name="sec-9-5"></a>

### 9.5. Warehouse and Industrial Logistics

<p align="center">
  <img src="assets/figures/fig-9-19.jpg" width="60%" alt="Figure 9.19 — Spatial intelligence for warehouse and industrial logistics: RGB-D, LiDAR, and RFID observations support five complementary capabi">
</p>
<p align="center"><sub><b>Figure 9.19.</b> Spatial intelligence for warehouse and industrial logistics: RGB-D, LiDAR, and RFID observations support five complementary capabilities for picking and pallet transport, and execution outcomes update maps and plans.</sub></p>

**2020**

- [**ORB-SLAM3: An Accurate Open-Source Library for Visual, Visual-Inertial, and Multimap SLAM** ![Paper][venue-t--ro]](https://arxiv.org/abs/2007.11898) [![Star](https://img.shields.io/github/stars/UZ-SLAMLab/ORB_SLAM3.svg?style=social&label=Star)](https://github.com/UZ-SLAMLab/ORB_SLAM3) <!-- 07-20 -->
- [**LIO-SAM: Tightly-coupled Lidar Inertial Odometry via Smoothing and Mapping** ![Paper][venue-iros]](https://arxiv.org/abs/2007.00258) [![Star](https://img.shields.io/github/stars/TixiaoShan/LIO-SAM.svg?style=social&label=Star)](https://github.com/TixiaoShan/LIO-SAM) <!-- 07-20 -->

**Before 2020**

- [**Analysis and Observations From the First Amazon Picking Challenge** ![Paper][venue-t--ase]](https://doi.org/10.1109/TASE.2016.2600527) <!-- 18 -->
- [**Dex-Net 2.0: Deep Learning to Plan Robust Grasps with Synthetic Point Clouds and Analytic Grasp Metrics** ![Paper][venue-rss]](https://arxiv.org/abs/1703.09312) <!-- 03-17 -->
- [**Learning hand-eye coordination for robotic grasping with deep learning and large-scale data collection** ![Paper][venue-ijrr]](https://arxiv.org/abs/1603.02199) <!-- 03-16 -->
- [**Benchmarking in Manipulation Research: Using the Yale-CMU-Berkeley Object and Model Set** ![Paper][venue-paper]](https://doi.org/10.1109/MRA.2015.2448951) <!-- 15 -->
- [**You Only Look Once: Unified, Real-Time Object Detection** ![Paper][venue-cvpr]](https://arxiv.org/abs/1506.02640) <!-- 06-15 -->
- [**Legibility and predictability of robot motion** ![Paper][venue-paper]](https://doi.org/10.1109/HRI.2013.6483603) <!-- 13 -->

<a name="sec-10"></a>

## 10. Spatial Intelligence for Virtual Realities

[Read Chapter 10](https://spatial-agi.github.io/read/chapter-10/) · [Chapter references](bib/chapters/10.md) · [本章中文清单](README.zh-CN.md#sec-10)

<a name="sec-10-1"></a>

### 10.1. AR/VR/XR

<p align="center">
  <img src="assets/figures/fig-10-1.jpg" width="60%" alt="Figure 10.1 — Spatial intelligence for XR as a closed real-time loop: world-facing sensing, tracking and mapping, and registration (T1), user-fa">
</p>
<p align="center"><sub><b>Figure 10.1.</b> Spatial intelligence for XR as a closed real-time loop: world-facing sensing, tracking and mapping, and registration (T1), user-facing input (T2), and rendering and display (T3).</sub></p>

**2023**

- [**Avatars Grow Legs: Generating Smooth Human Motion from Sparse Tracking Inputs with Diffusion Model** ![Paper][venue-cvpr]](https://arxiv.org/abs/2304.08577) [![Star](https://img.shields.io/github/stars/facebookresearch/AGRoL.svg?style=social&label=Star)](https://github.com/facebookresearch/AGRoL) <!-- 04-23 -->

**2022**

- [**AvatarPoser: Articulated Full-Body Pose Tracking from Sparse Motion Sensing** ![Paper][venue-eccv]](https://arxiv.org/abs/2207.13784) [![Star](https://img.shields.io/github/stars/eth-siplab/AvatarPoser.svg?style=social&label=Star)](https://github.com/eth-siplab/AvatarPoser) <!-- 07-22 -->

**2020**

- [**DepthLab: Real-time 3D Interaction with Depth Maps for Mobile Augmented Reality** ![Paper][venue-uist]](https://doi.org/10.1145/3379337.3415881) <!-- 20 -->
- [**InterHand2.6M: A Dataset and Baseline for 3D Interacting Hand Pose Estimation from a Single RGB Image** ![Paper][venue-eccv]](https://arxiv.org/abs/2008.09309) <!-- 08-20 -->

**Before 2020**

- [**OpenEDS: Open Eye Dataset** ![Paper][venue-arxiv]](https://arxiv.org/abs/1905.03702) <!-- 04-19 -->
- [**Embodied Hands: Modeling and Capturing Hands and Bodies Together** ![Paper][venue-tog]](https://doi.org/10.1145/3130800.3130883) <!-- 17 -->
- [**VINS-Mono: A Robust and Versatile Monocular Visual-Inertial State Estimator** ![Paper][venue-t--ro]](https://arxiv.org/abs/1708.03852) [![Star](https://img.shields.io/github/stars/HKUST-Aerial-Robotics/VINS-Mono.svg?style=social&label=Star)](https://github.com/HKUST-Aerial-Robotics/VINS-Mono) <!-- 08-17 -->
- [**ScanNet: Richly-Annotated 3D Reconstructions of Indoor Scenes** ![Paper][venue-cvpr]](https://arxiv.org/abs/1702.04405) [![Star](https://img.shields.io/github/stars/ScanNet/ScanNet.svg?style=social&label=Star)](https://github.com/ScanNet/ScanNet) <!-- 02-17 -->
- [**The EuRoC micro aerial vehicle datasets** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364915620033) <!-- 16 -->

<a name="sec-10-2"></a>

### 10.2. Entertainment

<p align="center">
  <img src="assets/figures/fig-10-5.jpg" width="60%" alt="Figure 10.5 — Spatial intelligence for entertainment as a real-time closed loop: sensor inputs feed world reconstruction, performance capture, a">
</p>
<p align="center"><sub><b>Figure 10.5.</b> Spatial intelligence for entertainment as a real-time closed loop: sensor inputs feed world reconstruction, performance capture, and content authoring, whose composited render is presented back to the user.</sub></p>

**2024**

- [**Animatable Gaussians: Learning Pose-dependent Gaussian Maps for High-fidelity Human Avatar Modeling** ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2024/html/Li_Animatable_Gaussians_Learning_Pose-dependent_Gaussian_Maps_for_High-fidelity_Human_Avatar_CVPR_2024_paper.html) [![Star](https://img.shields.io/github/stars/lizhe00/AnimatableGaussians.svg?style=social&label=Star)](https://github.com/lizhe00/AnimatableGaussians) <!-- 24 -->

**2023**

- [**Designing to Leverage Presence in VR Rhythm Games** ![Paper][venue-multimodal-technol-interact]](https://doi.org/10.3390/mti7020018) <!-- 23 -->
- [**GaussianAvatars: Photorealistic Head Avatars with Rigged 3D Gaussians** ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.02069) [![Star](https://img.shields.io/github/stars/ShenhanQian/GaussianAvatars.svg?style=social&label=Star)](https://github.com/ShenhanQian/GaussianAvatars) <!-- 12-23 -->
- [**3D Gaussian Splatting for Real-Time Radiance Field Rendering** ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->

**2022**

- [**Instant neural graphics primitives with a multiresolution hash encoding** ![Paper][venue-tog]](https://arxiv.org/abs/2201.05989) [![Star](https://img.shields.io/github/stars/NVlabs/instant-ngp.svg?style=social&label=Star)](https://github.com/NVlabs/instant-ngp) <!-- 01-22 -->

**2020**

- [**NeRF: representing scenes as neural radiance fields for view synthesis** ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**Before 2020**

- [**AMASS: Archive of Motion Capture As Surface Shapes** ![Paper][venue-iccv]](https://arxiv.org/abs/1904.03278) [![Star](https://img.shields.io/github/stars/nghorbani/moshpp.svg?style=social&label=Star)](https://github.com/nghorbani/moshpp) <!-- 04-19 -->
- [**Human3.6M: Large Scale Datasets and Predictive Methods for 3D Human Sensing in Natural Environments** ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2013.248) <!-- 14 -->

<a name="sec-11"></a>

## 11. Spatial Intelligence for Geo-spatial Systems

[Read Chapter 11](https://spatial-agi.github.io/read/chapter-11/) · [Chapter references](bib/chapters/11.md) · [本章中文清单](README.zh-CN.md#sec-11)

<a name="sec-11-1"></a>

### 11.1. Digital Twins

<p align="center">
  <img src="assets/figures/fig-11-1.jpg" width="72%" alt="Figure 11.1 — The digital twin as a closed loop around its physical asset: construction (T1) and modeling (T2) establish the replica, synchroniz">
</p>
<p align="center"><sub><b>Figure 11.1.</b> The digital twin as a closed loop around its physical asset: construction (T1) and modeling (T2) establish the replica, synchronization (T3) corrects its state from live observations, and forecasts drive decisions through a control path separate from the observation path.</sub></p>

**2025**

- [**Digital Twin Catalog: A Large-Scale Photorealistic 3D Object Digital Twin Dataset** ![Paper][venue-cvpr]](https://arxiv.org/abs/2504.08541) <!-- 04-25 -->

**2024**

- [**PhysGaussian: Physics-Integrated 3D Gaussians for Generative Dynamics** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr52733.2024.00420) [![Star](https://img.shields.io/github/stars/XPandora/PhysGaussian.svg?style=social&label=Star)](https://github.com/XPandora/PhysGaussian) <!-- 24 -->
- [**CityGaussianV2: Efficient and Geometrically Accurate Reconstruction for Large-Scale Scenes** ![Paper][venue-iclr]](https://arxiv.org/abs/2411.00771) [![Star](https://img.shields.io/github/stars/Linketic/CityGaussian.svg?style=social&label=Star)](https://github.com/Linketic/CityGaussian) <!-- 11-24 -->
- [**Automated Creation of Digital Cousins for Robust Policy Learning** ![Paper][venue-corl]](https://arxiv.org/abs/2410.07408) <!-- 10-24 -->
- [**URDFormer: A Pipeline for Constructing Articulated Simulation Environments from Real-World Images** ![Paper][venue-rss]](https://arxiv.org/abs/2405.11656) <!-- 05-24 -->
- [**2D Gaussian Splatting for Geometrically Accurate Radiance Fields** ![Paper][venue-siggraph]](https://arxiv.org/abs/2403.17888) [![Star](https://img.shields.io/github/stars/hbb1/2d-gaussian-splatting.svg?style=social&label=Star)](https://github.com/hbb1/2d-gaussian-splatting) <!-- 03-24 -->
- [**Reconciling Reality through Simulation: A Real-To-Sim-to-Real Approach for Robust Manipulation** ![Paper][venue-rss]](https://arxiv.org/abs/2403.03949) <!-- 03-24 -->

**2023**

- [**SuGaR: Surface-Aligned Gaussian Splatting for Efficient 3D Mesh Reconstruction and High-Quality Mesh Rendering** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.12775) [![Star](https://img.shields.io/github/stars/Anttwo/SuGaR.svg?style=social&label=Star)](https://github.com/Anttwo/SuGaR) <!-- 11-23 -->
- [**Neuralangelo: High-Fidelity Neural Surface Reconstruction** ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.03092) [![Star](https://img.shields.io/github/stars/NVlabs/neuralangelo.svg?style=social&label=Star)](https://github.com/NVlabs/neuralangelo) <!-- 06-23 -->
- [**PAC-NeRF: Physics Augmented Continuum Neural Radiance Fields for Geometry-Agnostic System Identification** ![Paper][venue-iclr]](https://arxiv.org/abs/2303.05512) <!-- 03-23 -->

**2021**

- [**Extracting Triangular 3D Models, Materials, and Lighting From Images** ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.12503) [![Star](https://img.shields.io/github/stars/NVlabs/nvdiffrec.svg?style=social&label=Star)](https://github.com/NVlabs/nvdiffrec) <!-- 11-21 -->
- [**Common Objects in 3D: Large-Scale Learning and Evaluation of Real-life 3D Category Reconstruction** ![Paper][venue-iccv]](https://arxiv.org/abs/2109.00512) [![Star](https://img.shields.io/github/stars/facebookresearch/co3d.svg?style=social&label=Star)](https://github.com/facebookresearch/co3d) <!-- 09-21 -->
- [**NeRFactor: neural factorization of shape and reflectance under an unknown illumination** ![Paper][venue-tog]](https://arxiv.org/abs/2106.01970) [![Star](https://img.shields.io/github/stars/google/nerfactor.svg?style=social&label=Star)](https://github.com/google/nerfactor) <!-- 06-21 -->

**Before 2020**

- [**Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations** ![Paper][venue-j-comput-phys]](https://doi.org/10.1016/j.jcp.2018.10.045) [![Star](https://img.shields.io/github/stars/maziarraissi/PINNs.svg?style=social&label=Star)](https://github.com/maziarraissi/PINNs) <!-- 19 -->
- [**DiffTaichi: Differentiable Programming for Physical Simulation** ![Paper][venue-iclr]](https://arxiv.org/abs/1910.00935) [![Star](https://img.shields.io/github/stars/taichi-dev/difftaichi.svg?style=social&label=Star)](https://github.com/taichi-dev/difftaichi) <!-- 10-19 -->
- [**Domain randomization for transferring deep neural networks from simulation to the real world** ![Paper][venue-iros]](https://doi.org/10.1109/iros.2017.8202133) <!-- 17 -->

<a name="sec-11-2"></a>

### 11.2. GeoAI

<p align="center">
  <img src="assets/figures/fig-11-5.jpg" width="60%" alt="Figure 11.5 — GeoAI as a data-to-decision loop: satellite, UAV, LiDAR, GNSS, and IoT observations feed alternative or combined CNN, transformer,">
</p>
<p align="center"><sub><b>Figure 11.5.</b> GeoAI as a data-to-decision loop: satellite, UAV, LiDAR, GNSS, and IoT observations feed alternative or combined CNN, transformer, and ensemble models, whose outputs serve six application domains and act back, through planning and policy, on the sensed world.</sub></p>

**2025**

- [**SegEarth-R1: Geospatial Pixel Reasoning via Large Language Model** ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.09644) [![Star](https://img.shields.io/github/stars/earth-insights/SegEarth-R1.svg?style=social&label=Star)](https://github.com/earth-insights/SegEarth-R1) <!-- 04-25 -->

**2024**

- [**Automated detection of sugarcane crop lines from UAV images using deep learning** ![Paper][venue-paper]](https://doi.org/10.1016/j.inpa.2023.04.001) <!-- 24 -->
- [**Hybrid deep learning and remote sensing for the delineation of artificial groundwater recharge zones** ![Paper][venue-paper]](https://doi.org/10.1016/j.ejrs.2024.02.006) <!-- 24 -->
- [**Implementation of a GEOAI model to assess the impact of agricultural land on the spatial distribution of PM2.5 concentration** ![Paper][venue-chemosphere]](https://doi.org/10.1016/j.chemosphere.2024.141438) <!-- 24 -->
- [**Applying deep learning to manage urban ecosystems in arid Abha, Saudi Arabia: Remote sensing-based modelling for ecological condition assessment and decision-making** ![Paper][venue-heliyon]](https://doi.org/10.1016/j.heliyon.2024.e25731) <!-- 24 -->
- [**Automated in-season rice crop mapping using Sentinel time-series data and Google Earth Engine: A case study in climate-risk prone Bangladesh** ![Paper][venue-paper]](https://doi.org/10.1016/j.jenvman.2023.119615) <!-- 24 -->
- [**Drainage ditch network extraction from lidar data using deep convolutional neural networks in a low relief landscape** ![Paper][venue-journal-of-hydrology]](https://doi.org/10.1016/j.jhydrol.2023.130591) <!-- 24 -->
- [**Predicting solar radiation in the urban area: A data-driven analysis for sustainable city planning using artificial neural networking** ![Paper][venue-paper]](https://doi.org/10.1016/j.scs.2023.105042) <!-- 24 -->
- [**A New Approach Based on Deep Neural Networks and Multisource Geospatial Data for Spatial Prediction of Groundwater Spring Potential** ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2024.3360337) <!-- 24 -->
- [**A novel reflectance transformation and convolutional neural network framework for generating bathymetric data for long rivers: A case study on the Bei River in South China** ![Paper][venue-jag]](https://doi.org/10.1016/j.jag.2024.103682) <!-- 24 -->
- [**Classifying forest cover and mapping forest fire susceptibility in Dak Nong province, Vietnam utilizing remote sensing and machine learning** ![Paper][venue-ecol-informatics]](https://doi.org/10.1016/j.ecoinf.2023.102392) <!-- 24 -->
- [**IODRNN - Incremental output decomposition for a valid traffic flow prediction with GNSS data** ![Paper][venue-eaai]](https://doi.org/10.1016/j.engappai.2023.107520) <!-- 24 -->
- [**SpatioTemporal Inference Network for Precipitation Nowcasting With Multimodal Fusion** ![Paper][venue-jstars]](https://doi.org/10.1109/JSTARS.2023.3321963) <!-- 24 -->
- [**Sustainable collaboration: Federated learning for environmentally conscious forest fire classification in Green Internet of Things (IoT)** ![Paper][venue-internet-things]](https://doi.org/10.1016/j.iot.2023.101013) <!-- 24 -->

**2023**

- [**Spatio-temporal multi-level attention crop mapping method using time-series SAR imagery** ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2023.11.016) <!-- 23 -->
- [**Long Short-Term Memory and Attention Models for Simulating Urban Densification** ![Paper][venue-paper]](https://doi.org/10.1016/j.scs.2023.104852) <!-- 23 -->
- [**Soil and satellite remote sensing variables importance using machine learning to predict cotton yield** ![Paper][venue-paper]](https://doi.org/10.1016/j.atech.2023.100292) <!-- 23 -->
- [**Multimodal deep learning for point cloud panoptic segmentation of railway environments** ![Paper][venue-autcon]](https://doi.org/10.1016/j.autcon.2023.104854) <!-- 23 -->
- [**Deep learning reveals rapid vegetation greening in changing climate from 1988 to 2018 on the Qinghai-Tibet Plateau** ![Paper][venue-ecological-indicators]](https://doi.org/10.1016/j.ecolind.2023.110020) <!-- 23 -->
- [**Improvement in crop mapping from satellite image time series by effectively supervising deep neural networks** ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2023.03.007) <!-- 23 -->
- [**Nationwide urban tree canopy mapping and coverage assessment in Brazil from high-resolution remote sensing images using deep learning** ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2023.02.007) <!-- 23 -->
- [**In-season and dynamic crop mapping using 3D convolution neural networks and sentinel-2 time series** ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2022.12.005) <!-- 23 -->
- [**A Multimodal Data Fusion and Deep Neural Networks Based Technique for Tea Yield Estimation in Pakistan Using Satellite Imagery** ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2023.3271410) <!-- 23 -->
- [**A spatiotemporal intelligent framework and experimental platform for urban digital twins** ![Paper][venue-vrih]](https://doi.org/10.1016/j.vrih.2022.08.018) <!-- 23 -->
- [**Automatic detection to inventory road slopes using open LiDAR point clouds** ![Paper][venue-jag]](https://doi.org/10.1016/j.jag.2023.103225) <!-- 23 -->
- [**Burned Area Mapping Using Unitemporal PlanetScope Imagery With a Deep Learning Based Approach** ![Paper][venue-jstars]](https://doi.org/10.1109/JSTARS.2022.3225070) <!-- 23 -->
- [**Combination of UAV and deep learning to estimate wheat yield at ripening stage: The potential of phenotypic features** ![Paper][venue-jag]](https://doi.org/10.1016/j.jag.2023.103494) <!-- 23 -->
- [**Drone Aided Thermal Mapping for Selective Irrigation of Localized Dry Spots** ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2023.3237546) <!-- 23 -->
- [**GeoChat: Grounded Large Vision-Language Model for Remote Sensing** ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.15826) [![Star](https://img.shields.io/github/stars/mbzuai-oryx/GeoChat.svg?style=social&label=Star)](https://github.com/mbzuai-oryx/GeoChat) <!-- 11-23 -->
- [**Climate Change Impact on Agricultural Land Suitability: An Interpretable Machine Learning-Based Eurasia Case Study** ![Paper][venue-ieee-access]](https://arxiv.org/abs/2310.15912) [![Star](https://img.shields.io/github/stars/makboard/ArableLandSuitability.svg?style=social&label=Star)](https://github.com/makboard/ArableLandSuitability) <!-- 10-23 -->
- [**Foundation Models for Generalist Geospatial Artificial Intelligence** ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.18660) [![Star](https://img.shields.io/github/stars/ClarkCGA/cloud-gap-filling-td.svg?style=social&label=Star)](https://github.com/ClarkCGA/cloud-gap-filling-td) <!-- 10-23 -->
- [**RemoteCLIP: A Vision Language Foundation Model for Remote Sensing** ![Paper][venue-tgrs]](https://arxiv.org/abs/2306.11029) [![Star](https://img.shields.io/github/stars/ChenDelong1999/RemoteCLIP.svg?style=social&label=Star)](https://github.com/ChenDelong1999/RemoteCLIP) <!-- 06-23 -->

**2022**

- [**Scale-MAE: A Scale-Aware Masked Autoencoder for Multiscale Geospatial Representation Learning** ![Paper][venue-iccv]](https://arxiv.org/abs/2212.14532) [![Star](https://img.shields.io/github/stars/bair-climate-initiative/scale-mae.svg?style=social&label=Star)](https://github.com/bair-climate-initiative/scale-mae) <!-- 12-22 -->
- [**SatMAE: Pre-training Transformers for Temporal and Multi-Spectral Satellite Imagery** ![Paper][venue-neurips]](https://arxiv.org/abs/2207.08051) [![Star](https://img.shields.io/github/stars/sustainlab-group/SatMAE.svg?style=social&label=Star)](https://github.com/sustainlab-group/SatMAE) <!-- 07-22 -->

<a name="sec-11-3"></a>

### 11.3. Aerospace Engineering

<p align="center">
  <img src="assets/figures/fig-11-12.jpg" width="72%" alt="Figure 11.12 — Aerospace spatial intelligence as a closed loop from onboard and ground sensing, through a perception–reasoning–decision core, to ">
</p>
<p align="center"><sub><b>Figure 11.12.</b> Aerospace spatial intelligence as a closed loop from onboard and ground sensing, through a perception–reasoning–decision core, to complementary pose, structural-semantic, planning, and surface-action outputs.</sub></p>

**2025**

- [**Enhanced Autonomous Navigation on the Perseverance Mars Rover** ![Paper][venue-paper]](https://doi.org/10.1109/tfr.2025.3636366) <!-- 25 -->
- [**A Large-Scale Synthetic Benchmark Dataset for Non-Cooperative Space Target Perception** ![Paper][venue-scientific-data]](https://doi.org/10.1038/s41597-025-06056-8) <!-- 25 -->
- [**Exploiting Diffusion Priors for Generalizable Few-Shot Satellite Image Semantic Segmentation** ![Paper][venue-remote-sensing]](https://doi.org/10.3390/rs17223706) <!-- 25 -->
- [**SpaceMind: An MCP-based Agent Architecture Fusing Large and Small Models for On-orbit Servicing** ![Paper][venue-paper]](https://doi.org/10.36227/techrxiv.176184709.92373655/v1) <!-- 25 -->
- [**Automatic Segmentation Annotation of Space Target Using Segment Anything Model and Object Detection Prompts** ![Paper][venue-taes]](https://doi.org/10.1109/TAES.2024.3512533) <!-- 25 -->
- [**Language Modeling and Retrieval-Augmented Generation for Integration in Space Operation Decision Support Tools** ![Paper][venue-paper]](https://doi.org/10.52202/083095-0016) <!-- 25 -->
- [**Question Answering over Knowledge Graphs for Explainable Satellite Scheduling** ![Paper][venue-j-aerosp-inf-syst]](https://doi.org/10.2514/1.i011531) <!-- 25 -->
- [**Large Language Models as Autonomous Spacecraft Operators in Kerbal Space Program** ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.19896) <!-- 05-25 -->
- [**Stereo Event-Based, 6-DOF Pose Tracking for Uncooperative Spacecraft** ![Paper][venue-tgrs]](https://arxiv.org/abs/2503.12732) [![Star](https://img.shields.io/github/stars/Zibin6/SE6PT.svg?style=social&label=Star)](https://github.com/Zibin6/SE6PT) <!-- 03-25 -->
- [**Fine-Tuned Language Models as Space Systems Controllers** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.16588) <!-- 01-25 -->
- [**Visual Language Models as Operator Agents in the Space Domain** ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.07802) <!-- 01-25 -->

**2023**

- [**SpaceGym: Discrete and Differential Games in Non-Cooperative Space Operations** ![Paper][venue-paper]](https://doi.org/10.1109/aero55745.2023.10115968) <!-- 23 -->
- [**Satellite Component Semantic Segmentation: Video Dataset and Real-Time Pyramid Attention and Decoupled Attention Network** ![Paper][venue-taes]](https://doi.org/10.1109/TAES.2023.3282608) <!-- 23 -->

**2022**

- [**3D Component Segmentation Network and Dataset for Non-Cooperative Spacecraft** ![Paper][venue-aerospace]](https://doi.org/10.3390/aerospace9050248) <!-- 22 -->
- [**CubeSat-CDT: A Cross-Domain Dataset for 6-DoF Trajectory Estimation of a Symmetric Spacecraft** ![Paper][venue-eccvw]](https://doi.org/10.1007/978-3-031-25056-9_8) <!-- 22 -->
- [**Robust Multi-Task Learning and Online Refinement for Spacecraft Pose Estimation across Domain Gap** ![Paper][venue-arxiv]](https://arxiv.org/abs/2203.04275) [![Star](https://img.shields.io/github/stars/tpark94/spnv2.svg?style=social&label=Star)](https://github.com/tpark94/spnv2) <!-- 03-22 -->

**2021**

- [**Spacecraft Recognition Leveraging Knowledge of Space Environment: Simulator, Dataset, Competition Design and Analysis** ![Paper][venue-paper]](https://doi.org/10.1109/icipc53495.2021.9620184) <!-- 21 -->
- [**SPEED+: Next-Generation Dataset for Spacecraft Pose Estimation across Domain Gap** ![Paper][venue-arxiv]](https://arxiv.org/abs/2110.03101) [![Star](https://img.shields.io/github/stars/tpark94/speedplusbaseline.svg?style=social&label=Star)](https://github.com/tpark94/speedplusbaseline) <!-- 10-21 -->

**Before 2020**

- [**Satellite Pose Estimation Challenge: Dataset, Competition Design, and Results** ![Paper][venue-taes]](https://arxiv.org/abs/1911.02050) <!-- 11-19 -->
- [**Two years of Visual Odometry on the Mars Exploration Rovers** ![Paper][venue-jfr]](https://doi.org/10.1002/rob.20184) <!-- 07 -->
- [**Design of the Remote Agent experiment for spacecraft autonomy** ![Paper][venue-paper]](https://doi.org/10.1109/aero.1998.687914) <!-- 98 -->

<a name="sec-12"></a>

## 12. Spatial Intelligence for Biomedicine and Natural Sciences

[Read Chapter 12](https://spatial-agi.github.io/read/chapter-12/) · [Chapter references](bib/chapters/12.md) · [本章中文清单](README.zh-CN.md#sec-12)

<a name="sec-12-1"></a>

### 12.1. Medicine and Clinical Healthcare

<p align="center">
  <img src="assets/figures/fig-12-1.jpg" width="72%" alt="Figure 12.1 — Clinical spatial intelligence with two connected information paths: acquired observations support anatomical perception and patien">
</p>
<p align="center"><sub><b>Figure 12.1.</b> Clinical spatial intelligence with two connected information paths: acquired observations support anatomical perception and patient-specific planning, while live imaging and tracking update the alignment used for guided intervention.</sub></p>

**2023**

- [**SegVol: Universal and Interactive Volumetric Medical Image Segmentation** ![Paper][venue-neurips]](https://arxiv.org/abs/2311.13385) [![Star](https://img.shields.io/github/stars/BAAI-DCAI/SegVol.svg?style=social&label=Star)](https://github.com/BAAI-DCAI/SegVol) <!-- 11-23 -->
- [**SAM-Med3D: Towards General-Purpose Segmentation Models for Volumetric Medical Images** ![Paper][venue-eccvw]](https://arxiv.org/abs/2310.15161) [![Star](https://img.shields.io/github/stars/uni-medical/SAM-Med3D.svg?style=social&label=Star)](https://github.com/uni-medical/SAM-Med3D) <!-- 10-23 -->
- [**Segment Anything in Medical Images** ![Paper][venue-arxiv]](https://arxiv.org/abs/2304.12306) [![Star](https://img.shields.io/github/stars/bowang-lab/MedSAM.svg?style=social&label=Star)](https://github.com/bowang-lab/MedSAM) <!-- 04-23 -->

**2022**

- [**MONAI: An open-source framework for deep learning in healthcare** ![Paper][venue-arxiv]](https://arxiv.org/abs/2211.02701) [![Star](https://img.shields.io/github/stars/Project-MONAI/MONAI.svg?style=social&label=Star)](https://github.com/Project-MONAI/MONAI) <!-- 11-22 -->
- [**NAF: Neural Attenuation Fields for Sparse-View CBCT Reconstruction** ![Paper][venue-miccai]](https://arxiv.org/abs/2209.14540) [![Star](https://img.shields.io/github/stars/Ruyi-Zha/naf_cbct.svg?style=social&label=Star)](https://github.com/Ruyi-Zha/naf_cbct) <!-- 09-22 -->
- [**TotalSegmentator: robust segmentation of 104 anatomical structures in CT images** ![Paper][venue-arxiv]](https://arxiv.org/abs/2208.05868) [![Star](https://img.shields.io/github/stars/wasserth/TotalSegmentator.svg?style=social&label=Star)](https://github.com/wasserth/TotalSegmentator) <!-- 08-22 -->
- [**AMOS: A Large-Scale Abdominal Multi-Organ Benchmark for Versatile Medical Image Segmentation** ![Paper][venue-neurips]](https://arxiv.org/abs/2206.08023) [![Star](https://img.shields.io/github/stars/JiYuanFeng/AMOS.svg?style=social&label=Star)](https://github.com/JiYuanFeng/AMOS) <!-- 06-22 -->
- [**Neural Rendering for Stereo 3D Reconstruction of Deformable Tissues in Robotic Surgery** ![Paper][venue-miccai]](https://arxiv.org/abs/2206.15255) [![Star](https://img.shields.io/github/stars/med-air/EndoNeRF.svg?style=social&label=Star)](https://github.com/med-air/EndoNeRF) <!-- 06-22 -->

**2021**

- [**nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation** ![Paper][venue-nature-methods]](https://doi.org/10.1038/s41592-020-01008-z) [![Star](https://img.shields.io/github/stars/MIC-DKFZ/nnUNet.svg?style=social&label=Star)](https://github.com/MIC-DKFZ/nnUNet) <!-- 21 -->
- [**TransMorph: Transformer for unsupervised medical image registration** ![Paper][venue-media]](https://arxiv.org/abs/2111.10480) [![Star](https://img.shields.io/github/stars/junyuchen245/TransMorph_Transformer_for_Medical_Image_Registration.svg?style=social&label=Star)](https://github.com/junyuchen245/TransMorph_Transformer_for_Medical_Image_Registration) <!-- 11-21 -->
- [**UNETR: Transformers for 3D Medical Image Segmentation** ![Paper][venue-wacv]](https://arxiv.org/abs/2103.10504) <!-- 03-21 -->
- [**A deep-learning approach for direct whole-heart mesh reconstruction** ![Paper][venue-media]](https://arxiv.org/abs/2102.07899) [![Star](https://img.shields.io/github/stars/fkong7/MeshDeformNet.svg?style=social&label=Star)](https://github.com/fkong7/MeshDeformNet) <!-- 02-21 -->

**2020**

- [**Voxel2Mesh: 3D Mesh Model Generation from Volumetric Data** ![Paper][venue-miccai]](https://doi.org/10.1007/978-3-030-59719-1_30) [![Star](https://img.shields.io/github/stars/cvlab-epfl/voxel2mesh.svg?style=social&label=Star)](https://github.com/cvlab-epfl/voxel2mesh) <!-- 20 -->

**Before 2020**

- [**The state of the art in kidney and kidney tumor segmentation in contrast-enhanced CT imaging: Results of the KiTS19 challenge** ![Paper][venue-media]](https://arxiv.org/abs/1912.01054) [![Star](https://img.shields.io/github/stars/neheller/kits19.svg?style=social&label=Star)](https://github.com/neheller/kits19) <!-- 12-19 -->
- [**VoxelMorph: A Learning Framework for Deformable Medical Image Registration** ![Paper][venue-tmi]](https://arxiv.org/abs/1809.05231) [![Star](https://img.shields.io/github/stars/voxelmorph/voxelmorph.svg?style=social&label=Star)](https://github.com/voxelmorph/voxelmorph) <!-- 09-18 -->
- [**V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation** ![Paper][venue-3dv]](https://arxiv.org/abs/1606.04797) [![Star](https://img.shields.io/github/stars/faustomilletari/VNet.svg?style=social&label=Star)](https://github.com/faustomilletari/VNet) <!-- 06-16 -->

<a name="sec-12-2"></a>

### 12.2. Natural Science

<p align="center">
  <img src="assets/figures/fig-12-5.jpg" width="60%" alt="Figure 12.5 — Spatial intelligence across physics, chemistry, and life science (columns), each repeating the same capability triad (rows).">
</p>
<p align="center"><sub><b>Figure 12.5.</b> Spatial intelligence across physics, chemistry, and life science (columns), each repeating the same capability triad (rows).</sub></p>

**2024**

- [**Accurate structure prediction of biomolecular interactions with AlphaFold 3** ![Paper][venue-nature]](https://doi.org/10.1038/s41586-024-07487-w) [![Star](https://img.shields.io/github/stars/google-deepmind/alphafold3.svg?style=social&label=Star)](https://github.com/google-deepmind/alphafold3) <!-- 24 -->

**2023**

- [**De novo design of protein structure and function with RFdiffusion** ![Paper][venue-nature]](https://doi.org/10.1038/s41586-023-06415-8) [![Star](https://img.shields.io/github/stars/RosettaCommons/RFdiffusion.svg?style=social&label=Star)](https://github.com/RosettaCommons/RFdiffusion) <!-- 23 -->
- [**MatterGen: a generative model for inorganic materials design** ![Paper][venue-nature]](https://arxiv.org/abs/2312.03687) [![Star](https://img.shields.io/github/stars/janosh/pymatviz.svg?style=social&label=Star)](https://github.com/janosh/pymatviz) <!-- 12-23 -->
- [**Crystal Structure Prediction by Joint Equivariant Diffusion** ![Paper][venue-neurips]](https://arxiv.org/abs/2309.04475) [![Star](https://img.shields.io/github/stars/jiaor17/DiffCSP.svg?style=social&label=Star)](https://github.com/jiaor17/DiffCSP) <!-- 07-23 -->

**2022**

- [**Robust deep learning based protein sequence design using ProteinMPNN** ![Paper][venue-paper]](https://doi.org/10.1101/2022.06.03.494563) [![Star](https://img.shields.io/github/stars/dauparas/ProteinMPNN.svg?style=social&label=Star)](https://github.com/dauparas/ProteinMPNN) <!-- 22 -->
- [**A universal graph deep learning interatomic potential for the periodic table** ![Paper][venue-nature-computational-science]](https://doi.org/10.1038/s43588-022-00349-3) [![Star](https://img.shields.io/github/stars/materialyzeai/m3gnet.svg?style=social&label=Star)](https://github.com/materialyzeai/m3gnet) <!-- 22 -->
- [**SE(3)-Equivariant Graph Neural Networks for Data-Efficient and Accurate Interatomic Potentials** ![Paper][venue-paper]](https://doi.org/10.21203/rs.3.rs-244137/v1) <!-- 22 -->
- [**DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking** ![Paper][venue-iclr]](https://arxiv.org/abs/2210.01776) [![Star](https://img.shields.io/github/stars/gcorso/DiffDock.svg?style=social&label=Star)](https://github.com/gcorso/DiffDock) <!-- 10-22 -->
- [**Torsional Diffusion for Molecular Conformer Generation** ![Paper][venue-neurips]](https://arxiv.org/abs/2206.01729) [![Star](https://img.shields.io/github/stars/gcorso/torsional-diffusion.svg?style=social&label=Star)](https://github.com/gcorso/torsional-diffusion) <!-- 06-22 -->
- [**Learning Local Equivariant Representations for Large-Scale Atomistic Dynamics** ![Paper][venue-arxiv]](https://arxiv.org/abs/2204.05249) [![Star](https://img.shields.io/github/stars/mir-group/allegro.svg?style=social&label=Star)](https://github.com/mir-group/allegro) <!-- 04-22 -->
- [**Equivariant Diffusion for Molecule Generation in 3D** ![Paper][venue-icml]](https://arxiv.org/abs/2203.17003) [![Star](https://img.shields.io/github/stars/ehoogeboom/e3_diffusion_for_molecules.svg?style=social&label=Star)](https://github.com/ehoogeboom/e3_diffusion_for_molecules) <!-- 03-22 -->
- [**GeoDiff: A Geometric Diffusion Model for Molecular Conformation Generation** ![Paper][venue-iclr]](https://arxiv.org/abs/2203.02923) [![Star](https://img.shields.io/github/stars/MinkaiXu/GeoDiff.svg?style=social&label=Star)](https://github.com/MinkaiXu/GeoDiff) <!-- 03-22 -->
- [**EquiBind: Geometric Deep Learning for Drug Binding Structure Prediction** ![Paper][venue-icml]](https://arxiv.org/abs/2202.05146) [![Star](https://img.shields.io/github/stars/HannesStark/EquiBind.svg?style=social&label=Star)](https://github.com/HannesStark/EquiBind) <!-- 02-22 -->

**2021**

- [**CryoDRGN: reconstruction of heterogeneous cryo-EM structures using neural networks** ![Paper][venue-nature-methods]](https://doi.org/10.1038/s41592-020-01049-4) <!-- 21 -->
- [**Crystal Diffusion Variational Autoencoder for Periodic Material Generation** ![Paper][venue-iclr]](https://arxiv.org/abs/2110.06197) [![Star](https://img.shields.io/github/stars/txie-93/cdvae.svg?style=social&label=Star)](https://github.com/txie-93/cdvae) <!-- 10-21 -->
- [**Equivariant message passing for the prediction of tensorial properties and molecular spectra** ![Paper][venue-icml]](https://arxiv.org/abs/2102.03150) <!-- 02-21 -->

**2020**

- [**Learning Mesh-Based Simulation with Graph Networks** ![Paper][venue-iclr]](https://arxiv.org/abs/2010.03409) [![Star](https://img.shields.io/github/stars/google-deepmind/deepmind-research.svg?style=social&label=Star)](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) <!-- 10-20 -->
- [**Fourier Neural Operator for Parametric Partial Differential Equations** ![Paper][venue-iclr]](https://arxiv.org/abs/2010.08895) <!-- 10-20 -->
- [**Implicit Neural Representations with Periodic Activation Functions** ![Paper][venue-neurips]](https://arxiv.org/abs/2006.09661) [![Star](https://img.shields.io/github/stars/vsitzmann/siren.svg?style=social&label=Star)](https://github.com/vsitzmann/siren) <!-- 06-20 -->
- [**Directional Message Passing for Molecular Graphs** ![Paper][venue-iclr]](https://arxiv.org/abs/2003.03123) [![Star](https://img.shields.io/github/stars/gasteigerjo/dimenet.svg?style=social&label=Star)](https://github.com/gasteigerjo/dimenet) <!-- 03-20 -->
- [**Learning to Simulate Complex Physics with Graph Networks** ![Paper][venue-icml]](https://arxiv.org/abs/2002.09405) [![Star](https://img.shields.io/github/stars/google-deepmind/deepmind-research.svg?style=social&label=Star)](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) <!-- 02-20 -->

**Before 2020**

- [**Hamiltonian Neural Networks** ![Paper][venue-neurips]](https://arxiv.org/abs/1906.01563) [![Star](https://img.shields.io/github/stars/greydanus/hamiltonian-nn.svg?style=social&label=Star)](https://github.com/greydanus/hamiltonian-nn) <!-- 06-19 -->
- [**MoleculeNet: a benchmark for molecular machine learning** ![Paper][venue-paper]](https://doi.org/10.1039/c7sc02664a) [![Star](https://img.shields.io/github/stars/deepchem/deepchem.svg?style=social&label=Star)](https://github.com/deepchem/deepchem/tree/master/deepchem/molnet) <!-- 18 -->
- [**Neural Ordinary Differential Equations** ![Paper][venue-neurips]](https://arxiv.org/abs/1806.07366) [![Star](https://img.shields.io/github/stars/rtqichen/torchdiffeq.svg?style=social&label=Star)](https://github.com/rtqichen/torchdiffeq) <!-- 06-18 -->
- [**SchNet: A continuous-filter convolutional neural network for modeling quantum interactions** ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2017/hash/303ed4c69846ab36c2904d3ba8573050-Abstract.html) [![Star](https://img.shields.io/github/stars/atomistic-machine-learning/schnetpack.svg?style=social&label=Star)](https://github.com/atomistic-machine-learning/schnetpack) <!-- 17 -->

<a name="sec-13"></a>

## 13. Spatial Intelligence for Intelligent Assistance

[Read Chapter 13](https://spatial-agi.github.io/read/chapter-13/) · [Chapter references](bib/chapters/13.md) · [本章中文清单](README.zh-CN.md#sec-13)

<a name="sec-13-2"></a>

### 13.2. System Overview

<p align="center">
  <img src="assets/figures/fig-13-1.jpg" width="86%" alt="Figure 13.1 — An assistant links each new observation to a persistent memory of rooms, objects and people.">
</p>
<p align="center"><sub><b>Figure 13.1.</b> An assistant links each new observation to a persistent memory of rooms, objects and people.</sub></p>

**2025**

- [**EMMOE: A Comprehensive Benchmark for Embodied Mobile Manipulation in Open Environments** ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.08604) [![Star](https://img.shields.io/github/stars/silence143/EMMOE.svg?style=social&label=Star)](https://github.com/silence143/EMMOE) <!-- 03-25 -->

<a name="sec-13-3"></a>

### 13.3. Pivotal Task-1: Managing the Physical Environment

<p align="center">
  <img src="assets/figures/fig-13-2.jpg" width="86%" alt="Figure 13.2 — The assistant uses the same home map to find an object and to decide where it belongs.">
</p>
<p align="center"><sub><b>Figure 13.2.</b> The assistant uses the same home map to find an object and to decide where it belongs.</sub></p>

**2024**

- [**OpenEQA: Embodied Question Answering in the Era of Foundation Models** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.01560) [![Star](https://img.shields.io/github/stars/facebookresearch/open-eqa.svg?style=social&label=Star)](https://github.com/facebookresearch/open-eqa) <!-- 24 -->
- [**ConceptGraphs: Open-Vocabulary 3D Scene Graphs for Perception and Planning** ![Paper][venue-icra]](https://doi.org/10.1109/icra57147.2024.10610243) [![Star](https://img.shields.io/github/stars/concept-graphs/concept-graphs.svg?style=social&label=Star)](https://github.com/concept-graphs/concept-graphs) <!-- 24 -->
- [**π₀: A Vision-Language-Action Flow Model for General Robot Control** ![Paper][venue-rss]](https://arxiv.org/abs/2410.24164) [![Star](https://img.shields.io/github/stars/Physical-Intelligence/openpi.svg?style=social&label=Star)](https://github.com/Physical-Intelligence/openpi) <!-- 10-24 -->
- [**OpenVLA: An Open-Source Vision-Language-Action Model** ![Paper][venue-corl]](https://arxiv.org/abs/2406.09246) [![Star](https://img.shields.io/github/stars/openvla/openvla.svg?style=social&label=Star)](https://github.com/openvla/openvla) <!-- 06-24 -->
- [**OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics** ![Paper][venue-arxiv]](https://arxiv.org/abs/2401.12202) [![Star](https://img.shields.io/github/stars/ok-robot/ok-robot.svg?style=social&label=Star)](https://github.com/ok-robot/ok-robot) <!-- 01-24 -->
- [**Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation** ![Paper][venue-corl]](https://arxiv.org/abs/2401.02117) [![Star](https://img.shields.io/github/stars/MarkFzp/mobile-aloha.svg?style=social&label=Star)](https://github.com/MarkFzp/mobile-aloha) <!-- 01-24 -->

**2023**

- [**HomeRobot: Open-Vocabulary Mobile Manipulation** ![Paper][venue-corl]](https://arxiv.org/abs/2306.11565) [![Star](https://img.shields.io/github/stars/facebookresearch/home-robot.svg?style=social&label=Star)](https://github.com/facebookresearch/home-robot) <!-- 06-23 -->
- [**TidyBot: personalized robot assistance with large language models** ![Paper][venue-autonomous-robots]](https://arxiv.org/abs/2305.05658) [![Star](https://img.shields.io/github/stars/jimmyyhwu/tidybot.svg?style=social&label=Star)](https://github.com/jimmyyhwu/tidybot) <!-- 05-23 -->
- [**ConceptFusion: Open-set multimodal 3D mapping** ![Paper][venue-rss]](https://arxiv.org/abs/2302.07241) [![Star](https://img.shields.io/github/stars/concept-fusion/concept-fusion.svg?style=social&label=Star)](https://github.com/concept-fusion/concept-fusion) <!-- 02-23 -->

**2022**

- [**TIDEE: Tidying Up Novel Rooms Using Visuo-Semantic Commonsense Priors** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-19842-7_28) [![Star](https://img.shields.io/github/stars/GabeSarch/TIDEE.svg?style=social&label=Star)](https://github.com/GabeSarch/TIDEE) <!-- 22 -->
- [**Housekeep: Tidying Virtual Households Using Commonsense Reasoning** ![Paper][venue-eccv]](https://arxiv.org/abs/2205.10712) [![Star](https://img.shields.io/github/stars/yashkant/housekeep.svg?style=social&label=Star)](https://github.com/yashkant/housekeep) <!-- 05-22 -->
- [**Hydra: A Real-time Spatial Perception System for 3D Scene Graph Construction and Optimization** ![Paper][venue-rss]](https://arxiv.org/abs/2201.13360) [![Star](https://img.shields.io/github/stars/MIT-SPARK/Hydra.svg?style=social&label=Star)](https://github.com/MIT-SPARK/Hydra) <!-- 01-22 -->

**2021**

- [**Visual Room Rearrangement** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr46437.2021.00586) [![Star](https://img.shields.io/github/stars/allenai/ai2thor-rearrangement.svg?style=social&label=Star)](https://github.com/allenai/ai2thor-rearrangement) <!-- 21 -->
- [**Ego4D: Around the World in 3, 000 Hours of Egocentric Video** ![Paper][venue-cvpr]](https://arxiv.org/abs/2110.07058) [![Star](https://img.shields.io/github/stars/facebookresearch/Ego4d.svg?style=social&label=Star)](https://github.com/facebookresearch/Ego4d) <!-- 10-21 -->

**2020**

- [**Rearrangement: A Challenge for Embodied AI** ![Paper][venue-arxiv]](https://arxiv.org/abs/2011.01975) <!-- 11-20 -->
- [**Object Goal Navigation using Goal-Oriented Semantic Exploration** ![Paper][venue-neurips]](https://arxiv.org/abs/2007.00643) [![Star](https://img.shields.io/github/stars/devendrachaplot/Object-Goal-Navigation.svg?style=social&label=Star)](https://github.com/devendrachaplot/Object-Goal-Navigation) <!-- 07-20 -->

**Before 2020**

- [**3D Scene Graph: A Structure for Unified Semantics, 3D Space, and Camera** ![Paper][venue-iccv]](https://arxiv.org/abs/1910.02527) [![Star](https://img.shields.io/github/stars/StanfordVL/3DSceneGraph.svg?style=social&label=Star)](https://github.com/StanfordVL/3DSceneGraph) <!-- 10-19 -->
- [**Embodied Question Answering** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00008) [![Star](https://img.shields.io/github/stars/facebookresearch/EmbodiedQA.svg?style=social&label=Star)](https://github.com/facebookresearch/EmbodiedQA) <!-- 18 -->

<a name="sec-13-4"></a>

### 13.4. Pivotal Task-2: Co-habiting and Collaborating

<p align="center">
  <img src="assets/figures/fig-13-3.jpg" width="86%" alt="Figure 13.3 — A handover depends on the other person’s viewpoint, reach and preferred distance.">
</p>
<p align="center"><sub><b>Figure 13.3.</b> A handover depends on the other person’s viewpoint, reach and preferred distance.</sub></p>

**2025**

- [**An Embodied AR Navigation Agent: Integrating BIM with Retrieval-Augmented Generation for Language Guidance** ![Paper][venue-ismar]](https://arxiv.org/abs/2508.16602) <!-- 08-25 -->

**2024**

- [**SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12168) <!-- 01-24 -->

**2023**

- [**PIT: Progressive Interaction Transformer for Pedestrian Crossing Intention Prediction** ![Paper][venue-paper]](https://doi.org/10.1109/tits.2023.3309309) <!-- 23 -->

**2022**

- [**Socially CompliAnt Navigation Dataset (SCAND): A Large-Scale Dataset of Demonstrations for Social Navigation** ![Paper][venue-ra--l]](https://doi.org/10.1109/lra.2022.3184025) <!-- 22 -->

**2021**

- [**TEACh: Task-Driven Embodied Agents That Chat** ![Paper][venue-aaai]](https://arxiv.org/abs/2110.00534) [![Star](https://img.shields.io/github/stars/alexa/teach.svg?style=social&label=Star)](https://github.com/alexa/teach) <!-- 10-21 -->
- [**Ego4D: Around the World in 3, 000 Hours of Egocentric Video** ![Paper][venue-cvpr]](https://arxiv.org/abs/2110.07058) [![Star](https://img.shields.io/github/stars/facebookresearch/Ego4d.svg?style=social&label=Star)](https://github.com/facebookresearch/Ego4d) <!-- 10-21 -->

**2020**

- [**ReferIt3D: Neural Listeners for Fine-Grained 3D Object Identification in Real-World Scenes** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58452-8_25) [![Star](https://img.shields.io/github/stars/referit3d/referit3d.svg?style=social&label=Star)](https://github.com/referit3d/referit3d) <!-- 20 -->

**Before 2020**

- [**Crowd-Robot Interaction: Crowd-Aware Robot Navigation With Attention-Based Deep Reinforcement Learning** ![Paper][venue-icra]](https://doi.org/10.1109/icra.2019.8794134) [![Star](https://img.shields.io/github/stars/vita-epfl/CrowdNav.svg?style=social&label=Star)](https://github.com/vita-epfl/CrowdNav) <!-- 19 -->
- [**ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks** ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.01734) [![Star](https://img.shields.io/github/stars/askforalfred/alfred.svg?style=social&label=Star)](https://github.com/askforalfred/alfred) <!-- 12-19 -->
- [**ScanRefer: 3D Object Localization in RGB-D Scans using Natural Language** ![Paper][venue-eccv]](https://arxiv.org/abs/1912.08830) [![Star](https://img.shields.io/github/stars/daveredrum/ScanRefer.svg?style=social&label=Star)](https://github.com/daveredrum/ScanRefer) <!-- 12-19 -->
- [**Shared autonomy via hindsight optimization for teleoperation and teaming** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364918776060) <!-- 18 -->
- [**Vision-and-Language Navigation: Interpreting visually-grounded navigation instructions in real environments** ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.07280) [![Star](https://img.shields.io/github/stars/peteanderson80/Matterport3DSimulator.svg?style=social&label=Star)](https://github.com/peteanderson80/Matterport3DSimulator) <!-- 11-17 -->
- [**Social LSTM: Human Trajectory Prediction in Crowded Spaces** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2016.110) <!-- 16 -->
- [**Legibility and predictability of robot motion** ![Paper][venue-paper]](https://doi.org/10.1109/HRI.2013.6483603) <!-- 13 -->
- [**A policy-blending formalism for shared control** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364913490324) <!-- 13 -->
- [**Towards Seamless Human-Robot Handovers** ![Paper][venue-paper]](https://doi.org/10.5898/JHRI.2.1.Strabala) <!-- 13 -->
- [**Unfreezing the robot: Navigation in dense, interacting crowds** ![Paper][venue-iros]](https://doi.org/10.1109/iros.2010.5654369) <!-- 10 -->
- [**Social force model for pedestrian dynamics** ![Paper][venue-paper]](https://doi.org/10.1103/physreve.51.4282) <!-- 95 -->
- [**The Hidden Dimension** ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780385084765) <!-- 66 -->

<a name="sec-13-5"></a>

### 13.5. Pivotal Task-3: Empowering Vulnerable Users

<p align="center">
  <img src="assets/figures/fig-13-4.jpg" width="86%" alt="Figure 13.4 — The same scene calls for different guidance depending on the user’s goals, access needs and consent.">
</p>
<p align="center"><sub><b>Figure 13.4.</b> The same scene calls for different guidance depending on the user’s goals, access needs and consent.</sub></p>

**2024**

- [**OpenEQA: Embodied Question Answering in the Era of Foundation Models** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.01560) [![Star](https://img.shields.io/github/stars/facebookresearch/open-eqa.svg?style=social&label=Star)](https://github.com/facebookresearch/open-eqa) <!-- 24 -->

**2022**

- [**The Design of Stretch: A Compact, Lightweight Mobile Manipulator for Indoor Human Environments** ![Paper][venue-icra]](https://doi.org/10.1109/icra46639.2022.9811922) <!-- 22 -->

**2020**

- [**Assistive Gym: A Physics Simulation Framework for Assistive Robotics** ![Paper][venue-icra]](https://doi.org/10.1109/icra40945.2020.9197411) [![Star](https://img.shields.io/github/stars/Healthcare-Robotics/assistive-gym.svg?style=social&label=Star)](https://github.com/Healthcare-Robotics/assistive-gym) <!-- 20 -->

**Before 2020**

- [**Towards Robotic Feeding: Role of Haptics in Fork-Based Food Manipulation** ![Paper][venue-ra--l]](https://doi.org/10.1109/lra.2019.2894592) <!-- 19 -->
- [**VizWiz Grand Challenge: Answering Visual Questions from Blind People** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00380) <!-- 18 -->
- [**A Decision-Theoretic Approach for the Collaborative Control of a Smart Wheelchair** ![Paper][venue-paper]](https://doi.org/10.1007/s12369-017-0434-7) <!-- 18 -->
- [**NavCog: A Navigational Cognitive Assistant for the Blind** ![Paper][venue-paper]](https://doi.org/10.1145/2935334.2935361) <!-- 16 -->
- [**CASAS: A Smart Home in a Box** ![Paper][venue-paper]](https://doi.org/10.1109/mc.2012.328) <!-- 13 -->
- [**Robots for humanity: using assistive robotics to empower people with disabilities** ![Paper][venue-paper]](https://doi.org/10.1109/mra.2012.2229950) <!-- 13 -->
- [**VizWiz: nearly real-time answers to visual questions** ![Paper][venue-paper]](https://doi.org/10.1145/1866029.1866080) <!-- 10 -->
- [**Evaluation of a threshold-based tri-axial accelerometer fall detection algorithm** ![Paper][venue-paper]](https://doi.org/10.1016/j.gaitpost.2006.09.012) <!-- 07 -->
- [**Smart wheelchairs: A literature review** ![Paper][venue-paper]](https://doi.org/10.1682/jrrd.2004.08.0101) <!-- 05 -->
- [**An experimental system for auditory image representations** ![Paper][venue-paper]](https://doi.org/10.1109/10.121642) <!-- 92 -->

<a name="sec-13-7"></a>

### 13.7. Challenges

**2026**

- [**EmbodiedGovBench: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems** ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.11174) [![Star](https://img.shields.io/github/stars/s20sc/embodied-gov-bench.svg?style=social&label=Star)](https://github.com/s20sc/embodied-gov-bench) <!-- 04-26 -->

<a name="sec-14"></a>

## 14. Spatial Intelligence for Others

[Read Chapter 14](https://spatial-agi.github.io/read/chapter-14/) · [Chapter references](bib/chapters/14.md) · [本章中文清单](README.zh-CN.md#sec-14)

<a name="sec-14-1"></a>

### 14.1. Architecture, Engineering, and Construction

<p align="center">
  <img src="assets/figures/fig-14-1.jpg" width="78%" alt="Figure 14.1 — Registering site scans to a building information model for progress monitoring and inspection.">
</p>
<p align="center"><sub><b>Figure 14.1.</b> Registering site scans to a building information model for progress monitoring and inspection.</sub></p>

**2022**

- [**Connecting the Dots: Floorplan Reconstruction Using Two-Level Queries** ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.15658) [![Star](https://img.shields.io/github/stars/ywyue/RoomFormer.svg?style=social&label=Star)](https://github.com/ywyue/RoomFormer) <!-- 11-22 -->

**2020**

- [**Structured3D: A Large Photo-Realistic Dataset for Structured 3D Modeling** ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58545-7_30) [![Star](https://img.shields.io/github/stars/bertjiazheng/Structured3D.svg?style=social&label=Star)](https://github.com/bertjiazheng/Structured3D) <!-- 20 -->

**Before 2020**

- [**Mobile robotic fabrication at 1:1 scale: the In situ Fabricator** ![Paper][venue-paper]](https://doi.org/10.1007/s41693-017-0003-5) <!-- 17 -->
- [**Deep Learning‐Based Crack Damage Detection Using Convolutional Neural Networks** ![Paper][venue-paper]](https://doi.org/10.1111/mice.12263) <!-- 17 -->
- [**ScanNet: Richly-Annotated 3D Reconstructions of Indoor Scenes** ![Paper][venue-cvpr]](https://arxiv.org/abs/1702.04405) [![Star](https://img.shields.io/github/stars/ScanNet/ScanNet.svg?style=social&label=Star)](https://github.com/ScanNet/ScanNet) <!-- 02-17 -->
- [**3D Semantic Parsing of Large-Scale Indoor Spaces** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2016.170) <!-- 16 -->
- [**Automated Progress Monitoring Using Unordered Daily Construction Photographs and IFC-Based Building Information Models** ![Paper][venue-paper]](https://doi.org/10.1061/%28asce%29cp.1943-5487.0000205) <!-- 15 -->

<a name="sec-14-2"></a>

### 14.2. Sports Analytics and Performance

<p align="center">
  <img src="assets/figures/fig-14-2.jpg" width="78%" alt="Figure 14.2 — Player and ball tracking, multi-view pose estimation and tactical analysis on the playing field.">
</p>
<p align="center"><sub><b>Figure 14.2.</b> Player and ball tracking, multi-view pose estimation and tactical analysis on the playing field.</sub></p>

**2023**

- [**OpenCap: Human movement dynamics from smartphone videos** ![Paper][venue-plos-comp.-biol.]](https://doi.org/10.1371/journal.pcbi.1011462) [![Star](https://img.shields.io/github/stars/opencap-org/opencap-core.svg?style=social&label=Star)](https://github.com/opencap-org/opencap-core) <!-- 23 -->
- [**SportsMOT: A Large Multi-Object Tracking Dataset in Multiple Sports Scenes** ![Paper][venue-iccv]](https://arxiv.org/abs/2304.05170) [![Star](https://img.shields.io/github/stars/MCG-NJU/SportsMOT.svg?style=social&label=Star)](https://github.com/MCG-NJU/SportsMOT) <!-- 04-23 -->

**2022**

- [**SoccerNet-Tracking: Multiple Object Tracking Dataset and Benchmark in Soccer Videos** ![Paper][venue-cvprw]](https://arxiv.org/abs/2204.06918) [![Star](https://img.shields.io/github/stars/SoccerNet/sn-tracking.svg?style=social&label=Star)](https://github.com/SoccerNet/sn-tracking) <!-- 04-22 -->

**Before 2020**

- [**Learnable Triangulation of Human Pose** ![Paper][venue-iccv]](https://doi.org/10.1109/iccv.2019.00781) [![Star](https://img.shields.io/github/stars/karfly/learnable-triangulation-pytorch.svg?style=social&label=Star)](https://github.com/karfly/learnable-triangulation-pytorch) <!-- 19 -->
- [**Decomposing the Immeasurable Sport: A Deep Learning Expected Possession Value Framework for Soccer** ![Paper][venue-paper]](https://www.sloansportsconference.com/research-papers/decomposing-the-immeasurable-sport-a-deep-learning-expected-possession-value-framework-for-soccer) <!-- 19 -->
- [**Diverse Generation for Multi-Agent Sports Games** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2019.00474) <!-- 19 -->
- [**Optimizing Through Learned Errors for Accurate Sports Field Registration** ![Paper][venue-wacv]](https://arxiv.org/abs/1909.08034) [![Star](https://img.shields.io/github/stars/vcg-uvic/sportsfield_release.svg?style=social&label=Star)](https://github.com/vcg-uvic/sportsfield_release) <!-- 09-19 -->

<a name="sec-14-3"></a>

### 14.3. Cultural Heritage and Archaeology

<p align="center">
  <img src="assets/figures/fig-14-3.jpg" width="78%" alt="Figure 14.3 — Digitizing an artifact, reassembling its fragments and reconstructing missing surfaces.">
</p>
<p align="center"><sub><b>Figure 14.3.</b> Digitizing an artifact, reassembling its fragments and reconstructing missing surfaces.</sub></p>

**2024**

- [**Re-assembling the past: The RePAIR dataset and benchmark for real world 2D and 3D puzzle solving** ![Paper][venue-neurips]](https://arxiv.org/abs/2410.24010) <!-- 10-24 -->

**2023**

- [**3D Gaussian Splatting for Real-Time Radiance Field Rendering** ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->

**2022**

- [**Breaking Bad: A Dataset for Geometric Fracture and Reassembly** ![Paper][venue-neurips]](https://arxiv.org/abs/2210.11463) [![Star](https://img.shields.io/github/stars/Wuziyi616/multi_part_assembly.svg?style=social&label=Star)](https://github.com/Wuziyi616/multi_part_assembly) <!-- 10-22 -->

**2020**

- [**NeRF: representing scenes as neural radiance fields for view synthesis** ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**Before 2020**

- [**Ancient lowland Maya complexity as revealed by airborne laser scanning of northern Guatemala** ![Paper][venue-science]](https://doi.org/10.1126/science.aau0137) <!-- 18 -->
- [**Structure-from-Motion Revisited** ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2016.445) [![Star](https://img.shields.io/github/stars/colmap/colmap.svg?style=social&label=Star)](https://github.com/colmap/colmap) <!-- 16 -->
- [**Airborne LiDAR, archaeology, and the ancient Maya landscape at Caracol, Belize** ![Paper][venue-paper]](https://doi.org/10.1016/j.jas.2010.09.018) <!-- 11 -->
- [**The Digital Michelangelo Project: 3D Scanning of Large Statues** ![Paper][venue-paper]](https://doi.org/10.1145/344779.344849) <!-- 00 -->

<a name="sec-14-4"></a>

### 14.4. Marine and Underwater Systems

<p align="center">
  <img src="assets/figures/fig-14-4.jpg" width="78%" alt="Figure 14.4 — Combining visual, acoustic and inertial observations for underwater mapping and inspection.">
</p>
<p align="center"><sub><b>Figure 14.4.</b> Combining visual, acoustic and inertial observations for underwater mapping and inspection.</sub></p>

**2022**

- [**FathomNet: A global image database for enabling artificial intelligence in the ocean** ![Paper][venue-scientific-reports]](https://doi.org/10.1038/s41598-022-19939-2) [![Star](https://img.shields.io/github/stars/fathomnet/fathomnet-py.svg?style=social&label=Star)](https://github.com/fathomnet/fathomnet-py) <!-- 22 -->

**2020**

- [**Fast Underwater Image Enhancement for Improved Visual Perception** ![Paper][venue-ra--l]](https://doi.org/10.1109/lra.2020.2974710) [![Star](https://img.shields.io/github/stars/xahidbuffon/FUnIE-GAN.svg?style=social&label=Star)](https://github.com/xahidbuffon/FUnIE-GAN) <!-- 20 -->
- [**An Underwater Image Enhancement Benchmark Dataset and Beyond** ![Paper][venue-tip]](https://doi.org/10.1109/tip.2019.2955241) [![Star](https://img.shields.io/github/stars/Li-Chongyi/Water-Net_Code.svg?style=social&label=Star)](https://github.com/Li-Chongyi/Water-Net_Code) <!-- 20 -->

**Before 2020**

- [**AQUALOC: An underwater dataset for visual–inertial–pressure localization** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364919883346) <!-- 19 -->
- [**Sea-Thru: A Method for Removing Water From Underwater Images** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2019.00178) <!-- 19 -->
- [**AUV Navigation and Localization: A Review** ![Paper][venue-paper]](https://doi.org/10.1109/joe.2013.2278891) <!-- 14 -->
- [**Advanced perception, navigation and planning for autonomous in-water ship hull inspection** ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364912461059) <!-- 12 -->
- [**Visually Navigating the RMS Titanic with SLAM Information Filters** ![Paper][venue-paper]](https://doi.org/10.15607/rss.2005.i.008) <!-- 05 -->

<a name="sec-14-5"></a>

### 14.5. Retail and Smart Spaces

<p align="center">
  <img src="assets/figures/fig-14-5.jpg" width="78%" alt="Figure 14.5 — Tracking which shopper picked up a product, at which shelf, across multiple cameras.">
</p>
<p align="center"><sub><b>Figure 14.5.</b> Tracking which shopper picked up a product, at which shelf, across multiple cameras.</sub></p>

**2023**

- [**MMPTRACK: Large-scale Densely Annotated Multi-camera Multiple People Tracking Benchmark** ![Paper][venue-wacv]](https://doi.org/10.1109/wacv56688.2023.00484) <!-- 23 -->

**2020**

- [**Multiview Detection with Feature Perspective Transformation** ![Paper][venue-eccv]](https://arxiv.org/abs/2007.07247) [![Star](https://img.shields.io/github/stars/hou-yz/MVDet.svg?style=social&label=Star)](https://github.com/hou-yz/MVDet) <!-- 07-20 -->

**Before 2020**

- [**Precise Detection in Densely Packed Scenes** ![Paper][venue-cvpr]](https://arxiv.org/abs/1904.00853) [![Star](https://img.shields.io/github/stars/eg4000/SKU110K_CVPR19.svg?style=social&label=Star)](https://github.com/eg4000/SKU110K_CVPR19) <!-- 04-19 -->
- [**WILDTRACK: A Multi-camera HD Dataset for Dense Unscripted Pedestrian Detection** ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00528) <!-- 18 -->
- [**Product Recognition in Store Shelves as a Sub-Graph Isomorphism Problem** ![Paper][venue-paper]](https://doi.org/10.1007/978-3-319-68560-1_61) <!-- 17 -->
- [**Scalable Person Re-identification: A Benchmark** ![Paper][venue-iccv]](https://doi.org/10.1109/iccv.2015.133) <!-- 15 -->

---

<a name="sec-P5"></a>

# 🔮 Part V · Discussions and Futures

<p align="center">
  <img src="assets/part5.jpg" width="90%" alt="A household robot tracks changes in a kitchen while objects move out of view.">
</p>
<p align="center"><sub><b>Figure V.</b> A household robot tracks changes in a kitchen while objects move out of view.</sub></p>

<a name="sec-15"></a>

## 15. Foundations: What Spatial Intelligence Requires

[Read Chapter 15](https://spatial-agi.github.io/read/chapter-15/) · [Chapter references](bib/chapters/15.md) · [本章中文清单](README.zh-CN.md#sec-15)

<a name="sec-15-1"></a>

### 15.1. Spatial Observability and Identifiability

**2026**

- [**VABench: Measuring Embodied Spatial Intelligence through Visual Demonstrations, Active Perception, and Metric Control** ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.19554) [![Star](https://img.shields.io/github/stars/zhangzhongbo2213/VABench.svg?style=social&label=Star)](https://github.com/zhangzhongbo2213/VABench) <!-- 09-26 -->
- [**Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

<a name="sec-15-2"></a>

### 15.2. Representation and State Sufficiency

**2026**

- [**Understanding the limits of latent world models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**Chain-of-Thought Degrades Visual Spatial Reasoning Capabilities of Multimodal LLMs** ![Paper][venue-acl]](https://arxiv.org/abs/2604.16060) <!-- 04-26 -->

**2025**

- [**Holistic Evaluation of Multimodal LLMs on Spatial Intelligence** ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.13142) [![Star](https://img.shields.io/github/stars/EvolvingLMMs-Lab/EASI.svg?style=social&label=Star)](https://github.com/EvolvingLMMs-Lab/EASI) <!-- 08-25 -->

**2023**

- [**Language Models Represent Space and Time** ![Paper][venue-iclr]](https://arxiv.org/abs/2310.02207) [![Star](https://img.shields.io/github/stars/wesg52/world-models.svg?style=social&label=Star)](https://github.com/wesg52/world-models) <!-- 10-23 -->

<a name="sec-15-3"></a>

### 15.3. Persistent World States and Belief Updating

**2026**

- [**WorldProbe: When Video World Models Fall Apart under Long-Horizon Spatial Exploration** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39721) <!-- 10-26 -->
- [**Same Space or Not: Benchmarking Spatial Intelligence Through Cross-View Contradictions** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.23959) <!-- 10-26 -->
- [**Understanding the limits of latent world models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**GROME: GROunding Factorized MEmory into Video World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39812) <!-- 10-26 -->
- [**State World Models: Execute the Rules, Generate the Pixels** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.26811) [![Star](https://img.shields.io/github/stars/Zhangyr2022/StateWorldModel.svg?style=social&label=Star)](https://github.com/Zhangyr2022/StateWorldModel) <!-- 10-26 -->
- [**KilometerVision: A New Frontier for Large-Scale Spatial Intelligence in VLMs** ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.39588) <!-- 09-26 -->
- [**Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams** ![Paper][venue-icml]](https://arxiv.org/abs/2606.15200) [![Star](https://img.shields.io/github/stars/cocowy1/UCS-Bench.svg?style=social&label=Star)](https://github.com/cocowy1/UCS-Bench) <!-- 06-26 -->
- [**OVO-S-Bench: A Hierarchical Benchmark for Streaming Spatial Intelligence in Multimodal LLMs** ![Paper][venue-emnlp]](https://arxiv.org/abs/2606.03890) [![Star](https://img.shields.io/github/stars/InternLM/OVO-S-Bench.svg?style=social&label=Star)](https://github.com/InternLM/OVO-S-Bench) <!-- 06-26 -->
- [**Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

<a name="sec-15-4"></a>

### 15.4. Predictive Validity and Physical Grounding

**2026**

- [**Vision-Language-Action or World-Action? Just Action Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37219) <!-- 10-26 -->
- [**Calibrated for Which Policy? Conformal Uncertainty for Fixed World Models Under Intervention** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.35877) [![Star](https://img.shields.io/github/stars/noumenal-ai/conformal-realrobot-lab.svg?style=social&label=Star)](https://github.com/noumenal-ai/conformal-realrobot-lab) <!-- 08-26 -->
- [**Image Generators are Generalist Vision Learners** ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.20329) <!-- 04-26 -->

**2025**

- [**Scalable Real2Sim: Physics-Aware Asset Generation Via Robotic Pick-and-Place Setups** ![Paper][venue-iros]](https://arxiv.org/abs/2503.00370) [![Star](https://img.shields.io/github/stars/nepfaff/scalable-real2sim.svg?style=social&label=Star)](https://github.com/nepfaff/scalable-real2sim) <!-- 03-25 -->

<a name="sec-15-5"></a>

### 15.5. Situated and Interactive Spatial Intelligence

**2026**

- [**Rollback: Experience Backtracking in World Models for Policy Improvement** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.36068) <!-- 10-26 -->
- [**VABench: Measuring Embodied Spatial Intelligence through Visual Demonstrations, Active Perception, and Metric Control** ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.19554) [![Star](https://img.shields.io/github/stars/zhangzhongbo2213/VABench.svg?style=social&label=Star)](https://github.com/zhangzhongbo2213/VABench) <!-- 09-26 -->
- [**Mental World Modeling** ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.27201) [![Star](https://img.shields.io/github/stars/mental-world/Mentis.svg?style=social&label=Star)](https://github.com/mental-world/Mentis) <!-- 07-26 -->
- [**Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

**2020**

- [**Habitual use of GPS negatively impacts spatial memory during self-guided navigation** ![Paper][venue-scientific-reports]](https://doi.org/10.1038/s41598-020-62877-0) <!-- 20 -->

<a name="sec-16"></a>

## 16. Research Gaps and Future Directions

[Read Chapter 16](https://spatial-agi.github.io/read/chapter-16/) · [Chapter references](bib/chapters/16.md) · [本章中文清单](README.zh-CN.md#sec-16)

<a name="sec-16-1"></a>

### 16.1. Research Gaps along the Loop

- [**Same Space or Not: Benchmarking Spatial Intelligence Through Cross-View Contradictions** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.23959) <!-- 10-26 -->
- [**KilometerVision: A New Frontier for Large-Scale Spatial Intelligence in VLMs** ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.39588) <!-- 09-26 -->
- [**Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->
- [**Understanding the limits of latent world models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**Vision-Language-Action or World-Action? Just Action Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37219) <!-- 10-26 -->
- [**VABench: Measuring Embodied Spatial Intelligence through Visual Demonstrations, Active Perception, and Metric Control** ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.19554) [![Star](https://img.shields.io/github/stars/zhangzhongbo2213/VABench.svg?style=social&label=Star)](https://github.com/zhangzhongbo2213/VABench) <!-- 09-26 -->

<a name="sec-16-2"></a>

### 16.2. Benchmarking Gaps

- [**Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->
- [**OVO-S-Bench: A Hierarchical Benchmark for Streaming Spatial Intelligence in Multimodal LLMs** ![Paper][venue-emnlp]](https://arxiv.org/abs/2606.03890) [![Star](https://img.shields.io/github/stars/InternLM/OVO-S-Bench.svg?style=social&label=Star)](https://github.com/InternLM/OVO-S-Bench) <!-- 06-26 -->
- [**WorldProbe: When Video World Models Fall Apart under Long-Horizon Spatial Exploration** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39721) <!-- 10-26 -->

<a name="sec-16-3"></a>

### 16.3. Deployment Bottlenecks

- [**GeoThinker-F: Endogenous Predictive World Representations for Fast Spatial Intelligence** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.20592) <!-- 10-26 -->
- [**PASA-KV: Attacking Action-Facing Visual Routes in World Action Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39816) <!-- 10-26 -->

<a name="sec-16-4"></a>

### 16.4. Future Directions

- [**GROME: GROunding Factorized MEmory into Video World Models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39812) <!-- 10-26 -->
- [**Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?** ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->
- [**Algebraic World Model: From Exploration to Proofs** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.40503) <!-- 10-26 -->
- [**Calibrated for Which Policy? Conformal Uncertainty for Fixed World Models Under Intervention** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.35877) [![Star](https://img.shields.io/github/stars/noumenal-ai/conformal-realrobot-lab.svg?style=social&label=Star)](https://github.com/noumenal-ai/conformal-realrobot-lab) <!-- 08-26 -->
- [**Understanding the limits of latent world models** ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**CoCoSI: Collaborative Cognitive Map Construction for Spatial Intelligence** ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.10401) <!-- 06-26 -->

<a name="sec-links"></a>

# 🚀 Useful Links

[Handbook](https://spatial-agi.github.io/) · [Literature explorer](https://spatial-agi.github.io/explore/literature/) · [BibTeX](bib/refs.bib)

### Surveys and Further Reading

**Part I · Introduction and Background**

- [A Survey of Large Language Model-Powered Spatial Intelligence Across Scales: Advances in Embodied Agents, Smart Cities, and Earth Science](https://arxiv.org/abs/2504.09848) <!-- 04-25 -->
- [3D and 4D World Modeling: A Survey](https://arxiv.org/abs/2509.07996) <!-- 09-25 -->
- [Human Cognitive Abilities: A Survey of Factor-Analytic Studies](https://doi.org/10.1017/cbo9780511571312) <!-- 93 -->

**Part II · Spatially Aware Representation: Building Blocks of Space**

- [Transformer-Based Visual Segmentation: A Survey](https://arxiv.org/abs/2304.09854) <!-- 04-23 -->
- [Deep Learning-based Human Pose Estimation: A Survey](https://arxiv.org/abs/2012.13392) [![Star](https://img.shields.io/github/stars/zczcwh/DL-HPE.svg?style=social&label=Star)](https://github.com/zczcwh/DL-HPE) <!-- 12-20 -->
- [Lock-in Time-of-Flight (ToF) Cameras: A Survey](https://doi.org/10.1109/jsen.2010.2101060) <!-- 11 -->
- [Vision for Mobile Robot Navigation: A Survey](https://doi.org/10.1109/34.982903) <!-- 02 -->
- [Robotic Grasping and Contact: A Review](https://doi.org/10.1109/ROBOT.2000.844081) <!-- 00 -->

**Part III · Spatial Intelligence: From Perception to Generation**

- [A survey on 3D editing based on NeRF and 3DGS](https://doi.org/10.1007/s11704-025-41176-9) <!-- 26 -->
- [A survey on deep learning for 2D and 3D human pose estimation](https://doi.org/10.1007/s10462-025-11430-4) <!-- 26 -->
- [Generative 3D appearance design: A survey of generation, segmentation and editing by artificial intelligence](https://doi.org/10.1093/jcde/qwaf128) <!-- 26 -->
- [A Comprehensive Survey on World Models for Embodied AI](https://arxiv.org/abs/2510.16732) <!-- 10-25 -->
- [A Survey of the State of the Art in Monocular 3D Human Pose Estimation: Methods, Benchmarks, and Challenges](https://doi.org/10.3390/s25082409) <!-- 25 -->
- [Advances in Feed-Forward 3D Reconstruction and View Synthesis: A Survey](https://arxiv.org/abs/2507.14501) <!-- 07-25 -->
- [From 2D to 3D Cognition: A Brief Survey of General World Models](https://arxiv.org/abs/2506.20134) <!-- 06-25 -->
- [Pure Vision Language Action (VLA) Models: A Comprehensive Survey](https://arxiv.org/abs/2509.19012) <!-- 09-25 -->
- [Reported Challenges in Deep Learning-Based Human Pose Estimation: A Systematic Review](https://doi.org/10.1109/ACCESS.2025.3567337) <!-- 25 -->
- [A Survey of Optimization-based Task and Motion Planning: From Classical To Learning Approaches](https://arxiv.org/abs/2404.02817) <!-- 04-24 -->
- [A Systematic Survey of Prompt Engineering in Large Language Models: Techniques and Applications](https://arxiv.org/abs/2402.07927) <!-- 02-24 -->
- [Event-Based Stereo Depth Estimation: A Survey](https://arxiv.org/abs/2409.17680) [![Star](https://img.shields.io/github/stars/tub-rip/EventStereoSurvey.svg?style=social&label=Star)](https://github.com/tub-rip/EventStereoSurvey) <!-- 09-24 -->
- [Understanding World or Predicting Future? A Comprehensive Survey of World Models](https://arxiv.org/abs/2411.14499) [![Star](https://img.shields.io/github/stars/tsinghua-fib-lab/World-Model.svg?style=social&label=Star)](https://github.com/tsinghua-fib-lab/World-Model) <!-- 11-24 -->
- [A Comprehensive Survey of Scene Graphs: Generation and Application](https://doi.org/10.1109/TPAMI.2021.3137605) <!-- 23 -->
- [A Survey on Open-Vocabulary Detection and Segmentation: Past, Present, and Future](https://arxiv.org/abs/2307.09220) <!-- 07-23 -->
- [Event-based Simultaneous Localization and Mapping: A Comprehensive Survey](https://arxiv.org/abs/2304.09793) [![Star](https://img.shields.io/github/stars/kun150kun/ESLAM-survey.svg?style=social&label=Star)](https://github.com/kun150kun/ESLAM-survey) <!-- 04-23 -->
- [Towards Open Vocabulary Learning: A Survey](https://arxiv.org/abs/2306.15880) <!-- 06-23 -->
- [Scene Graph Generation: A comprehensive survey](https://arxiv.org/abs/2201.00443) <!-- 01-22 -->
- [Deep Learning for Scene Classification: A Survey](https://arxiv.org/abs/2101.10531) <!-- 01-21 -->
- [Fast Facial Landmark Detection and Applications: A Survey](https://arxiv.org/abs/2101.10808) <!-- 01-21 -->
- [Overview and Evaluation of Sound Event Localization and Detection in DCASE 2019](https://arxiv.org/abs/2009.02792) <!-- 09-20 -->
- [Object Detection in 20 Years: A Survey](https://arxiv.org/abs/1905.05055) <!-- 05-19 -->
- [Image processing techniques for object tracking in video surveillance- A survey](https://doi.org/10.1109/pervasive.2015.7087180) <!-- 15 -->
- [Multi-View Stereo: A Tutorial](https://doi.org/10.1561/0600000052) <!-- 15 -->
- [Visual Tracking: An Experimental Survey](https://doi.org/10.1109/TPAMI.2013.230) <!-- 14 -->
- [A survey on coverage path planning for robotics](https://doi.org/10.1016/j.robot.2013.09.004) <!-- 13 -->
- [A Survey of Augmented Reality](https://doi.org/10.1162/pres.1997.6.4.355) <!-- 97 -->
- [A survey of sensor planning in computer vision](https://doi.org/10.1109/70.345940) <!-- 95 -->
- [Iterative Methods for Large Convex Quadratic Programs: A Survey](https://doi.org/10.1137/0325023) <!-- 87 -->

**Part IV · Applications**

- [Intelligent Cinematography: a review of AI research for cinematographic production](https://doi.org/10.1007/s10462-024-11089-3) <!-- 25 -->
- [UAV-based person re-identification: A survey of UAV datasets, approaches, and challenges](https://doi.org/10.1016/j.cviu.2024.104261) <!-- 25 -->
- [A comprehensive GeoAI review: Progress, Challenges and Outlooks](https://arxiv.org/abs/2412.11643) <!-- 12-24 -->
- [Advancing autonomy through lifelong learning: a survey of autonomous intelligent systems](https://doi.org/10.3389/fnbot.2024.1385778) <!-- 24 -->
- [Digital twins for health: a scoping review](https://doi.org/10.1038/s41746-024-01073-0) <!-- 24 -->
- [Object Detection in Autonomous Vehicles under Adverse Weather: A Review of Traditional and Deep Learning Approaches](https://doi.org/10.3390/a17030103) <!-- 24 -->
- [Review of Navigation Methods for UAV-Based Parcel Delivery](https://doi.org/10.1109/TASE.2022.3232025) <!-- 23 -->
- [A Survey on Digital Twins: Architecture, Enabling Technologies, Security and Privacy, and Future Prospects](https://arxiv.org/abs/2301.13350) <!-- 01-23 -->
- [Perception and sensing for autonomous vehicles under adverse weather conditions: A survey](https://doi.org/10.1016/j.isprsjprs.2022.12.021) <!-- 23 -->
- [Self-supervised learning for medical image classification: a systematic review and implementation guidelines](https://doi.org/10.1038/s41746-023-00811-0) <!-- 23 -->
- [A Review and Comparative Study on Probabilistic Object Detection in Autonomous Driving](https://arxiv.org/abs/2011.10671) [![Star](https://img.shields.io/github/stars/asharakeh/pod_compare.svg?style=social&label=Star)](https://github.com/asharakeh/pod_compare) <!-- 11-20 -->
- [A REVIEW OF DEEP LEARNING APPROACHES FOR INVERSE SCATTERING PROBLEMS (INVITED REVIEW)](https://doi.org/10.2528/pier20030705) <!-- 20 -->
- [A review on monitoring and advanced control strategies for precision irrigation](https://doi.org/10.1016/j.compag.2020.105441) <!-- 20 -->
- [Object Detection Under Rainy Conditions for Autonomous Vehicles: A Review of State-of-the-Art and Emerging Techniques](https://arxiv.org/abs/2006.16471) <!-- 06-20 -->
- [A Survey of Autonomous Driving: Common Practices and Emerging Technologies](https://arxiv.org/abs/1906.05113) <!-- 06-19 -->
- [Digital Twin in manufacturing: A categorical literature review and classification](https://doi.org/10.1016/j.ifacol.2018.08.474) <!-- 18 -->
- [Wearable Haptic Systems for the Fingertip and the Hand: Taxonomy, Review, and Perspectives](https://doi.org/10.1109/TOH.2017.2689006) <!-- 17 -->
- [The Ethics of Computing: A Survey of the Computing-Oriented Literature](https://doi.org/10.1145/2871196) <!-- 16 -->
- [AUV Navigation and Localization: A Review](https://doi.org/10.1109/joe.2013.2278891) <!-- 14 -->
- [Unmanned Aerial Survey of Elephants](https://doi.org/10.1371/journal.pone.0054700) <!-- 13 -->
- [A review of wearable sensors and systems with application in rehabilitation](https://doi.org/10.1186/1743-0003-9-21) <!-- 12 -->
- [Statistical shape models for 3D medical image segmentation: A review](https://doi.org/10.1016/j.media.2009.05.004) <!-- 09 -->
- [Smart wheelchairs: A literature review](https://doi.org/10.1682/jrrd.2004.08.0101) <!-- 05 -->
- [The GLONASS System – An Overview](https://doi.org/10.1017/s0373463300010675) <!-- 92 -->

---

<a name="sec-citation"></a>

# ❤️ Citation

If you use the handbook or this list in your work, please cite the book.

```bibtex
@book{wu2026spatial,
  title     = {Spatial Intelligence: Foundations, Architectures, Methodologies,
               Applications and Challenges},
  author    = {Wu, Shengqiong and Zhao, Yu and Ju, Tianjie and Xu, Jundong and
               Li, Bobo and Yang, Jingkang and Tian, Shulin and Zhang, Daoan and
               Zhao, Yanguang and Ju, Xuan and Zhao, Haoyu and Zhou, Yuchen and
               Li, Xiangtai and Zheng, Zhedong and Hsu, Joy and Kong, Xin and
               Li, Ruining and Zhang, Cheng and Li, Chengzu and Duan, Jiafei and
               Zhou, Yu and Li, Kenneth and Zheng, Chuanxia and Cui, Lei and
               Wei, Furu and Ricci, Elisa and Peng, Nanyun and Liang, Paul Pu and
               Liu, Ziwei and Ji, Heng and Feiner, Steven K. and
               Chang, Kai-Wei and Cai, Jianfei and Lee, Yong Jae and
               Luo, Jiebo and Sebe, Nicu and Yang, Ming-Hsuan and Fei, Hao},
  year      = {2026},
  eprint    = {2612.31362},
  archivePrefix = {arXiv},
  url       = {https://arxiv.org/abs/2612.31362}
}
```

[venue-3dv]: https://img.shields.io/badge/3DV-4169E1
[venue-aaai]: https://img.shields.io/badge/AAAI-c71585
[venue-aamas]: https://img.shields.io/badge/AAMAS-c71585
[venue-acl]: https://img.shields.io/badge/ACL-191970
[venue-acmmm]: https://img.shields.io/badge/ACMMM-FFD700
[venue-aerospace]: https://img.shields.io/badge/Aerospace-808080
[venue-aij]: https://img.shields.io/badge/AIJ-808080
[venue-annals-of-gis]: https://img.shields.io/badge/Annals%20of%20GIS-2E8B57
[venue-annual-review-cras]: https://img.shields.io/badge/Annual%20Review%20CRAS-6B8E23
[venue-applied-sciences]: https://img.shields.io/badge/Applied%20Sciences-808080
[venue-artificial-intelligence]: https://img.shields.io/badge/Artificial%20Intelligence-808080
[venue-arxiv]: https://img.shields.io/badge/arXiv-b22222
[venue-autcon]: https://img.shields.io/badge/AutCon-808080
[venue-autonomous-robots]: https://img.shields.io/badge/Autonomous%20Robots-6B8E23
[venue-biomimetics]: https://img.shields.io/badge/Biomimetics-808080
[venue-bmvc]: https://img.shields.io/badge/BMVC-708090
[venue-book]: https://img.shields.io/badge/Book-808080
[venue-cacm]: https://img.shields.io/badge/CACM-808080
[venue-cade]: https://img.shields.io/badge/CADE-2F4F4F
[venue-caws]: https://img.shields.io/badge/CAWS-2F4F4F
[venue-chemosphere]: https://img.shields.io/badge/Chemosphere-808080
[venue-cl]: https://img.shields.io/badge/CL-191970
[venue-cognition-%26-emotion]: https://img.shields.io/badge/Cognition%20%26%20Emotion-808080
[venue-conll]: https://img.shields.io/badge/CoNLL-191970
[venue-corl]: https://img.shields.io/badge/CoRL-4682B4
[venue-cvpr]: https://img.shields.io/badge/CVPR-8A2BE2
[venue-cvprw]: https://img.shields.io/badge/CVPRW-8A2BE2
[venue-eaai]: https://img.shields.io/badge/EAAI-808080
[venue-eccv]: https://img.shields.io/badge/ECCV-1e90ff
[venue-eccvw]: https://img.shields.io/badge/ECCVW-1e90ff
[venue-ecol-informatics]: https://img.shields.io/badge/Ecol%20Informatics-808080
[venue-ecological-indicators]: https://img.shields.io/badge/Ecological%20Indicators-808080
[venue-emnlp]: https://img.shields.io/badge/EMNLP-191970
[venue-gcpr]: https://img.shields.io/badge/GCPR-708090
[venue-google-deepmind]: https://img.shields.io/badge/Google%20DeepMind-808080
[venue-graph-model]: https://img.shields.io/badge/Graph%20Model-808080
[venue-heliyon]: https://img.shields.io/badge/Heliyon-808080
[venue-icaps]: https://img.shields.io/badge/ICAPS-c71585
[venue-icassp]: https://img.shields.io/badge/ICASSP-FFC0CB
[venue-iccv]: https://img.shields.io/badge/ICCV-00CED1
[venue-iccvw]: https://img.shields.io/badge/ICCVW-00CED1
[venue-iclr]: https://img.shields.io/badge/ICLR-355C7D
[venue-icme]: https://img.shields.io/badge/ICME-808080
[venue-icml]: https://img.shields.io/badge/ICML-FF7F50
[venue-icpr]: https://img.shields.io/badge/ICPR-708090
[venue-icra]: https://img.shields.io/badge/ICRA-3CB371
[venue-ieee-access]: https://img.shields.io/badge/IEEE%20Access-708090
[venue-ieee-commun-mag]: https://img.shields.io/badge/IEEE%20Commun%20Mag-808080
[venue-ieee-trans-syst-sci-cybern]: https://img.shields.io/badge/IEEE%20Trans%20Syst%20Sci%20Cybern-808080
[venue-ijcai]: https://img.shields.io/badge/IJCAI-228b22
[venue-ijcv]: https://img.shields.io/badge/IJCV-9370DB
[venue-ijgis]: https://img.shields.io/badge/IJGIS-2E8B57
[venue-ijrr]: https://img.shields.io/badge/IJRR-6B8E23
[venue-inf-softw-technol]: https://img.shields.io/badge/Inf%20Softw%20Technol-808080
[venue-int-j-man-mach-stud]: https://img.shields.io/badge/Int%20J%20Man%20Mach%20Stud-808080
[venue-internet-things]: https://img.shields.io/badge/Internet%20Things-808080
[venue-interspeech]: https://img.shields.io/badge/Interspeech-FFC0CB
[venue-iros]: https://img.shields.io/badge/IROS-20B2AA
[venue-ismar]: https://img.shields.io/badge/ISMAR-9932CC
[venue-isprs-jprs]: https://img.shields.io/badge/ISPRS%20JPRS-2E8B57
[venue-its-magazine]: https://img.shields.io/badge/ITS%20Magazine-6B8E23
[venue-j-aerosp-inf-syst]: https://img.shields.io/badge/J%20Aerosp%20Inf%20Syst-808080
[venue-j-comput-phys]: https://img.shields.io/badge/J%20Comput%20Phys-808080
[venue-jag]: https://img.shields.io/badge/JAG-2E8B57
[venue-jfr]: https://img.shields.io/badge/JFR-6B8E23
[venue-jmlr]: https://img.shields.io/badge/JMLR-FF7F50
[venue-journal-of-hydrology]: https://img.shields.io/badge/Journal%20of%20Hydrology-808080
[venue-jstars]: https://img.shields.io/badge/JSTARS-2E8B57
[venue-kbs]: https://img.shields.io/badge/KBS-808080
[venue-machine-learning]: https://img.shields.io/badge/Machine%20Learning-808080
[venue-media]: https://img.shields.io/badge/MedIA-B22222
[venue-miccai]: https://img.shields.io/badge/MICCAI-B22222
[venue-multimodal-technol-interact]: https://img.shields.io/badge/Multimodal%20Technol%20Interact-808080
[venue-naacl]: https://img.shields.io/badge/NAACL-191970
[venue-nature]: https://img.shields.io/badge/Nature-2F4F4F
[venue-nature-computational-science]: https://img.shields.io/badge/Nature%20Computational%20Science-2F4F4F
[venue-nature-electronics]: https://img.shields.io/badge/Nature%20Electronics-808080
[venue-nature-methods]: https://img.shields.io/badge/Nature%20Methods-2F4F4F
[venue-neural-networks]: https://img.shields.io/badge/Neural%20Networks-808080
[venue-neurips]: https://img.shields.io/badge/NeurIPS-CD5C5C
[venue-neurocomputing]: https://img.shields.io/badge/Neurocomputing-808080
[venue-numerische-mathematik]: https://img.shields.io/badge/Numerische%20Mathematik-808080
[venue-openai]: https://img.shields.io/badge/OpenAI-808080
[venue-optical-engineering]: https://img.shields.io/badge/Optical%20Engineering-808080
[venue-paper]: https://img.shields.io/badge/Paper-808080
[venue-pattern-recognition]: https://img.shields.io/badge/Pattern%20Recognition-483D8B
[venue-plos-comp.-biol.]: https://img.shields.io/badge/PLOS%20Comp.%20Biol.-B22222
[venue-plos-one]: https://img.shields.io/badge/PLOS%20ONE-808080
[venue-proc.-ieee]: https://img.shields.io/badge/Proc.%20IEEE-808080
[venue-project]: https://img.shields.io/badge/Project-808080
[venue-ra--l]: https://img.shields.io/badge/RA--L-5F9EA0
[venue-remote-sensing]: https://img.shields.io/badge/Remote%20Sensing-2E8B57
[venue-rss]: https://img.shields.io/badge/RSS-2E8B57
[venue-science]: https://img.shields.io/badge/Science-2F4F4F
[venue-science-robotics]: https://img.shields.io/badge/Science%20Robotics-2F4F4F
[venue-scientific-data]: https://img.shields.io/badge/Scientific%20Data-808080
[venue-scientific-reports]: https://img.shields.io/badge/Scientific%20Reports-808080
[venue-scis]: https://img.shields.io/badge/SCIS-808080
[venue-sdm]: https://img.shields.io/badge/SDM-2F4F4F
[venue-sgp]: https://img.shields.io/badge/SGP-DAA520
[venue-siam-j-optim]: https://img.shields.io/badge/SIAM%20J%20Optim-808080
[venue-siggraph]: https://img.shields.io/badge/SIGGRAPH-DAA520
[venue-siggraph-asia]: https://img.shields.io/badge/SIGGRAPH%20Asia-DAA520
[venue-smc]: https://img.shields.io/badge/SMC-2F4F4F
[venue-socs]: https://img.shields.io/badge/SoCS-c71585
[venue-t--ase]: https://img.shields.io/badge/T--ASE-6B8E23
[venue-t--its]: https://img.shields.io/badge/T--ITS-6B8E23
[venue-t--iv]: https://img.shields.io/badge/T--IV-6B8E23
[venue-t--ro]: https://img.shields.io/badge/T--RO-556B2F
[venue-tacas]: https://img.shields.io/badge/TACAS-2F4F4F
[venue-tacl]: https://img.shields.io/badge/TACL-191970
[venue-taes]: https://img.shields.io/badge/TAES-808080
[venue-tcsvt]: https://img.shields.io/badge/TCSVT-483D8B
[venue-tgrs]: https://img.shields.io/badge/TGRS-2E8B57
[venue-tim]: https://img.shields.io/badge/TIM-808080
[venue-tip]: https://img.shields.io/badge/TIP-483D8B
[venue-tmi]: https://img.shields.io/badge/TMI-B22222
[venue-tmlr]: https://img.shields.io/badge/TMLR-FFA07A
[venue-tog]: https://img.shields.io/badge/TOG-DAA520
[venue-tpami]: https://img.shields.io/badge/TPAMI-BC8F8F
[venue-tvcg]: https://img.shields.io/badge/TVCG-DAA520
[venue-uist]: https://img.shields.io/badge/UIST-9932CC
[venue-vrih]: https://img.shields.io/badge/VRIH-808080
[venue-wacv]: https://img.shields.io/badge/WACV-6a5acd
[venue-wafr]: https://img.shields.io/badge/WAFR-6B8E23
[venue-wea]: https://img.shields.io/badge/WEA-2F4F4F
[venue-world-labs]: https://img.shields.io/badge/World%20Labs-808080
[venue-www]: https://img.shields.io/badge/WWW-808080
