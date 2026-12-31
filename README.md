# Meteo-station-for-local-prediction
it is a project about developing an infrastrucure chaining a sensor's station using esp32, a distacched computer for elaborating the data with a custom AI and AN application. the idea at the botton Is afforfability, modularity and in general flessibility while maintaining performance

about:
System Architecture

The architecture is based on three main components:

- ESP32 / Station ("esp32-sensors") — Central node responsible for collecting, exchanging and forwarding data.
- Computer — Processes incoming tensors and generates predictions.
- Application — Receives and handles prediction data directly from the ESP32.

Data Flow

flowchart TD
    ESP["ESP32 / Station<br/>esp32-sensors"]
    PC["Computer"]
    APP["Application"]

    ESP -->|"Tensor (input data)"| PC
    PC -->|"CSV (predictions)"| ESP
    ESP -->|"JSON (predictions)"| APP

    classDef esp fill:#34305c,stroke:#9b8bff,color:#fff,stroke-width:2px
    classDef pc fill:#263b50,stroke:#70baff,color:#fff,stroke-width:2px
    classDef app fill:#354b3d,stroke:#83d6a0,color:#fff,stroke-width:2px

    class ESP esp
    class PC pc
    class APP app

Communication Protocols

Direction| Data format| Purpose
ESP32 → Computer| Tensor| Input data transmission
Computer → ESP32| CSV| Prediction delivery
ESP32 → Application| JSON| Prediction transmission

The ESP32 maintains two separate communication channels: one with the Computer for data processing and another with the Application for prediction delivery.
