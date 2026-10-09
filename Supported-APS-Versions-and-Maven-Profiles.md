# Supported APS Versions & Maven Profiles

The Alfresco Process Services SDK uses Maven profiles to manage dependencies, container images, and runtime parameters for specific versions of Alfresco Process Services.

---

## Supported Version Matrix

The SDK 3.x series supports a wide range of APS versions across major releases:

| APS Version | Profile ID | Required JDK | Spring Boot | Spring Framework | Elasticsearch | PostgreSQL |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **26.1.0** | `aps26.1.0` | **Java 21** | 4.0.3 | 7.0.5 | 9.3.1 | 17 |
| **25.4.0** | `aps25.4.0` | **Java 17** | 3.5.14 | 6.2.18 | 8.19.8 | 13.12 |
| **25.3.0** | `aps25.3.0` | **Java 17** | 3.5.7 | 6.2.12 | 8.18.8 | 13.12 |
| **25.2.4** *(default)* | `aps25.2.4` | **Java 17** | 3.5.1 | 6.2.6 | 8.18.0 | 13.12 |
| **25.2.0 - 25.2.3** | `aps25.2.x` | **Java 17** | 3.4.x | 6.2.x | 8.16.x - 8.17.x | 13.12 |
| **25.1.0 - 25.1.1** | `aps25.1.x` | **Java 17** | 3.3.x | 6.1.x | 8.15.x | 13.12 |
| **24.7.0 - 24.7.1** | `aps24.7.x` | **Java 17** | 3.3.x | 6.1.x | 8.14.x | 13.12 |
| **24.6.0** | `aps24.6.0` | **Java 17** | 3.2.x | 6.1.x | 8.13.x | 13.12 |
| **24.5.0** | `aps24.5.0` | **Java 17** | 3.2.x | 6.1.x | 8.13.x | 13.12 |
| **24.4.0 - 24.4.7** | `aps24.4.x` | **Java 17** | 3.2.x | 6.1.x | 8.13.x | 13.12 |
| **24.3.0 - 24.3.1** | `aps24.3.x` | **Java 17** | 3.2.x | 6.1.x | 8.13.x | 13.12 |
| **24.2.0 - 24.2.1** | `aps24.2.x` | **Java 17** | 3.2.x | 6.1.5 | 8.13.0 | 13.12 |
| **24.1.0** | `aps24.1.0` | **Java 17** | 3.1.8 | 6.0.17 | 7.17.18 | 13.12 |

---

## How to Switch Profiles

### Option A: Command Line Flag (`-P`)
You can target any supported APS version without editing `pom.xml` by passing the `-P` parameter:

```bash
# Build and run unit tests for APS 26.1.0
mvn clean test -Paps26.1.0

# Build and start Docker stack for APS 24.1.0
mvn clean install docker:build docker:start -Paps24.1.0
```

### Option B: Change Default Profile in `pom.xml`
To permanently set your project's default APS version:

1. Open `pom.xml`.
2. Locate the desired `<profile>` (e.g. `aps26.1.0`).
3. Set `<activeByDefault>true</activeByDefault>`:
   ```xml
   <profile>
       <id>aps26.1.0</id>
       <activation>
           <activeByDefault>true</activeByDefault>
       </activation>
       ...
   </profile>
   ```
4. Ensure all other `<activeByDefault>` tags in other profiles are set to `false`.

### Automatic Resolution in `run.sh`
The `./run.sh` script automatically reads the active `aps.version` dynamically from Maven:
```bash
export APS_VERSION=$(mvn help:evaluate -Dexpression=aps.version -q -DforceStdout)
```
When you run `./run.sh build_start`, it automatically compiles and deploys using the active profile.
