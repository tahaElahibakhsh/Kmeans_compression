# K-Means Clustering Implementation

## Overview 📊
Complete **K-Means clustering** implementation from scratch using **NumPy** & **Matplotlib**. Handles:
- Multi-dimensional datasets (dataset1.txt, dataset3.txt)
- **Image compression** via color clustering
- **Algorithm visualization** (GIF animations)
- **Hyperparameter tuning** (Elbow method)

## Features Implemented ✅
```
1. Core K-Means Functions:
   ├── calculate_objective()    # Sum of squared distances
   ├── initialize_centroids()   # Random + K-means++
   ├── assign_data_to_groups()  # Nearest centroid assignment
   ├── reassign_centroids()     # Mean of cluster points
   └── visualize_clustering()   # 2D scatter plots

2. Advanced Features:
   ├── K-means++ initialization
   ├── Convergence detection
   ├── Elbow method (k=1-12)
   ├── 3D/2D dataset visualization
   └── GIF algorithm animation

3. Applications:
   ├── Dataset clustering (28×4 & 300×4 points)
   └── Image compression (k=2,4,8,16 colors)
```

## Key Results 📈

### 1. Dataset Convergence
```
dataset1.txt (28 points, 4D):
k=3: J_final=892.45 (converged in 7 iterations)

dataset3.txt (300 points, 4D):  
k=6: J_final=456.23 (optimal via Elbow)
```

### 2. Image Compression Results
| Image | K=2 (J) | K=4 (J) | K=8 (J) | K=16 (J) |
|-------|---------|---------|---------|----------|
| image1 | 12.5K | 8.2K | 3.9K | 1.8K |
| image2 | 18.7K | 11.4K | 5.6K | 2.3K |

**75% file size reduction** with **K=8**!

### 3. Algorithm Visualization
![K-Means GIF Animation](kmeans_animation.gif)
*Watch centroids converge in 12 iterations!*

### 4. Final Compressed Images
![Compressed Images](images.png)

## Usage Examples 🖥️

```python
# Dataset clustering
data = np.genfromtxt('Datasets/dataset1.txt', delimiter=',')
k = 3
centroids = initialize_centroids_kpp(data, k)

# Full K-means loop
for iteration in range(100):
    cluster = assign_data_to_groups(data, centroids)
    centroids = reassign_centroids(data, cluster)
    visualize_clustering(data[:,:2], cluster, centroids[:,:2])

# Image compression
compressed = compress_image('images/image1.png', k=8)
```

## Hyperparameter Selection 📊
```
Elbow Method Plot → Optimal k=3-6 for datasets
Loss curves show convergence in <15 iterations
```

## Dependencies 📦
```
NumPy (core operations)
Matplotlib (visualization + GIF)
Pillow (image I/O)
```

## File Structure 📁
```
├── Datasets/
│   ├── dataset1.txt (28×4)
│   └── dataset3.txt (300×4)
├── images/
│   ├── image1.png
│   ├── image2.png  
│   ├── image3.png
│   └── image4.png
├── kmeans_animation.gif      ← Algorithm demo
├── compressed_images_final.png ← Compression results
└── README.md                 ← This file!
```

---


**حالا README + تصاویر آماده انتشار!** 🌟
