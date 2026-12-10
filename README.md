# 3D Face Reconstruction Using DECA

## 1. Project Overview

This project implements 3D face reconstruction using DECA (Detailed Expression Capture and Animation) from two personal 2D photographs:

- Frontal face photograph
- Profile face photograph

The objective is to reconstruct 3D facial geometry and examine the results from different viewpoints.

## 2. Selected Method

**DECA – Detailed Expression Capture and Animation**

DECA was selected because it reconstructs 3D facial shape, expression, and fine facial details from a single 2D image.

Original repository: https://github.com/yfeng95/DECA

## 3. Environment

- Platform: Google Colab
- Language: Python
- Framework: PyTorch
- Model: Pre-trained DECA
- Execution device: CPU

Compatibility adjustments were required for the Colab environment, including NumPy/Chumpy compatibility and CPU face-detector configuration.

## 4. Input Images

Two photographs were used:

1. Frontal photograph
2. Profile photograph

Both images were converted to JPG format before processing.

## 5. Implementation

The DECA reconstruction script was executed separately for the two input images.

Command used:

```bash
python demos/demo_reconstruct.py \
-i /content/deca_inputs \
-s /content/DECA/output_3d \
--device cpu \
--rasterizer_type standard \
--saveObj True
```

## 6. Results

The reconstruction generated separate outputs for the frontal and profile photographs.

Generated files include:

- OBJ 3D mesh files
- Detailed OBJ mesh files
- PNG reconstruction visualisations
- Normal maps
- Frontal and side-view screenshots

The output files are available in the uploaded `DECA_Final_Results.zip` archive.

## 7. Result Analysis

The frontal reconstruction was generated successfully. The profile photograph was also processed and produced a separate 3D reconstruction.

The generated meshes can be examined from different viewpoints. The results should be assessed visually rather than treated as measurements of exact facial geometry.

**Observations:** Add your own observations after inspecting the four viewpoint screenshots. Discuss facial proportions, visible details, distortions, and differences between the frontal and profile reconstructions.

## 8. Limitations

- Reconstruction quality depends on input image quality and facial visibility.
- A single 2D image does not contain complete information about hidden facial regions.
- Profile reconstruction may be less reliable than frontal reconstruction.
- The reconstructed geometry is an estimation and is not guaranteed to match the person's exact 3D facial structure.
- CPU execution can be slower than GPU execution.

## 9. Conclusion

DECA was successfully used to generate 3D facial reconstructions from frontal and profile photographs. The exported meshes and visualisations demonstrate the reconstruction process and allow examination from multiple viewpoints.

## 10. Results Archive

The `DECA_Final_Results.zip` archive contains the generated reconstruction files and viewpoint screenshots.
