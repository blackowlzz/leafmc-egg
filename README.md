# Leaf Minecraft - Pterodactyl Egg

A Pterodactyl panel egg for **[Leaf](https://leafmc.one)**, a high-performance Paper fork that stays close to vanilla behavior.

## Key Features

* **Auto-download:** Queries the official API (`api.leafmc.one/v2`) to pull your chosen version or the latest build.
* **Pre-optimized:** Automatically generates `config/leaf-global.yml` on first install with safe performance tweaks.
* **Java selection:** Supports Java 8 through Java 25 (GraalVM).
* **Safe updates:** Renames old JAR files to `server.jar.old` before downloading a new build.
* **Auto-config:** Syncs server ports and IP addresses with `server.properties`.

## Installation

1. Save or download the egg JSON file.
2. Go to your Pterodactyl **Admin Panel**.
3. Open **Nests** and select **Minecraft** (or create a new Nest).
4. Click **Import Egg** and choose the JSON file.
5. Create a new server using the imported **Leaf** egg.

## Variables

| Variable | Description | Default | User Editable |
| :--- | :--- | :--- | :---: |
| `MINECRAFT_VERSION` | Minecraft version to download (e.g. `1.20.4`, `1.21`). Set to `latest` for the newest version. | `latest` | **Yes** |
| `BUILD_NUMBER` | Specific Leaf build number. Set to `latest` for the newest build. | `latest` | **Yes** |
| `SERVER_JARFILE` | Name of the executable server JAR file. | `server.jar` | **Yes** |
| `DL_PATH` | Direct custom download URL for custom JAR files. | *empty* | **No** |

## Java Versions

The egg includes Docker containers for various Java runtimes:

* **Java 25 (GraalVM JDK):** `ghcr.io/rikodev/pterodactyl-graalvm:25-JDK`
* **Java 21 (MC 1.20.5+):** `ghcr.io/pterodactyl/yolks:java_21`
* **Java 17 (MC 1.18 to 1.20.4):** `ghcr.io/pterodactyl/yolks:java_17`
* **Java 16:** `ghcr.io/pterodactyl/yolks:java_16`
* **Java 11:** `ghcr.io/pterodactyl/yolks:java_11`
* **Java 8:** `ghcr.io/pterodactyl/yolks:java_8`

## Default Performance Tweaks

On first boot, the script writes these safe defaults to `config/leaf-global.yml`:

```yaml
async:
  async-pathfinding:
    enabled: true
  async-playerdata-save:
    enabled: true
  async-chunk-send:
    enabled: true
performance:
  dab:
    enabled: true
    dont-enable-if-in-water: true
  dont-save-entity:
    dont-save-primed-tnt: true
    dont-save-falling-block: true
