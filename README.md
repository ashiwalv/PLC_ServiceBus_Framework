# PLC-Service Bus Framework

Research implementation of a PLC-Service Bus framework for IEC 61499-based industrial automation systems.

The repository contains Eclipse 4diac system models, reusable function block types, evaluation scenarios, service metadata, choreography configuration, and figures used to study lifecycle-wide decoupling of PLC software. The framework separates reusable component behavior from application-specific connectivity through publish-subscribe communication.

## Repository Layout

```text
PLC_ServiceBus_Framework/
|-- 4diacProject/
|   |-- Tool Library/
|   `-- VDMA_V3/
|       |-- Type Library/       # IEC 61499 function blocks and subapplications
|       |-- VDMA_V3.sys         # Complete demonstrator system
|       |-- Scenario_1.sys      # System-level flexibility evaluation
|       |-- Scenario_2.sys      # System-level adaptability evaluation
|       |-- Scenario_3.sys      # Component-level maintainability evaluation
|       |-- IDs.gcf
|       `-- MANIFEST.MF         # Eclipse 4diac library dependencies
|-- Artifacts/
|   `-- S5/                     # Station 5 component metadata and choreography
`-- Figures/                    # Framework, scenario, and station diagrams
```

## Demonstrator

`VDMA_V3.sys` defines the complete `VDMA_V3App`. Its IEC 61499 application connects the six substations `SS0` through `SS5` and maps them to a local `FORTE_PC` device at `localhost:61499`.

The type library contains direct-coupled and publish-subscribe variants of station components. Names containing `_ps` identify publish-subscribe variants; `_ifb` types represent interface function blocks used by the station models.

## Evaluation Scenarios

### Scenario 1: System-Level Flexibility

`Scenario_1.sys` compares process-flow configurations, including a split of Station 5 into separate quality-check functions.

Applications in the model:

- `Scenario_1App`
- `Scenario_1_with_split_S5App`
- `Scenario_1_baseline_S5`
- `Scenario_1_baseline_Sa_S5b`

### Scenario 2: System-Level Adaptability

`Scenario_2.sys` demonstrates integrating additional functionality while limiting changes to existing components.

Applications in the model:

- `Scenario_2App_baseline`
- `Scenario_2App_baseline_modified`

### Scenario 3: Component-Level Maintainability

`Scenario_3.sys` compares the Station 3 capping application before and after a component update.

Applications in the model:

- `Scenario_3_PreApp`
- `Scenario_3App`

The evaluation reports MIC (Modification Interaction Count) reductions of 41% for Scenario 1, 27% for Scenario 2, and 40% for Scenario 3 relative to the direct-connected reference implementation.

## Supporting Artifacts

The `Artifacts/S5/` directory contains machine-readable descriptions for the Station 5 software components:

| Artifact | Purpose |
| --- | --- |
| `Camera_Component.json` | Camera component interface used as the paper's component-description listing |
| `air_nozzle.json` | Air-nozzle input and output events |
| `camera.json` | Camera input and output events |
| `ejector.json` | Ejector input and output events |
| `raiser_flipper.json` | Raiser/flipper input and output events |
| `S5_choreography.xml` | CREATE and WRITE requests that bind Station 5 events to Kafka topics |

The supplied choreography is configured for a Kafka broker at `localhost:9092`. Change this endpoint in `S5_choreography.xml` when using a broker on another host or port.

Figures are grouped by evaluation scenario under `Figures/`. The directory also includes the proposed framework diagram, direct and publish-subscribe Station 5 views, and the default event-driven process chain diagrams for Stations 3-5.

## Prerequisites

