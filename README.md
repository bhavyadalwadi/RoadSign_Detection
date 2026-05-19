# RoadSign_Detection

RoadSign_Detection is a MATLAB computer-vision project for detecting road signs in still images. The core pipeline uses mean-shift clustering, color-region extraction, and heuristic filtering to isolate likely sign regions and draw bounding boxes.

## What this repo does

- Reads a batch of input road images
- Applies mean-shift clustering to simplify image regions
- Extracts red and blue candidate sign regions using color thresholds
- Filters candidates by size, aspect ratio, solidity, and standard deviation
- Draws bounding boxes around surviving candidates and saves output images

## Main files

- `RoadSignDetection/roadsign_project.m` - main detection pipeline
- `RoadSignDetection/MeanShift.m` - clustering helper
- `graphify-out/GRAPH_REPORT.md` - structure summary

## Status

- Status confidence: medium
- Pending work: unknown from current repo docs
- Current state: this reads like a completed computer-vision coursework project

## Start here

1. Read `RoadSignDetection/roadsign_project.m`
2. Review `RoadSignDetection/MeanShift.m`
3. Read `graphify-out/repo-semantic-summary.md` for the low-token repo summary
