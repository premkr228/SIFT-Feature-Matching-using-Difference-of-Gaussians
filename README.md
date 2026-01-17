# SIFT Feature Matching using Difference of Gaussians (DoG)

1. Objective of the Project

The objective of this project is to understand and implement the core ideas behind the Scale-Invariant Feature Transform (SIFT) algorithm, with a particular focus on blob detection using Difference of Gaussians (DoG) and feature matching. The project demonstrates how SIFT detects keypoints that are invariant to scale and rotation, making it significantly more robust than traditional template matching techniques.

2. Image Loading and Visualization

The input image is first loaded in grayscale format since SIFT operates on intensity values rather than color information. Displaying the original image at the beginning helps establish a visual reference for understanding how features and blobs are detected at later stages.

3. Scale-Space Construction using Gaussian Blur

A key idea behind SIFT is the concept of scale-space, which allows features to be detected consistently across different image sizes. To build this scale-space, the image is blurred using Gaussian filters with different sigma values. A smaller sigma preserves fine details, while a larger sigma smooths the image more aggressively. These blurred images represent the same scene observed at different scales.

4. Difference of Gaussians (DoG)

The Difference of Gaussians is computed by subtracting two Gaussian-blurred images obtained using different sigma values. This operation approximates the Laplacian of Gaussian and highlights regions in the image where intensity changes sharply. These regions correspond to potential blobs or keypoints, which are candidates for feature detection in SIFT.

5. Blob Detection using Local Extrema

To detect blobs, the DoG image is thresholded based on magnitude. This step filters out low-response areas and retains only strong responses that are likely to represent meaningful features. The threshold value is chosen experimentally, balancing sensitivity and noise suppression. The thresholded DoG image clearly highlights potential blob regions.

6. Visualizing Detected Blobs

Contours are extracted from the thresholded DoG image and overlaid on the original image. This visualization step confirms that the detected blobs align with visually distinct structures such as corners, edges, or textured regions. These blobs represent scale-invariant keypoints used later for matching.

7. SIFT Feature Extraction

Since SIFT is part of the OpenCV contrib module, the required library is installed explicitly. The SIFT detector is then initialized, and both keypoints and descriptors are extracted from the main image and the template image. Each descriptor captures the local gradient structure around a keypoint, enabling robust comparison across images.

8. Feature Matching using Brute Force Matcher

Feature matching is performed using a Brute Force (BF) matcher, which compares each descriptor from the input image with descriptors from the template. The k-nearest neighbors (k=2) strategy is used to apply Lowe’s ratio test, which helps eliminate ambiguous matches by ensuring that the best match is significantly better than the second-best match.

9. Ratio Test and Match Visualization

The ratio test threshold is initially set to a strict value to minimize false positives. Matched keypoints are visualized using line connections between the image and the template. The resulting matches demonstrate accurate alignment of the template with the corresponding region in the image.

10. Rotation Invariance Demonstration

To demonstrate SIFT’s rotation invariance, the template image is rotated by 90 degrees and feature matching is repeated. Despite the rotation, SIFT successfully identifies corresponding keypoints in the original image. This highlights a major advantage of SIFT over traditional template matching, which typically fails under large rotations.

11. Effect of Threshold Adjustment

When a strict ratio threshold is used, some valid matches—such as the back leg of the object—may not be detected. By relaxing the ratio threshold, additional matches are recovered, though this also introduces some noise and false positives. This experiment illustrates the trade-off between precision and recall in feature matching.

12. Observations and Limitations

The results clearly show that SIFT is highly robust to changes in scale and rotation. However, increasing the matching threshold can introduce incorrect matches, especially in textured or repetitive regions. Careful threshold tuning is therefore necessary depending on the application.

13. Conclusion

This project successfully demonstrates the working principles of SIFT, starting from blob detection using Difference of Gaussians to robust feature matching under rotation. Compared to classical template matching, SIFT provides superior flexibility and reliability. The experiments confirm that SIFT is well-suited for real-world applications such as object recognition, image stitching, and visual tracking.
