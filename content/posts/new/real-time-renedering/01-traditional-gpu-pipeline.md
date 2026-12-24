+++
title = "【CG】List"
date = "2026-12-24"
draft = false
tags = ["Graphics"]
categories = ["图形学"]
+++

# **Computer Graphics & Rendering Knowledge Map**

完整计算机图形学与渲染技术知识体系 · 16 个领域

## **01. Mathematics & Graphics Fundamentals（数学与图形学基础）**

这是所有图形学算法的数学基础。

- Linear Algebra（线性代数）
  - Vector Operations
  - Matrix Operations
  - Matrix Inverse
  - Matrix Transpose
  - Eigenvalues & Eigenvectors
  - Orthogonal Basis
  - Coordinate Systems
  - Homogeneous Coordinates
  - Transformation Matrices
  - Quaternion
  - Dual Quaternion
- Geometry（几何学）
  - Point / Vector / Normal
  - Dot Product
  - Cross Product
  - Barycentric Coordinates
  - Plane Equation
  - Distance Computation
  - Bounding Volume
  - Ray Geometry
- Calculus（微积分）
  - Derivatives
  - Partial Derivatives
  - Gradient
  - Jacobian
  - Integration
  - Surface Integrals
  - Volume Integrals
  - Change of Variables
- Probability & Statistics（概率与统计）
  - Probability Density Function (PDF)
  - Cumulative Distribution Function (CDF)
  - Random Variables
  - Expected Value
  - Variance
  - Covariance
  - Probability Distribution
  - Monte Carlo Integration
- Radiometry（辐射度量学）
  - Radiant Flux
  - Radiant Intensity
  - Irradiance
  - Radiance
  - Radiant Exitance
  - Solid Angle
  - Projected Solid Angle
  - Inverse Square Law

## **02. Rasterization & Graphics Fundamentals（光栅化基础）**

- Rasterization of Triangles
- Line Rasterization
- Bresenham's Line Algorithm
- DDA Line Algorithm
- Edge Function
- Top-left Fill Rule
- Triangle Setup
- Primitive Assembly
- Homogeneous Clipping
- View Frustum Clipping
- Back-face Culling
- Front-face Convention
- Viewport Transformation
- MVP Transformation
- Model Matrix
- View Matrix
- Projection Matrix
- Perspective Projection
- Orthographic Projection
- Perspective Division
- Barycentric Coordinates
- Perspective Correct Interpolation
- Depth Interpolation
- Subpixel Precision
- Rasterization Derivatives
- Fragment Interpolation
- Depth Buffer / Z-buffer
- Reversed-Z
- Stencil Buffer
- Early-Z / Late-Z
- Hierarchical Z-buffer
- Conservative Rasterization
- Polygon Offset
- Wireframe Rendering
- Point Sprite
- Impostor Rendering

## **03. Texture & Sampling（纹理与采样）**

- Texture Mapping
- UV Mapping
- Texture Coordinates
- Texture Wrapping
- Texture Filtering
- Nearest Neighbor Filtering
- Bilinear Filtering
- Trilinear Filtering
- Anisotropic Filtering
- Mipmap
- Mipmap Generation
- Mipmap LOD Selection
- Texture Derivatives (ddx / ddy)
- Texture Footprint
- Texture Atlas
- Texture Compression
- BCn Compression
- ASTC
- Basis Universal
- Virtual Texturing
- Sparse Textures
- Texture Streaming
- Procedural Texturing
- 3D Textures
- Cube Maps
- Texture Arrays

## **04. Anti-Aliasing & Temporal Reconstruction（抗锯齿与时域重建）**

- Aliasing
- Nyquist-Shannon Sampling Theorem
- Supersampling
- SSAA
- MSAA
- CSAA
- EQAA
- FXAA
- SMAA
- TXAA
- TAA
- TAAU
- TSR
- DLAA
- Temporal Super Resolution
- Jittered Projection
- Subpixel Reconstruction
- Velocity Buffer
- Motion Vector
- Temporal Reprojection
- Temporal Accumulation
- History Buffer
- Reactive Mask
- Disocclusion Detection
- Temporal Anti-Aliasing Artifacts
- Ghosting Reduction
- Temporal Filtering

