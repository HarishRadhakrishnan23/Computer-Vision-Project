# 🛣️ Traffic Scene 3D Reconstruction using Shape-from-Shading

**Course:** Computer Vision (Unit 4 Project)  
**Dataset:** Intersection Flow 5K (Kaggle)

---

## 🎯 Project Overview
This project implements **Shape-from-Shading (SFS)** to estimate **3D surface structure** from 2D traffic images.  
Using images from the *Intersection Flow 5K* dataset, we compute gradient maps, normal maps, and depth maps, and finally render a **3D surface visualization** for **10 randomly selected images**.

This demonstrates how image brightness variations and illumination can be used to infer object shape in real-world urban traffic scenes.

---

## 🧠 Key Concepts Used

| Concept | Description |
|--------|-------------|
| Shape from Shading | Recovers 3D surface geometry using pixel brightness |
| Surface Normals | Shows orientation of surfaces relative to light |
| Depth Map | Relative height/depth value at each pixel |
| 3D Surface Rendering | Converts depth data into visible 3D structure |

---

## 📁 Dataset
The dataset used is:
**Intersection Flow 5K**  
URL: https://www.kaggle.com/datasets/starsw/intersection-flow-5k

We use images from:
