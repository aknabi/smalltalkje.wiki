## System Architecture

Smalltalkje follows a modular architecture with several interacting subsystems that collectively provide a complete Smalltalk environment. The system divides into distinct layers, each with specific responsibilities.

### High-Level Architecture

```ascii
+---------------------------------+
|         Smalltalk Image         |
| (Objects, Classes, Methods, etc)|
+---------------------------------+
|       Virtual Machine (VM)      |
| +-----------------------------+ |
| |     Bytecode Interpreter    | |
| +-----------------------------+ |
| |      Memory Management      | |
| +-----------------------------+ |
| |      Primitive Operations   | |
| +-----------------------------+ |
+---------------------------------+
|         Platform Support        |
| (ESP32, Mac, I/O, WiFi, etc)    |
+---------------------------------+
```

### Key Architectural Components

#### 1. Memory Management System
- **Object Model**: Objects are referenced via indexes into an object table that holds metadata.
- **Reference Counting**: Simple, efficient memory reclamation using reference counting.
- **Split Memory Model**: Unique design that allows storing immutable objects in Flash memory while keeping mutable objects in RAM.
- **Efficient Allocation**: Multi-strategy object allocation with size-specific free lists to minimize fragmentation.
- **Byte Objects**: Special handling for strings, byte arrays, and other binary data.