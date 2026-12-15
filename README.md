# SENTRA • Railway obstacle detection

**Smart Enhanced Navigation & Threat Recognition Architecture**  
Early prototype · Computer vision · NVIDIA Jetson Nano · LiDAR

A person beside a railway line and a person standing between the rails can both appear in the same camera frame. **Which one is in the train’s path?** SENTRA explores how to answer that question before presenting an alert to a locomotive pilot.

## One frame, two detections, one flagged on track

![Railway scene with model output reporting two detections and one on-track object](results/Screenshot%202026-07-29%20214446.png)

In this offline example, the detector found two objects. The track filter classified one as on track. This single example illustrates how the filter works. Measuring how often it misses obstacles or raises false alarms requires a larger set of labelled scenes.

[Inspect the filtering code](src/final_integration.py) · [Explore the notebooks](AI_trained_models/) · [View all results](results/)

## Hardware demonstration

| Prototype setup | Live distance display |
| --- | --- |
| ![Camera and LiDAR mounted on the tabletop prototype](results/WhatsApp%20Image%202026-09-02%20at%205.59.19%20PM%20%281%29.jpeg) | ![Camera feed with a central marker and a LiDAR proximity status](results/WhatsApp%20Image%202026-09-02%20at%205.59.20%20PM.jpeg) |
| The Jetson Nano receives video from a USB camera and distance readings from a Benewake LiDAR over UART. | A fixed rectangle marks the centre of the frame. The displayed status changes with the LiDAR reading. |

The live display and the offline detection experiment run separately. The rectangle stays in place as the scene changes. The prototype still needs to establish which detected object, if any, corresponds to each distance reading.

> **Research prototype.** The display thresholds are for a tabletop demonstration. SENTRA has not been validated on operational railways and must not be used for train control or safety decisions.

## How the experiments work

```mermaid
flowchart TD
    subgraph A["Offline image experiment"]
        I[Railway image] --> Y[YOLO detections]
        I --> P[Estimated path of the train]
        P --> M[Track mask]
        M --> F[Check each detection against the mask]
        Y --> F
        F --> O[On-track candidates]
    end
    subgraph B["Live bench experiment"]
        C[USB camera] --> V[Video display]
        L[LiDAR reading] --> D[Proximity status]
        D --> V
    end
```

The **ego-path** is the track the train is expected to follow. The offline script extracts a mask from the green path overlay and checks a reference point from each detection against that mask. A single point can miss an object that only partly overlaps the track. Testing those boundary cases is a priority.

## Explore the implementation

| Goal | Start here |
| --- | --- |
| Review obstacle detection and path estimation | [Training and experiment notebooks](AI_trained_models/) |
| Inspect the track filter | [final_integration.py](src/final_integration.py) |
| Check the USB camera feed | [live_camera.py](src/live_camera.py) |
| Read LiDAR measurements | [lidar.py](src/lidar.py) |
| Display camera video with LiDAR readings | [sentra_sensor_fusion.py](src/sentra_sensor_fusion.py) |

<details>
<summary>Development environment and setup notes</summary>

### Offline experiments

Open the notebooks in Google Colab. Check the dataset and model paths before running cells. Some Python exports contain notebook commands such as `!pip` and paths under `/content`. Use the notebooks for those experiments. The repository does not provide a one-command reproduction of the training environment.

### Hardware checks

The bench setup uses a Jetson Nano with Python 3, OpenCV, NumPy and pySerial. The scripts expect camera index `0` and serial port `/dev/ttyTHS1` at 115200 baud. Verify these settings against the connected hardware.

Run each check separately from the repository root. Close each script before starting the next so it releases the camera or serial port.

```bash
python3 src/live_camera.py
python3 src/lidar.py
python3 src/sentra_sensor_fusion.py
```

</details>

## Next experiments

1. **Test the track filter.** Label examples with obstacles on the train’s track, on adjacent tracks and beside the rails. Record missed hazards and false alerts for each group.
2. **Match distance to detections.** Calibrate the camera and LiDAR on the bench. Test scenes with multiple objects at different distances and flag uncertain matches.
3. **Measure performance on the Jetson Nano.** Run the combined pipeline on recorded scenes and report latency and frame rate alongside detection results.

Thermal and radar integration, risk assessment and assistance around blind curves remain development goals. The demonstrations above cover the camera, track filter and LiDAR experiments.

## Project and research credits

**Repository maintained by P Bhavitha**  
B.Tech, Electronics and Communication Engineering · PDPM IIITDM Jabalpur

SENTRA builds on Thomas Laurent’s [Train Ego-Path Detection on Railway Tracks Using End-to-End Deep Learning](https://arxiv.org/abs/2403.13094) (2024). See the [included research implementation](train-ego-path-detection/) for its authorship, acknowledgements and licence. The SENTRA experiments here explore how to use an estimated railway path to filter object detections and how to display range measurements on embedded hardware.
