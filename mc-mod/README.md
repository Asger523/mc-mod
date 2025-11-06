# mc-mod

## Overview

This is a Minecraft server-side plugin for PaperMC with BungeeCord support that enables cross-server communication and messaging.

## Project Structure

```
mc-mod
├── src
│   └── main
│       ├── java
│       │   └── com
│       │       └── yourname
│       │           └── mcmod
│       │               └── Main.java
│       └── resources
│           └── plugin.yml
├── build.gradle
├── settings.gradle
└── README.md
```

## Features

- BungeeCord plugin messaging support
- Cross-server communication
- Player count tracking across network
- Extensible message handling system

## Setup Instructions

### 1. Clone and Build

1. Clone the repository to your local machine.
2. Open the project in your preferred IDE (VS Code recommended with Java Extension Pack).
3. Ensure you have Gradle installed or use the Gradle wrapper:
   ```sh
   gradle wrapper
   ```
4. Build the plugin:
   ```sh
   gradlew build
   ```
   The compiled JAR will be in `build/libs/MyPlugin-1.0.0.jar`

### 2. Install on PaperMC Server

1. Place the generated `.jar` file into the `plugins` folder of your PaperMC server.
2. Configure your PaperMC server for BungeeCord:

   **In `config/paper-global.yml`:**

   ```yaml
   proxies:
     bungee-cord:
       online-mode: false
     velocity:
       enabled: false
   ```

   **In `spigot.yml`:**

   ```yaml
   settings:
     bungeecord: true
   ```

### 3. Configure BungeeCord

1. Ensure your BungeeCord proxy is properly configured with your PaperMC servers.
2. Connect your servers in BungeeCord's `config.yml`:
   ```yaml
   servers:
     lobby:
       address: localhost:25565
     survival:
       address: localhost:25566
   ```
3. Start your BungeeCord proxy.
4. Start your PaperMC servers.
5. Check the console for "Plugin has been enabled!" message.

## Usage

- The plugin automatically registers BungeeCord messaging channels on startup.
- Cross-server messages are logged in the console.
- Extend the `onPluginMessageReceived` method in `Main.java` to add custom message handling.

## Requirements

- Java 21 or higher
- PaperMC 1.21.4 or compatible version
- BungeeCord proxy server

## License

This project is licensed under the MIT License.
