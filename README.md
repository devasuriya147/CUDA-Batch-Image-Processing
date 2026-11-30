# CUDA-Batch-Image-Processing

**Project Title: High-Performance Batch Image Processing Using NVIDIA CUDA**

This project implements a GPU-accelerated batch image processing system using NVIDIA CUDA and C++. The application processes multiple images using parallel GPU computation.

The system performs RGB-to-grayscale conversion, brightness adjustment, and contrast enhancement using custom CUDA kernels. OpenCV is used for image loading and saving, while CUDA handles the computationally intensive image processing operations.

The project demonstrates GPU memory management, parallel processing, CUDA kernel execution, and performance measurement. The execution time is recorded to evaluate the performance of GPU-based image processing.

**Objective:** To demonstrate how GPU parallel computing can efficiently process large collections of images compared with traditional CPU-based processing.
cudaEvent_t start, stop;

cudaEventCreate(&start);
cudaEventCreate(&stop);

cudaEventRecord(start);

// Execute CUDA kernel here

cudaEventRecord(stop);
cudaEventSynchronize(stop);

float milliseconds = 0;

cudaEventElapsedTime(&milliseconds, start, stop);

printf("GPU Execution Time: %f ms\n", milliseconds);

========================================
   CUDA BATCH IMAGE PROCESSING SYSTEM
========================================

GPU Information:
GPU Device: NVIDIA GPU

Dataset Information:
Total Images: 100
Image Format: RGB

Processing Operations:
1. RGB to Grayscale
2. Brightness Adjustment
3. Contrast Enhancement

----------------------------------------

GPU Processing Started...

Images Successfully Processed: 100

----------------------------------------

PERFORMANCE RESULTS

Total Images: 100

Grayscale Processing Time: XX ms
Brightness Processing Time: XX ms
Contrast Processing Time: XX ms

Total GPU Processing Time: XX ms

----------------------------------------

All Images Processed Successfully!

========================================