## **05. GPU Architecture & Graphics Pipeline（GPU 架构与渲染管线）**

### **Graphics Pipeline**

- GPU Rendering Pipeline
- Vertex Processing
- Vertex Shader
- Tessellation Control Shader
- Tessellation Evaluation Shader
- Geometry Shader
- Mesh Shader
- Task Shader
- Primitive Assembly
- Rasterization
- Fragment Shader
- Fragment Processing
- Output Merger
- Compute Shader

### **GPU Architecture**

- SIMD / SIMT
- Warp / Wavefront
- Thread Divergence
- Occupancy
- Register Pressure
- Shared Memory / LDS
- Memory Coalescing
- Cache Hierarchy
- GPU Memory Model
- Atomic Operations
- Memory Barriers
- Pipeline Barriers
- Resource Barriers
- Synchronization
- Asynchronous Compute
- Async Copy
- Shader Execution Reordering (SER)

### **GPU Resource Management**

- Vertex Buffer
- Index Buffer
- Uniform Buffer
- Storage Buffer
- Descriptor Set
- Descriptor Indexing
- Bindless Rendering
- Push Constants
- Command Buffer
- Command Queue
- Multi-draw Indirect
- Indirect Draw
- Indirect Dispatch
- Persistent Mapping
- GPU Memory Allocator
- GPU Resource Lifetime
- Pipeline State Object

## **06. Geometry Processing & Visibility（几何处理与可见性）**

### **Geometry Processing**

- Mesh Processing
- Mesh Simplification
- Quadric Error Metrics (QEM)
- Mesh Decimation
- Mesh Optimization
- Mesh Compression
- Meshlets
- Clustered Geometry
- Vertex Cache Optimization
- Vertex Fetch Optimization
- Index Buffer Optimization
- Mesh Reordering
- Mesh Shading
- Tessellation
- Subdivision Surfaces
- Catmull-Clark Subdivision
- Loop Subdivision
- Bezier Curves
- B-Spline
- NURBS

### **Visibility & Culling**

- Frustum Culling
- Back-face Culling
- Occlusion Culling
- Hierarchical Occlusion Culling
- Hi-Z Occlusion Culling
- Depth Pyramid
- Portal Culling
- Potentially Visible Set (PVS)
- GPU Culling
- GPU Instance Culling
- GPU LOD Selection
- Level of Detail (LOD)
- Continuous LOD
- Impostor LOD
- Cluster Culling
- Meshlet Culling
- Conservative Visibility
- Software Rasterization for Visibility

## **07. Lighting & Shadow Rendering（光照与阴影）**

### **Traditional Lighting**

- Ambient Lighting
- Directional Light
- Point Light
- Spot Light
- Area Light
- Diffuse Lighting
- Specular Lighting
- Lambert Diffuse Reflection
- Phong Shading Model
- Blinn-Phong Shading Model
- Gouraud Shading
- Flat Shading
- Per-Vertex Lighting
- Per-Pixel Lighting

### **Shadow Mapping**

- Shadow Mapping
- Shadow Map Generation
- Shadow Acne
- Peter Panning
- Shadow Bias
- Normal Offset Bias
- Slope Scale Depth Bias
- Cascaded Shadow Maps (CSM)
- Light Space Perspective Shadow Maps (LiSPSM)
- Trapezoidal Shadow Maps (TSM)
- Reflective Shadow Maps (RSM)
- Deep Shadow Maps

### **Shadow Filtering**