- [Eclipse 4diac IDE](https://eclipse.dev/4diac/)
- [4diac FORTE](https://eclipse.dev/4diac/en_help.php?helppage=html/installation/forte.html)
- Apache Kafka for the publish-subscribe configurations
- A Kafka-enabled 4diac/FORTE communication layer, such as [4diac-kafka](https://github.com/KonstiBPC/4diac-kafka)
- [librdkafka](https://github.com/confluentinc/librdkafka) when required by the selected Kafka integration

The project manifest declares 4diac library dependencies including `core`, `events`, `net`, `resources`, `reconfiguration`, and `utils`. Ensure these libraries are available in the 4diac installation before opening the models.

## 4diac Learning and Setup Path

The following official resources are ordered from initial orientation to runtime extension:

1. [About the Eclipse 4diac project](https://eclipse.dev/4diac/doc/intro/4diacframework.html) - Understand the roles of the 4diac IDE, the FORTE runtime, and the IEC 61499 development workflow.
2. [Introduction to IEC 61499](https://eclipse.dev/4diac/doc/intro/iec61499.html) - Learn the application, device, resource, function block, event, and data concepts used by this repository.
3. [Install Eclipse 4diac and build FORTE](https://eclipse.dev/4diac/doc/installation/) - Install the IDE, build FORTE from source, and prepare a runtime for a development PC or target PC.
4. [Tutorials for new users](https://eclipse.dev/4diac/doc/tutorials/tutorials.html) - Follow the introductory workflows before importing and deploying the models in this repository.
5. [Available communication protocols](https://eclipse.dev/4diac/doc/communication/) - Review the communication layers and configuration options supported by 4diac FORTE.
6. [Development guidelines](https://eclipse.dev/4diac/doc/development/) - Use the development documentation when creating custom function block types or extending FORTE.
7. [Complete Eclipse 4diac documentation](https://eclipse.dev/4diac/doc/) - Browse the full documentation index for additional concepts and reference material.

### Kafka-Enabled FORTE Runtime

Kafka is an additional communication protocol for this project, not a capability supplied by a standard FORTE binary. To use the Kafka publish-subscribe models, add and configure the Kafka communication module and its dependencies, then rebuild FORTE from source for the target operating system and architecture. Deploy that rebuilt FORTE executable to the target PC before deploying the IEC 61499 application from the 4diac IDE.

See the [installation and FORTE build guide](https://eclipse.dev/4diac/doc/installation/), the [communication documentation](https://eclipse.dev/4diac/doc/communication/), and the [4diac-kafka project](https://github.com/KonstiBPC/4diac-kafka) for the relevant build and integration steps.

## Open the Models in Eclipse 4diac

1. Clone this repository.
2. Start Eclipse 4diac IDE and select a workspace.
3. Choose **File > Import > Existing Projects into Workspace**.
4. Select the repository's `4diacProject` directory as the root directory.
5. Import `VDMA_V3` and any detected tool-library project.
6. Open `VDMA_V3.sys` for the complete demonstrator or one of the `Scenario_*.sys` files for an evaluation case.

## Run a Model

1. Build and start a compatible FORTE runtime with the communication modules needed by the selected model.
2. Keep the default management endpoint at `localhost:61499`, or update the device's `MGR_ID` in the 4diac system configuration.
3. For a publish-subscribe scenario, start Kafka at `localhost:9092` or update the choreography and function-block communication parameters.
4. Map the application to the intended resource if it is not already mapped.
5. Deploy the configuration from Eclipse 4diac and monitor the event flow online.

Runtime deployment depends on the FORTE build and hardware or simulation environment. This repository provides the IEC 61499 models and research artifacts; it does not bundle a FORTE executable or Kafka broker.

## Reproducing the Evaluation

For each scenario, open the baseline and modified applications in the same `.sys` model and compare:

- Components added, replaced, or moved
- Event and data connections that must be changed
- Direct connections versus publish-subscribe bindings
- Changes required in components not directly involved in the adaptation

Use the matching PDFs under `Figures/Scenario-1/`, `Figures/Scenario-2/`, and `Figures/Scenario-3/` as visual references. The default station diagrams are under `Figures/VDMA_Station_EPCs_default/`.

## Related Projects

- [Kafka integration for Eclipse 4diac](https://github.com/KonstiBPC/4diac-kafka)
- [Apache Kafka C/C++ client library](https://github.com/confluentinc/librdkafka)
