# Next-Gen Lane Management System

**A team concept for camera- and sensor-assisted lane awareness and driver support.**

**Recognition:** Selected among the **Top 7 teams** in iNTELLIMOBILITY; shortlisted for the Grand Finale. [LinkedIn post](https://lnkd.in/p/dMtA56eA) · [Instagram post](https://www.instagram.com/p/DAv6JZqzuXt/?img_index=2&jplx=djZhb255eDZ6Yzdq)

**Proposed technology stack**

![Computer vision — proposed](https://img.shields.io/badge/Computer%20Vision-Proposed-2563EB?style=flat-square) ![Sensor fusion — proposed](https://img.shields.io/badge/Sensor%20Fusion-Proposed-0F766E?style=flat-square) ![DeepLabV3+ — proposed](https://img.shields.io/badge/DeepLabV3%2B-Proposed-6D28D9?style=flat-square) ![Faster R-CNN — proposed](https://img.shields.io/badge/Faster%20R--CNN-Proposed-7C3AED?style=flat-square) ![Cameras — proposed](https://img.shields.io/badge/Monocular%20%2F%20Stereo%20Cameras-Proposed-0369A1?style=flat-square) ![Radar and LiDAR — proposed](https://img.shields.io/badge/Radar%20%2B%20LiDAR-Proposed-0E7490?style=flat-square) ![Ultrasonic sensing — proposed](https://img.shields.io/badge/Ultrasonic%20Sensing-Proposed-15803D?style=flat-square) ![GPS and V2X — proposed](https://img.shields.io/badge/GPS%20%2B%20V2V%2FV2X-Proposed-B45309?style=flat-square)

Computer vision · sensor fusion · DeepLabV3+ · Faster R-CNN · monocular and stereo cameras · radar · LiDAR · ultrasonic sensors · GPS · V2V/V2X.

Developed by Team VORTEX for the iNTELLIMOBILITY challenge, this project explores how a vehicle could detect lane boundaries, combine road-scene information with supporting sensor inputs, and provide timely guidance to the driver. The supplied project material is a design presentation and event documentation; it does not include an implemented software system or measured vehicle-test results.

## Project at a glance

- **Project area:** Advanced driver assistance and active road safety
- **Team:** VORTEX — Venkatesan V, Nakshatra Sree S, Tanushree J, and Dharun Raj H
- **Challenge:** iNTELLIMOBILITY, “Driving Safe Mobility”
- **Recognition:** Top 7 team in iNTELLIMOBILITY and shortlisted for the Grand Finale. The supplied certificate records event participation.

## The problem

Lane markings can be difficult to follow in traffic, on curves, and when road visibility or marking quality is poor. The concept considers how lane perception and driver guidance could help reduce unintended lane drift while keeping the driver responsible for the vehicle.

## Proposed system

The presentation outlines a driver-assistance concept with the following flow:

1. **Capture the road scene:** A forward-facing monocular camera is proposed for lane-marking and road-curvature analysis. Stereo cameras are also considered for depth and nearby-object context.
2. **Identify lane and road features:** Computer-vision processing is proposed to locate lane markings, road edges, and relevant objects. DeepLabV3+ and Faster R-CNN are named in the presentation as candidate perception models.
3. **Combine sensor inputs:** Camera information is considered alongside radar, LiDAR, ultrasonic sensing, and GPS. Sensor fusion is proposed to improve the vehicle's understanding of the road and nearby traffic.
4. **Support the driver:** The concept includes visual and audible warnings, lane guidance through an augmented-reality head-up display, and adaptive steering or lane-correction assistance. Vehicle-to-vehicle / vehicle-to-everything communication is considered as an additional source of context.

These are design elements described in the project presentation, not claims that the team trained the named models, integrated the sensors, or demonstrated steering control in a vehicle.

## Technologies and methods considered

| Area | Items named in the proposal |
|---|---|
| Road perception | Computer vision, lane and road-boundary detection, DeepLabV3+, Faster R-CNN |
| Sensing | Monocular and stereo cameras, radar, LiDAR, ultrasonic sensors, GPS |
| Data interpretation | Sensor fusion and vehicle-to-vehicle / vehicle-to-everything communication |
| Driver interface | Visual and audible alerts, navigation lane guidance, augmented-reality head-up display |
| Assistance concept | Lane monitoring, adaptive steering / lane correction, driving-behaviour analytics |

## Safety considerations

The proposal recognizes that lane visibility can degrade with weather, faded markings, and road geometry such as curves. It discusses redundant sensing, sensor-health monitoring, reducing false alerts, safe driver handover, and avoiding overreliance on assistance. These are design considerations; the repository does not claim that they were validated through testing.

## Project materials

- [Project presentation](Next-Gen-Lane-Management-System-Concept.pptx) — original Team VORTEX presentation.
- [Participation certificate](iNTELLIMOBILITY-Participation-Certificate.pdf) — iNTELLIMOBILITY event certificate.

Private email correspondence, invitation screenshots, and images containing other teams' personal details are not included in this public repository.

## Team

Team VORTEX: Venkatesan V, Nakshatra Sree S, Tanushree J, and Dharun Raj H.

The available materials do not assign individual technical roles, so this README describes the work at team level.
