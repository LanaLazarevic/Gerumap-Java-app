# Gerumap Java App

Gerumap is a Java Swing application for organizing projects that contain one or more mind maps. It provides a split workspace with a tree view of projects on the left and a working panel on the right where mind maps are created and edited.

## Features
- Manage multiple projects, each containing any number of mind maps.
- Create and edit mind maps directly in the working panel.
- Undo and redo editing actions to quickly experiment or correct mistakes.
- Save projects, export them for sharing, and import existing projects back into the workspace.
- Save a mind map as a reusable template and start new mind maps from saved templates.

## Architecture and Design Patterns
Gerumap is built with a clear separation of concerns and several common design patterns:
- **Model–View–Controller (MVC):** Structures the application so the UI, data, and control logic remain decoupled.
- **Observable/Observer:** Keeps the UI in sync with underlying model changes.
- **Adapter:** Bridges components so they can work together without changing their interfaces.
- **Factory Method:** Simplifies creation of related objects while keeping construction logic centralized.
- **State:** Manages different editing or interaction modes within the application.
