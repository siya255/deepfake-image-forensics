# Deepfake Image Forensics

M.Sc. Artificial Intelligence dissertation at Nanyang Technological University (NTU), Singapore, with an NTU faculty supervisor.

**Status:** in progress (2026–2027). The code will be shared here once the work is published.

## The problem

AI image editors can now change part of a photo so well that the edit is hard to spot. This project asks **where** an image was edited, not just **whether** it was: the goal is a map of the AI-edited regions.

## Approach

- Uses features from **DINOv2**, a self-supervised vision transformer, as the starting point.
- Trains and tests on the **So-Fake** and **SIDA** datasets of AI-edited images.
- Benchmarks the method against existing forensic approaches under the same evaluation.

## Tools

Python · PyTorch · DINOv2

## Author

Siya Bansal, M.Sc. Artificial Intelligence, NTU Singapore
