# PLC-Service Bus Framework

Implementation of the PLC-Service Bus Framework for IEC 61499 based industrial automation systems.

## Overview

This repository contains the software models, IEC 61499 applications, evaluation scenarios, and supporting artifacts used to validate the PLC-Service Bus architecture and the multiphase development framework described in the associated publication.

The framework enables lifecycle-wide decoupling of PLC software by separating reusable component logic from application-specific connectivity using a choreography-driven publish-subscribe architecture.

## Repository Structure

```text
VDMA_V3/
├── Scenario_1/
├── Scenario_2/
├── Scenario_3/
├── VDMA_V3/
├── figures/
├── examples/
└── README.md
```

## Main Projects

### VDMA_V3App

The complete VDMA demonstrator implementation used as the baseline application.

Stations included:

- S1 – Rotary Indexing Table
- S2 – Prepare Body
- S3 – Capping Station
- S4 – Laser Engraving Station
- S5 – Quality Check Station
- S6 – Handover Station

## Evaluation Scenarios

### Scenario 1 – System-Level Flexibility

Demonstrates process-flow reconfiguration through choreography.

Projects:

```text
Scenario_1App
Scenario_1_baseline_S5
Scenario_1_baseline_Sa_S5b
Scenario_1_with_split_S5App
```

### Scenario 2 – System-Level Adaptability

Demonstrates integration of additional functionality without modifying existing components.

Projects:

```text
Scenario_2App_baseline
Scenario_2App_baseline_modified
```

### Scenario 3 – Component-Level Maintainability

Demonstrates replacement of a software component while minimizing impact on surrounding modules.

Projects:

```text
Scenario_3_PreApp
Scenario_3App
```

## Supporting Artifacts

### Figures

All figures used in the publication are provided in the root-level `figures/` directory.

```text
figures/
├── framework_v2.pdf
├── S3.pdf
├── S4.pdf
├── S5.pdf
├── S5_camera.png
├── S5_direct_connection_V1.png
├── S5_PS.png
├── Scenario_1.pdf
├── Scenario_2.pdf
└── Scenario_3.pdf
```

### Examples and Listings

Supporting artifacts corresponding to the listings presented in the paper are available in the `examples/` directory.

Recommended contents:

```text
examples/
├── Camera_Component.json
└── SS5_Choreography.xml
```

| File | Corresponds To |
|------|----------------|
| Camera_Component.json | Listing 1 |
| SS5_Choreography.xml | Listing 2 |

## Related Repositories

### Kafka Integration for Eclipse 4diac

https://github.com/KonstiBPC/4diac-kafka/tree/main

Provides the Apache Kafka communication layer for Eclipse 4diac and IEC 61499.

### Apache Kafka Client Library

https://github.com/confluentinc/librdkafka

The PLC-Service Bus middleware integration relies on librdkafka for Kafka client communication.

## Prerequisites

Required:

- Eclipse 4diac IDE
- IEC 61499 Runtime (FORTE)

Optional:

- Apache Kafka
- librdkafka
- Kafka monitoring tools

## Importing the Project

1. Clone the repository.
2. Open Eclipse 4diac IDE.
3. Import the projects using:

```text
File → Import → Existing Projects into Workspace
```

4. Build the workspace.
5. Deploy to FORTE runtime.

## Reproducing the Evaluation

Run the baseline and PLC-Service Bus variants of the scenarios and compare the architecture modifications.

Reported improvements:

- Scenario 1: 41% engineering effort reduction
- Scenario 2: 27% engineering effort reduction
- Scenario 3: 40% engineering effort reduction


