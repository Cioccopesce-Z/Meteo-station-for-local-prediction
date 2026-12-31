# Meteo-Station-for-Local-Prediction

A project focused on developing an affordable, modular and flexible infrastructure connecting an ESP32-based sensor station, a dedicated computer for data processing and custom AI inference, and an application.

The main goal is to balance affordability, modularity and performance, allowing different hardware and software components to work together without requiring expensive or highly specialized infrastructure.

About

System Architecture

Components

- ESP32 / Station ("esp32-sensors") — Central communication node responsible for collecting sensor data and exchanging and forwarding information between the computer and the application.
- Computer — Dedicated processing unit responsible for receiving sensor tensors, running custom AI models and generating predictions.
- Application — Independent interface that receives and handles prediction data directly from the ESP32, without depending on the computer.

Data Flow

                 +----------------------+
                 |    ESP32 / Station   |
                 |    esp32-sensors     |
                 +----------------------+
                    |              ^
                    |              |
          Tensor    |              | CSV
          (input)   v              |
                 +----------------------+
                 |       Computer       |
                 |    Custom AI Engine  |
                 +----------------------+

                    |
                    | JSON
                    | (predictions)
                    v
                 +----------------------+
                 |     Application      |
                 +----------------------+

Communication Protocols

Direction| Data Format| Purpose
ESP32 → Computer| Tensor| Sensor input transmission
Computer → ESP32| CSV| Prediction delivery
ESP32 → Application| JSON| Prediction distribution

Architecture Notes

- The ESP32 acts as the central communication hub.
- The computer handles computationally intensive processing and AI inference.
- The application communicates directly with the ESP32 and operates independently of the computer.
- The ESP32 maintains separate communication channels with both endpoints.
- Individual components can be replaced, upgraded or developed independently.

Core Principles

- Affordability — Keep hardware and operational costs as low as reasonably possible.
- Modularity — Allow individual components to be replaced or upgraded independently.
- Flexibility — Support different sensors, processing units, AI models and application interfaces.
- Performance — Offload computationally intensive tasks to dedicated hardware while keeping communication efficient.