- Percentage Closer Filtering (PCF)
- Percentage Closer Soft Shadows (PCSS)
- Variance Shadow Maps (VSM)
- Exponential Shadow Maps (ESM)
- Exponential Variance Shadow Maps (EVSM)
- Moment Shadow Maps (MSM)
- Contact Hardening Shadows
- Distance Field Shadows
- Ray Traced Shadows
- Virtual Shadow Maps

## **08. Physically Based Rendering & Material Theory（物理渲染与材质理论）**

### **Light Transport & Reflection Models**

- Light Transport
- Reflection
- Refraction
- Diffuse Reflection
- Specular Reflection
- Lambert Diffuse Reflection
- Oren-Nayar Diffuse Model
- Phong Reflection Model
- Blinn-Phong Model

### **BRDF / BSDF**

- BRDF
- BTDF
- BSDF
- BSSRDF
- Hemispherical Integrals
- Energy Conservation
- Helmholtz Reciprocity
- Isotropic BRDF
- Anisotropic BRDF
- Fresnel Reflection
- Fresnel Equation
- Schlick Fresnel Approximation

### **Microfacet Theory**

- Microfacet Model
- Normal Distribution Function (NDF)
- Geometry Function
- Masking & Shadowing
- Smith G Function
- GGX / Trowbridge-Reitz
- Beckmann Distribution
- Blinn-Phong Distribution
- Height-Correlated Smith
- Multiple Scattering Compensation
- Roughness Remapping

### **PBR Material Models**

- Cook-Torrance Model
- Disney Principled BRDF
- Principled BSDF
- Metallic-Roughness Workflow
- Specular-Glossiness Workflow
- Dielectric Material
- Conductor Material
- Anisotropic Reflection
- Clearcoat
- Sheen
- Iridescence
- Thin Film Interference
- Subsurface Scattering
- Translucency
- Hair Shading
- Kajiya-Kay Model
- Marschner Hair Model

### **Real-Time PBR**

- Real-Time PBR Shading
- PBR Surface Model
- Normal Mapping
- Parallax Mapping
- Relief Mapping
- Displacement Mapping
- Height Mapping
- Material Layering
- Material Blending
- Energy Conservation
- Multiple Scattering

## **09. Global Illumination & Indirect Lighting（全局光照）**


### **Classical Global Illumination**

- Global Illumination
- Radiosity
- Hemicube Radiosity
- Progressive Radiosity
- Instant Radiosity
- Virtual Point Lights (VPL)
- Light Propagation Volumes (LPV)
- Irradiance Volumes
- Irradiance Caching
- Radiance Caching
- Precomputed Radiance Transfer (PRT)
- Spherical Harmonics (SH)
- Spherical Gaussian (SG)

### **Real-Time Global Illumination**

- Lightmap GI
- Baked Global Illumination
- Light Probes
- Irradiance Probes
- Adaptive Probe Placement
- DDGI
- VXGI
- SSGI
- RSM-based GI
- Screen Space Radiance Cache
- Surface Cache GI
- Radiance Cache
- Real-Time Diffuse GI
- Hardware Ray Traced GI

### **Advanced GI Algorithms**

- Photon Mapping
- Progressive Photon Mapping (PPM)
- Stochastic Progressive Photon Mapping (SPPM)
- Bidirectional Photon Mapping
- Bidirectional Path Tracing (BDPT)
- Vertex Connection and Merging (VCM)
- Metropolis Light Transport (MLT)
- Instant Radiosity
- Precomputed Radiance Transfer
- ReSTIR GI

## **10. Ray Tracing & Monte Carlo Rendering（光线追踪与蒙特卡洛渲染）**

### **Ray Tracing Fundamentals**

- Ray Tracing
- Whitted-Style Ray Tracing
- Ray Generation
- Ray-Sphere Intersection
- Ray-Plane Intersection
- Ray-Triangle Intersection
- Möller-Trumbore Algorithm
- Watertight Ray-Triangle Intersection
- Ray-AABB Intersection
- Ray Transform
- Ray Differentials
- Ray Cone
- Robust Ray Tracing
- Self Intersection Avoidance
- Reflection Ray
- Refraction Ray
- Shadow Ray

