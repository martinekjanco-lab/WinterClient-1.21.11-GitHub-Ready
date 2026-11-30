# Winter Client

Fabric client-side mod for Minecraft 1.21.11.

## Requirements
- Java 21
- Gradle 9.2.1 or newer compatible with Fabric Loom 1.14.x

## Build
From this directory, run:

```bash
gradle clean build
```

The compiled mod is:

`build/libs/winterclient-1.0.0.jar`

Install the compiled JAR in the Minecraft `mods` folder together with Fabric Loader and Fabric API for Minecraft 1.21.11.

## GitHub Actions
The included `.github/workflows/build.yml` builds the project on pushes to `main` and on manual workflow dispatch. The workflow verifies that the output JAR contains `fabric.mod.json` and the client entrypoint class before uploading it.
