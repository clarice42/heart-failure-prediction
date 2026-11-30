# Heart failure prediction with machine learning and wearable sensor data

This code was developed as the final project for class Applied Computing in Healthcare. This repository contains 2 notebooks, one for each model of the proposed pipeline.

## Proposed pipeline
The proposed architecture consists of two interconnected analytical components within a remote patient monitoring workflow. First, clinical data collected during hospitalization is processed by the first ML model to estimate the patient’s risk of 30-day hospital readmission. Patients identified as high risk can then be included in a RPM scenario after discharge.
In the second stage, wearable devices collect physiological data from the patient in their home environment. This data is continuously or periodically analyzed by a second monitoring model to identify relevant physiological changes. When potentially concerning changes are detected, the system can generate an alert for the healthcare team, enabling further clinical assessment.

The experiments used the following public datasets:
- Heart Failure Readmission & SDoH Dataset: https://www.kaggle.com/datasets/nudratabbas/heart-failure-readmission-and-sdoh-dataset/data
- PerHeart Pilot Dataset: Wrist-worn Inertial Sensor and Physiological Data from Older Adults with Heart Failure: https://zenodo.org/records/17459937

## References:
- Kolakowski, M. et al. (2025) “PerHeart Pilot Dataset: Wrist-worn Inertial Sensor and Physiological Data from Older Adults with Heart Failure”. Zenodo. Available at: https://doi.org/10.5281/zenodo.17459937.