### **Acceleration Structures**

- Bounding Volume
- Bounding Volume Hierarchy (BVH)
- BVH Construction
- BVH Traversal
- Surface Area Heuristic (SAH)
- Linear BVH (LBVH)
- Hierarchical LBVH (HLBVH)
- Spatial BVH (SBVH)
- Wide BVH
- BVH Refit
- BVH Rebuild
- Two-Level BVH
- TLAS / BLAS
- KD-tree
- Octree
- Uniform Grid
- Spatial Subdivision
- Stackless BVH Traversal

### **Rendering Equation**

- The Rendering Equation
- Light Transport Equation
- Path Integral Formulation
- Path Space
- Path Space Measure
- Solid Angle Measure
- Area Measure
- Change of Variables
- Geometric Term
- Visibility Term
- Emission Term
- BRDF Integration

### **Monte Carlo Method**

- Monte Carlo Integration
- Importance Sampling
- Uniform Sampling
- Stratified Sampling
- Jittered Sampling
- Latin Hypercube Sampling
- Low Discrepancy Sequences
- Halton Sequence
- Sobol Sequence
- Owen Scrambling
- Blue Noise Sampling
- Quasi-Monte Carlo
- Variance Reduction
- Sample Correlation
- Russian Roulette
- Multiple Importance Sampling (MIS)
- Balance Heuristic
- Power Heuristic
- Next Event Estimation (NEE)

### **Advanced Path Tracing**

- Path Tracing
- Direct Illumination
- Indirect Illumination
- Light Path Sampling
- Caustics
- Bidirectional Path Tracing
- Light Tracing
- Vertex Connection
- Vertex Merging
- Metropolis Light Transport
- Primary Sample Space MLT
- Manifold Exploration
- Manifold Next Event Estimation
- Path Guiding
- Adaptive Sampling
- Denoising
- Spatiotemporal Reuse
- Reservoir Sampling

## **11. Real-Time Rendering Architecture（实时渲染架构）**


### **Rendering Pipelines**

- Forward Rendering
- Forward Pipeline
- Deferred Rendering
- Deferred Pipeline
- Forward+
- Tiled Forward Rendering
- Clustered Forward Rendering
- Tiled Deferred Rendering
- Clustered Deferred Rendering
- Hybrid Rendering
- Visibility Buffer
- G-Buffer
- Depth Pre-Pass
- Light Pre-Pass
- Material Classification
- Decoupled Shading

### **GPU Driven Rendering**

- GPU Driven Rendering
- GPU Culling
- GPU LOD
- GPU Scene Representation
- Indirect Rendering
- Multi-draw Indirect
- Meshlet Rendering
- Clustered Geometry
- Visibility Buffer Rendering
- GPU Scene Database
- GPU Work Queue
- Prefix Sum / Scan
- Stream Compaction
- Bindless Resources
- Descriptor Indexing
- Nanite-style Virtualized Geometry

## **12. Screen Space & Ambient Effects（屏幕空间渲染）**

- Screen Space Rendering
- Screen Space Ray Tracing
- Screen Space Reflections (SSR)
- Screen Space Shadows
- Screen Space Contact Shadows
- Screen Space Global Illumination (SSGI)
- Screen Space Ambient Occlusion (SSAO)
- Horizon-Based Ambient Occlusion (HBAO)
- Ground Truth Ambient Occlusion (GTAO)
- Scalable Ambient Obscurance (SAO)
- Alchemy AO
- Screen Space Directional Occlusion (SSDO)
- Screen Space Bent Normals
- Screen Space Refraction
- Screen Space Subsurface Scattering
- Screen Space Indirect Lighting
- Hi-Z Ray Marching
- Stochastic Screen Space Ray Tracing
- Ray Traced Ambient Occlusion (RTAO)

