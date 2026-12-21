# Architecture

## Overview
__Controllable Character__ uses a modular architecture.

```mermaid
flowchart TB
    A(Application)
    B(InputManager)
    C(InputMapping)
    D(KeyboardInput)
    E(MouseInput)
    F(GamepadInput)

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F

```

## Application
Manages whole lifecycle of applicaitons.

## Input
Manages the keyboard, mouse & gamepad input operations.