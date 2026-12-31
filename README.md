Meteo-Station-for-Local-Prediction

A project focused on developing an affordable, modular and flexible infrastructure that connects a sensor station based on ESP32, a dedicated computer for data processing and custom AI inference, and an application for accessing prediction data.

The main goal is to achieve a balance between affordability, modularity and performance, allowing different hardware and software components to be integrated without requiring an expensive or highly specialized infrastructure.

About

System Architecture

The infrastructure consists of three main components:

Components

- ESP32 / Station ("esp32-sensors") — The central communication node. Responsible for collecting sensor data and exchanging and forwarding information between the computer and the application.
- Computer — A dedicated processing unit responsible for receiving sensor tensors, running custom AI models and generating predictions.
- Application — An independent interface that receives and handles prediction data directly from the ESP32, without requiring a connection to the computer.

Data Flow

flowchart TD
    ESP["ESP32 / Station<br/>esp32-sensors"]
    PC["Computer<br/>AI Processing"]
    APP["Application"]

    ESP -->|"Tensor (input data)"| PC
    PC -->|"CSV (predictions)"| ESP
    ESP -->|"JSON (predictions)"| APP

    classDef esp fill:#34305c,stroke:#8b80d0,color:#fff
    classDef pc fill:#263b50,stroke:#609acb,color:#fff
    classDef app fill:#354b3d,stroke:#75b98a,color:#fff

    class ESP esp
    class PC pc
    class APP app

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
- The architecture is designed to support modular hardware and software replacements without requiring a complete system redesign.

Core Principles

- Affordability — Keep hardware and operational costs as low as reasonably possible.
- Modularity — Allow individual components to be replaced, upgraded or developed independently.
- Flexibility — Support different sensors, processing units, AI models and application interfaces.
- Performance — Offload computationally intensive tasks to dedicated hardware while keeping communication efficient.