## **13. Image Processing & Post Processing（图像处理与后处理）**

### **Color Science**

- HDR Rendering
- High Dynamic Range
- Linear Color Space
- Gamma Correction
- sRGB
- CIE XYZ
- CIE Lab
- Chromatic Adaptation
- White Balance
- Color Space Conversion
- Wide Color Gamut
- PQ
- HLG

### **Tone Mapping & Exposure**

- Tone Mapping
- Reinhard Tone Mapping
- ACES Filmic
- AgX
- Exposure Control
- Auto Exposure
- Histogram-Based Exposure
- Color Grading

### **Post Processing Effects**

- Bloom
- Gaussian Blur
- Bilateral Filter
- Joint Bilateral Upsampling
- Depth of Field
- Bokeh
- Motion Blur
- Chromatic Aberration
- Vignette
- Lens Distortion
- Film Grain
- Sharpening
- Image Denoising
- Image Upscaling
- Super Resolution
- Separable Filtering
- Temporal Filtering

## **14. Volumetric Rendering & Atmospheric Effects（体积渲染与大气效果）**


- Volumetric Rendering
- Volume Rendering Equation
- Radiative Transfer Equation
- Participating Media
- Absorption
- Scattering
- Emission
- Extinction
- Transmittance
- Beer-Lambert Law
- Single Scattering
- Multiple Scattering
- Ray Marching
- Delta Tracking
- Ratio Tracking
- Woodcock Tracking
- Null Scattering
- Phase Function
- Henyey-Greenstein Phase Function
- Rayleigh Scattering
- Mie Scattering
- Atmospheric Scattering
- Volumetric Clouds
- Volumetric Fog
- Volumetric Lighting
- God Rays
- Froxel Rendering
- Volumetric Shadowing
- Temporal Volumetric Reprojection

## **15. Neural Rendering & Neural Graphics（神经渲染与神经图形学）**

- Neural Rendering
- Neural Radiance Fields (NeRF)
- Instant-NGP
- 3D Gaussian Splatting (3DGS)
- 2D Gaussian Splatting
- Neural Radiance Caching (NRC)
- Neural Light Transport
- Neural Texture Compression
- Neural Materials
- Neural BRDF
- Neural Denoising
- Neural Super Resolution
- Neural Importance Sampling
- Neural Path Guiding
- Neural Scene Representation
- Neural Signed Distance Fields
- Neural Voxel Representation
- Neural Geometry Compression
- Neural Global Illumination
- Neural Appearance Models
- Diffusion-Based Rendering
- Deep Learning Super Sampling (DLSS)
- Deep Learning Anti-Aliasing (DLAA)
- Neural Temporal Reconstruction

## **16. Animation, Simulation & Geometry Deformation（动画、物理模拟与几何形变）**

### **Animation**

- Skeletal Animation
- Linear Blend Skinning (LBS)
- Dual Quaternion Skinning (DQS)
- Skinning Weights
- Blend Shapes
- Morph Targets
- Facial Animation
- Vertex Animation
- GPU Skinning
- Procedural Animation
- Motion Capture
- Inverse Kinematics (IK)
- Forward Kinematics (FK)
- Animation Retargeting

### **Geometry Deformation**

- Geometry Deformation
- Displacement Mapping
- Tessellation-Based Displacement
- Subdivision Surface
- Bezier Surface
- B-Spline Surface
- NURBS Surface
- Signed Distance Field (SDF)
- Voxelization
- Sparse Voxel Octree

### **Physical Simulation**

- Finite Element Method (FEM)
- Position Based Dynamics (PBD)
- Extended Position Based Dynamics (XPBD)
- Mass-Spring System
- Smoothed Particle Hydrodynamics (SPH)
- Material Point Method (MPM)
- Navier-Stokes Equations
- Stable Fluids
- FLIP
- PIC
- APIC
- Fluid Simulation
- Cloth Simulation
- Rigid Body Simulation
- Soft Body Simulation



