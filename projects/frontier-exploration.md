---
layout: page
title: Frontier Exploration
---

**Stack** ROS2 Jazzy, Nav2, SLAM &middot; **Code** [GitHub](https://github.com/pGovm/kimera_multi_jazzy.git)

## Overview
Frontier exploration is a leading reasearch field where multiple robots are deployed to a foreign environment and they collectively map the area. This research is happening under the bigger umbrella of robotics swarms and for the main goal of making search and rescue operations faster, safer, and more efficient. Currently this project is at the stage of robotic simulations in Gazebo with the ROBOTIS Turtlebot3's and their stack.

## What I built so far
- Made a multi-stage dockerfile and correspondent docker compose that is suitable for both robot and simulations.
- Made a custom package for multi-robot sim in Gazebo.

## What is remaining
- Refining the custom multi-robot package.
- Add a realsense camera to the Turtlebot3 to allow for VIO.
- Slowly start porting the Kimera and related repositories.
- Begin testing and building with the Kimera repo's.

## How it Works

### Roadmap
```mermaid
flowchart LR
    P0["Phase 0<br/>Housekeeping"]:::done
    P1["Phase 1<br/>Core C++ Libraries"]
    P2["Phase 2<br/>Single-robot ROS2 Layer"]
    P3["Phase 3<br/>Kimera-ready TB3"]
    P4["Phase 4<br/>Kimera-VIO on one sim TB3"]
    P5["Phase 5<br/>Port multi-robot packages"]
    P6["Phase 6<br/>Multi-robot TB3 sim"]
    P5b["Phase 5b<br/>Dense Mesh (optional)"]
    P7["Phase 7<br/>Exploration"]
    P0  -->     P1  --> P2  --> P4
    P0  -->     P3  --> P4
    P2  -->     P5
    P4  -->     P6
    P5  -->     P6
    P6  -.->    P5b
    P0  -.      "any time"  .-> P7
    classDef done fill:#2e7d32, color:fff, stroke:#1b5e20
```

### System Architecture
```mermaid
flowchart TB
    subgraph HOST["Linux Host"]
        GPU["NVIDIA GPU + driver<br/>NVIDIA Container Toolkit"]
        X11["X11 server<br/>turtlebot3_world, waffle_pi"]
        MAPS["maps/ folder"]
    end
    subgraph SIM["Sim Container: ROS2 Jazzy"]
        GZ["Gazebo Harmonic<br/>turtlebot3_world, waffle_pi"]
        BR["ros_gz_bridge"]
        TEL["teleop_keyboard"]
        CART["cartographer_node"]
        OCC["cartographer_occupancy_grid_node"]
        RV["RViz2"]
        MS["map_saver_cli"]
    end
    GPU  -.    "GPU"                        .-> SIM
    X11  -.    "display"                     .-> SIM
    GZ                   <-->                   BR
    TEL  --    "/cmd_vel"                   --> BR
    BR   --    "/scan, /odom, /tf, /clock"  --> CART
    CART --    "/submap_list"               --> OCC
    OCC  --    "/map"                       --> RV
    OCC  --    "/map"                       --> MS
    MS   --    "bind mount /root/maps"      --> MAPS
```

### Docker Architecture
```mermaid
flowchart TB
    subgraph DF["Multi-stage Dockerfile"]
        BASE["base<br/>ros:jazzy-ros-base"]
        SIMI["sim target (amd64)<br/>desktop + ros_gz"]
        ROBI["robot target (arm64)<br/>headless"]
        BASE    --> SIMI
        BASE    --> ROBI
    end
    subgraph CO["docker compose"]
        SVC1["service: sim<br/>GPU reservation, X11 socket"]
        SVC2["service: robot<br/>/dev/ttyACM0, /dev/ttyUSB0"]
    end
    SIMI    --> SVC1
    ROBI    --> SVC2
    SRC["src/ROBOTIS_tb3, src/custom_tb3"]          --  "bind mount"    --> SVC1
    VOL[("named volumes<br/>build, install, log")]                      --> SVC1
    MAPD[("maps/")]                                 -- "/root/maps"     --> SVC1
```

## Results

DEMO VIDEO COMING SOON
