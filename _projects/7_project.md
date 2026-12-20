---
layout: page
title: 3D Context-Aware Error Prediction for Real-time Adaptive Rescanning in Electron Microscopy
description: 
img: assets/img/EM_image.png
importance: 1
category: Computational Biology
related_publications: true
---

Focused Ion Beam Scanning Electron Microscopy (FIB-SEM) captures thin tissue slices at nanometre resolution for 3D subcellular segmentation. Single-beam FIB-SEM is an affordable version but requires a slow pixel dwell time to preserve high resolution which creates a large bottleneck for real-time image acquisition. Faster pixel dwell times lead to lower resolution images, requiring rescans to improve quality and segmentation.

Our goal with this project was to accelerate image acquisition and boost throughput through minimal, selective rescanning that preserves image quality. Our work is based on the SmartEM paper {% cite MEIROVITCH2026193 %} which developed an TransUNet-based model that takes in a fast-dwell scan and outputs an error map predicting the areas that should be rescanned to improve image segmentation. We extend this ErrNet method by including 3D context from previously seen scans as additional input channels.

Our results showed that for mitochondria segmentation, our 3D context ErrNet model outperformed the SmartEM ErrNet!

Check out our <a href="https://github.com/dbaitech/academic-writing/blob/main/3D_Error_Prediction_for_Realtime_Adaptive_EM_Rescanning_Report.pdf">paper</a> and <a href="https://github.com/dbaitech/academic-writing/blob/main/3D_Error_Prediction_for_Realtime_Adaptive_EM_Rescanning_Poster.pdf">poster</a> for more details:

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        <iframe src="{{ 'assets/pdf/CSC2529_Poster_Diana_Brebeanu.pdf' | relative_url }}"
                class="rounded z-depth-1"
                style="width: 100%; height: 800px; border: none;"
                title="Poster"></iframe>
    </div>
</div>