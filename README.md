# Meteo-station-for-local-prediction
it is a project about developing an infrastrucure chaining a sensor's station using esp32, a distacched computer for elaborating the data with a custom AI and AN application. the idea at the botton Is afforfability, modularity and in general flessibility while maintaining performance

about:
System Architecture

Components

- ESP32 / Station ("esp32-sensors") — Central node responsible for collecting, exchanging and forwarding data between the computer and the application.
- Computer — Processes incoming tensors and generates predictions.
- Application — Receives and handles prediction data directly from the ESP32, independently of the computer.

Data Flow

flowchart TD
    ESP["ESP32 / Station<br/>esp32-sensors"]
    PC["Computer"]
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

Direction| Data format| Purpose
ESP32 → Computer| Tensor| Input data transmission
Computer → ESP32| CSV| Prediction delivery
ESP32 → Application| JSON| Prediction distribution

Architecture Notes

- The ESP32 acts as the central communication node.
- The computer handles tensor processing and prediction generation.
- The application communicates with the ESP32 without depending on the computer.
- The ESP32 maintains independent communication links with both endpoints.
