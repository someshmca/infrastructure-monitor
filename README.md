# InfrastructureMonitor

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.2.1.

Project Overview: Infrastructure Monitor POC
This project is a high-performance, real-time telemetry dashboard designed to monitor massive-scale cloud infrastructure (1,000+ nodes). It serves as a technical demonstration of Angular’s next-generation reactivity model, focusing on maintaining 60 FPS UI performance under high-frequency data updates.

**1. Technical Skills & Stack**

**Framework**: Angular 19 (The latest evolution of the platform).

**Reactivity**: Angular Signals (State, Computed, and Effects).

**Architecture**: Zoneless Change Detection (Removing zone.js to reduce bundle size and execution overhead).

**Performance**: CDK Virtual Scrolling (Efficient DOM management through node recycling).

**UI/UX**: Angular Material, SCSS with Flexbox Grid, and Master-Detail Design Patterns.

**Logic**: Memoized data pipelines using Computed Signals for O(n) filtering and sorting.

**2. Project Functionality**

**Live Node Monitoring**: Tracks 1,000 servers simultaneously with CPU and Memory metrics updating every 2 seconds.

**Dynamic Analytics**: A real-time "Critical Nodes" counter that auto-updates as server health changes.

**Virtualised Data Grid**: A high-speed table that handles thousands of records without browser lag by only rendering the visible "window."

**Reactive Search & Sort**: Users can filter by Server ID/Region or sort by health metrics; the UI remains interactive even during high-velocity data updates.

**Master-Detail View**: Selecting a node opens a side panel with detailed telemetry visualizations and status history.

**3. Data Layer: Real APIs vs. JSON?**

In this POC, the data layer uses a Reactive Data Simulator rather than a hard-coded JSON file or a live external API.

Why not a static JSON file? Static files don't test performance. We need data that changes to prove the UI doesn't lag.

Why a Simulator? For a frontend architectural POC, the goal is to test UI stress-handling. By using an RxJS-powered generator in the Service, we simulate the "Payload Jitter" and "Frequency" of a real WebSocket connection.

The "Production" Reality: This architecture is "API-Ready." In a production environment, the MonitorService would be updated to:

Establish a WebSocket or Server-Sent Events (SSE) connection.

Pipe the incoming stream directly into the serverList Signal.

The rest of the app (Filtering, Sorting, UI) would remain exactly the same, proving the robustness of the design.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
# infrastructure-monitor





