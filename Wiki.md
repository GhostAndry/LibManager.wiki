# LibManager - Documentation

## Overview

**LibManager** is a universal library for runtime dependency loading and isolation. It allows you to:

- ✅ Automatically download Maven libraries
- ✅ Load them into an isolated classloader
- ✅ Control class resolution (parent‑first vs child‑first)
- ✅ Dynamically instantiate core modules

Perfect for Minecraft plugins, modular applications, and multi‑version scenarios.

---

## Table of Contents

1. [Installation](#installation)
2. [Quick Start](#quick-start)
3. [API Reference](#api-reference)
4. [Advanced Usage](#advanced-usage)
5. [Examples](#examples)

---

## Installation

### Gradle
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.GhostAndry:LibManager:v1.0.0'
}
```

### Maven
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.GhostAndry</groupId>
    <artifactId>LibManager</artifactId>
    <version>v1.0.0</version>
</dependency>
```

---

## Quick Start

### 1. Implement LibraryAdapter

```java
public class MyLibraryAdapter implements LibraryAdapter {
    private final JavaPlugin plugin;

    public MyLibraryAdapter(JavaPlugin plugin) {
        this.plugin = plugin;
    }

    @Override
    public File getDataFolder() {
        return plugin.getDataFolder();
    }

    @Override
    public Logger getLogger() {
        return plugin.getLogger();
    }

    @Override
    public String getPlatform() {
        return "bukkit";
    }

    @Override
    public File getPluginFile() {
        return plugin.getFile();
    }

    @Override
    public Function<String, InputStream> getResourceProvider() {
        return plugin::getResource;
    }
}
```

### 2. Create Bootstrap Class

The class that LibManager will instantiate:

```java
public class CoreBootstrap {
    
    // MUST have a no‑args constructor
    public CoreBootstrap() {
    }

    public void enable() {
        System.out.println("Bootstrap enabled!");
    }
}
```

### 3. Use LibraryLoader

```java
public class MyPlugin extends JavaPlugin {
    
    @Override
    public void onEnable() {
        try {
            LibraryAdapter adapter = new MyLibraryAdapter(this);
            LibraryLoader loader = new LibraryLoader(getDataFolder(), getLogger());
            
            List<String> libs = Arrays.asList(
                "org.yaml:snakeyaml:2.2",
                "com.google.code.gson:gson:2.10.1"
            );
            
            Object bootstrap = loader.bootstrap(
                adapter,
                libs,
                "com.example.CoreBootstrap",
                Collections.emptyList(),  // parent‑first prefixes
                Arrays.asList("com.example")  // child‑first prefixes
            );
            
            if (bootstrap instanceof CoreBootstrap) {
                ((CoreBootstrap) bootstrap).enable();
            }
        } catch (Exception e) {
            getLogger().severe("Failed to bootstrap: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

---

## API Reference

### LibraryAdapter

Interface that provides platform‑specific information.

```java
public interface LibraryAdapter {
    File getDataFolder();                          // Plugin data folder
    Logger getLogger();                            // Platform logger
    String getPlatform();                          // Platform name (e.g., "bukkit")
    File getPluginFile();                          // Plugin JAR file
    Function<String, InputStream> getResourceProvider();  // Resource provider
}
```

### LibraryLoader

Loads and instantiates modules dynamically.

```java
public class LibraryLoader {
    
    public Object bootstrap(
        LibraryAdapter adapter,
        Collection<String> libs,
        String bootstrapClassName,
        Collection<String> parentFirstPrefixes,
        Collection<String> childFirstPrefixes
    ) throws Exception
}
```

**Parameters:**
- `adapter`: Your `LibraryAdapter` implementation
- `libs`: Maven coordinates (`group:artifact:version`)
- `bootstrapClassName`: Class to instantiate (must have a no‑args constructor)
- `parentFirstPrefixes`: Packages loaded from the parent classloader first
- `childFirstPrefixes`: Packages loaded from the child classloader first

### IsolatedClassLoader

Custom classloader with selective parent‑first/child‑first behavior.

```java
public class IsolatedClassLoader extends URLClassLoader {
    public IsolatedClassLoader(
        URL[] urls,
        ClassLoader parent,
        Collection<String> parentFirst,
        Collection<String> childFirst
    )
}
```

**Behavior:**
- `java.*`, `javax.*`, `sun.*`, `jdk.*` → always parent‑first
- `parentFirst` → load from parent first
- `childFirst` → load from child first
- Default → parent‑first

### LibraryBootstrapper

Downloads libraries from Maven Central.

```java
public class LibraryBootstrapper {
    public boolean downloadLibraries(
        Collection<String> coords,
        File libDir
    )
}
```

---

## Advanced Usage

### Custom Repository

```java
LibraryBootstrapper bootstrapper = new LibraryBootstrapper(
    "https://my-custom-repo.com/maven/",
    logger
);

bootstrapper.downloadLibraries(libs, libDir);
```

### Parent‑First vs Child‑First

**Parent‑first** (default):
```
MyClass → Parent ClassLoader → Child ClassLoader
```

**Child‑first**:
```
MyClass → Child ClassLoader → Parent ClassLoader (fallback)
```

Useful for avoiding version conflicts:

```java
List<String> parentFirst = Arrays.asList(
    "org.bukkit.",
    "org.spigotmc."
);

List<String> childFirst = Arrays.asList(
    "my.custom.library."
);

loader.bootstrap(adapter, libs, className, parentFirst, childFirst);
```

### Custom Bootstrap Class

The bootstrap class can have:

1. **Empty constructor** (supported)
   ```java
   public CoreBootstrap() { }
   ```

2. **Constructor with LibraryAdapter**
   ```java
   public CoreBootstrap(LibraryAdapter adapter) { }
   ```

3. **Constructor with LibraryAdapter and Object**
   ```java
   public CoreBootstrap(LibraryAdapter adapter, Object plugin) { }
   ```

LibManager automatically tries the constructors in the order above.

---

## Examples

### Minecraft Plugin (Bukkit/Spigot)

```java
public class MyPlugin extends JavaPlugin {
    private Object coreModule;

    @Override
    public void onEnable() {
        try {
            loadCore();
            getLogger().info("Core loaded successfully!");
        } catch (Exception e) {
            getLogger().severe("Failed to load core: " + e.getMessage());
            setEnabled(false);
        }
    }

    private void loadCore() throws Exception {
        LibraryAdapter adapter = new MyLibraryAdapter(this);
        LibraryLoader loader = new LibraryLoader(getDataFolder(), getLogger());

        List<String> libs = Arrays.asList(
            "org.yaml:snakeyaml:2.2",
            "com.google.code.gson:gson:2.10.1",
            "io.github.ghostandry:libmanager:1.0.0"
        );

        coreModule = loader.bootstrap(
            adapter,
            libs,
            "com.example.minecraft.BukkitCore",
            Collections.emptyList(),
            Arrays.asList("com.example.minecraft")
        );
    }

    @Override
    public void onDisable() {
        getLogger().info("Plugin disabled.");
    }
}
```

### Standalone Application

```java
public class MyApp {
    public static void main(String[] args) throws Exception {
        File dataDir = new File("./data");
        Logger logger = LoggerFactory.getLogger("MyApp");

        LibraryAdapter adapter = new AppAdapter(dataDir);
        LibraryLoader loader = new LibraryLoader(dataDir, logger);

        List<String> libs = Arrays.asList(
            "org.apache.commons:commons-lang3:3.12.0"
        );

        Object core = loader.bootstrap(
            adapter,
            libs,
            "com.example.AppCore",
            Collections.emptyList(),
            Collections.emptyList()
        );
    }
}
```

---

## Troubleshooting

### ClassNotFoundException

**Problem**: `NoSuchMethodException: ClassName.<init>()`

**Solution**: The bootstrap class **must** have a no‑args constructor.

```java
public class MyBootstrap {
    public MyBootstrap() {  // ✅ Required
        // init code
    }
}
```

### Libraries Not Downloaded

Check:
1. Internet connection
2. Repository URL is reachable
3. Maven coordinates are correct

### Version Conflicts

Use `childFirst` prefixes to isolate libraries:

```java
Arrays.asList("com.example.mylib.")  // load the local version
```

---

## License

MIT License – see the LICENSE file

---

## Contributing

Issues and pull requests are welcome! 🚀