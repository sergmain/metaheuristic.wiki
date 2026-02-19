# Multi-Versioning Mechanic for YAML Configurations

## Overview

Metaheuristic employs a multi-versioning system for all YAML-based configuration files. This mechanism allows the system to evolve configuration schemas over time while maintaining full backward compatibility with older versions. When a YAML document of any previous version is loaded, it is automatically and transparently upgraded through a chain of transformations until it reaches the current (latest) version.

This approach means that all business logic in the application only ever works with the latest version of a configuration, while the persistence layer can store any version that was originally provided.

## Architecture

The multi-versioning system is built on four pillars:

### 1. Versioned Data Classes (`*ParamsYamlV<N>`)

Each configuration type has a series of versioned data classes that represent the schema at a given version number. These are plain Java data objects (using Lombok `@Data`) that implement the `BaseParams` interface.

The `BaseParams` interface requires:
- `int getVersion()` - returns the version number of the params.
- `boolean checkIntegrity()` - validates the structural correctness of the data.

Every versioned data class declares its version as a `final int` field:

```java
public class SourceCodeParamsYamlV5 implements BaseParams {
    public final int version = 5;
    // ...fields specific to version 5...
}
```

The **current** (latest) version class is named without a version suffix, e.g. `SourceCodeParamsYaml`. It is structurally identical or nearly identical to the highest-numbered versioned class. This is the class that all application business logic uses.

### 2. Version-Specific Utility Classes (`*ParamsYamlUtilsV<N>`)

For each versioned data class, there is a corresponding utility class that extends `AbstractParamsYamlUtils`. This abstract class is parameterized with six generic types:

```java
abstract public class AbstractParamsYamlUtils
    <CurrT extends BaseParams, NextT extends BaseParams, NextU, PrevT, PrevU, CurrForDownT>
```

Where:
- `CurrT` - the current version's data class (e.g., `SourceCodeParamsYamlV4`)
- `NextT` - the next version's data class (e.g., `SourceCodeParamsYamlV5`)
- `NextU` - the next version's utility class (e.g., `SourceCodeParamsYamlUtilsV5`)
- `PrevT`, `PrevU`, `CurrForDownT` - types for downgrade support (often `Void` if downgrade is not supported)

Each utility class must implement:
- `int getVersion()` - returns the version this utility handles.
- `Yaml getYaml()` - returns a configured SnakeYAML `Yaml` instance for deserializing this version.
- `NextT upgradeTo(CurrT yaml)` - transforms data from this version to the next version.
- `PrevT downgradeTo(CurrForDownT yaml)` - transforms data from this version to the previous version (throws `DowngradeNotSupportedException` if unsupported).
- `NextU nextUtil()` - returns the utility for the next version in the chain, or `null` for the latest version.
- `PrevU prevUtil()` - returns the utility for the previous version, or `null` for the oldest version.
- `CurrT to(String s)` - deserializes a YAML string into this version's data class.
- `String toString(CurrT yaml)` - serializes this version's data class to a YAML string.

**Example - a mid-chain utility (V4, which upgrades to V5):**

```java
public class SourceCodeParamsYamlUtilsV4
    extends AbstractParamsYamlUtils<
        SourceCodeParamsYamlV4,       // current version data
        SourceCodeParamsYamlV5,       // next version data
        SourceCodeParamsYamlUtilsV5,  // next version utility
        Void, Void, Void>             // downgrade not supported
{
    @Override
    public int getVersion() { return 4; }

    @Override
    public SourceCodeParamsYamlV5 upgradeTo(SourceCodeParamsYamlV4 v4) {
        // ...field-by-field mapping from V4 to V5,
        //    including new fields with defaults...
    }

    @Override
    public SourceCodeParamsYamlUtilsV5 nextUtil() {
        return (SourceCodeParamsYamlUtilsV5)
            SourceCodeParamsYamlUtils.BASE_YAML_UTILS.getForVersion(5);
    }
}
```

**Example - the latest utility (V5, which upgrades to the current non-suffixed class):**

```java
public class SourceCodeParamsYamlUtilsV5
    extends AbstractParamsYamlUtils<
        SourceCodeParamsYamlV5,
        SourceCodeParamsYaml,         // upgrades to the "current" class
        Void, Void, Void, Void>       // no next utility, no downgrade
{
    @Override
    public SourceCodeParamsYaml upgradeTo(SourceCodeParamsYamlV5 v5) {
        // ...field-by-field mapping from V5 to current...
    }

    @Override
    public Void nextUtil() { return null; }  // end of chain
}
```

### 3. Registry Class (`*YamlUtils`)

Each configuration type has a top-level registry class (e.g., `SourceCodeParamsYamlUtils`) that:
- Instantiates all version-specific utility classes as `private static final` singletons.
- Designates the latest utility as `DEFAULT_UTILS`.
- Creates a `BaseYamlUtils<T>` instance called `BASE_YAML_UTILS` with a `Map<Integer, AbstractParamsYamlUtils>` mapping version numbers to their utility instances.

```java
public class SourceCodeParamsYamlUtils {

    private static final SourceCodeParamsYamlUtilsV1 YAML_UTILS_V_1 = new SourceCodeParamsYamlUtilsV1();
    private static final SourceCodeParamsYamlUtilsV2 YAML_UTILS_V_2 = new SourceCodeParamsYamlUtilsV2();
    // ...
    private static final SourceCodeParamsYamlUtilsV5 YAML_UTILS_V_5 = new SourceCodeParamsYamlUtilsV5();
    private static final SourceCodeParamsYamlUtilsV5 DEFAULT_UTILS = YAML_UTILS_V_5;

    public static final BaseYamlUtils<SourceCodeParamsYaml> BASE_YAML_UTILS = new BaseYamlUtils<>(
        Map.of(
            1, YAML_UTILS_V_1,
            2, YAML_UTILS_V_2,
            3, YAML_UTILS_V_3,
            4, YAML_UTILS_V_4,
            5, YAML_UTILS_V_5
        ),
        DEFAULT_UTILS
    );
}
```

### 4. Core Engine (`BaseYamlUtils`)

`BaseYamlUtils<T>` is the generic engine that orchestrates version detection, upgrade chains, and downgrade chains. It is parameterized with the current (latest) data class type `T extends BaseParams`.

**Key methods:**

- **`T to(String s)`** - Deserializes any version of YAML into the current version:
  1. Extracts the `version` field from the raw YAML string using `YamlForVersioning.getParamsVersion(s)`.
  2. Looks up the utility for that version.
  3. Deserializes the YAML into the corresponding versioned data class using `yamlUtils.to(s)`.
  4. Iteratively calls `upgradeTo()` and follows `nextUtil()` until the chain ends.
  5. Calls `checkIntegrity()` on the final result.

- **`String toString(BaseParams baseParams)`** - Serializes the current version to YAML.

- **`String toStringAsVersion(BaseParams baseParamsYaml, int version)`** - Serializes to a specific older version by downgrading through the chain (following `downgradeTo()` and `prevUtil()`).

## Version Detection

The version number is extracted from the YAML document before deserialization. `YamlForVersioning.getParamsVersion(String s)` parses only the `version` field from the YAML using a dedicated SnakeYAML `Constructor` configured for `ParamsVersion.class` with `setSkipMissingProperties(true)`, meaning all other fields are ignored during version detection. If the `version` field is absent, version 1 is assumed as the default.

## Upgrade Chain Flow

When loading a YAML string, the following chain executes:

```
Raw YAML string (version N)
    |
    v
YamlForVersioning.getParamsVersion()  ==>  detects version N
    |
    v
BaseYamlUtils.getForVersion(N)  ==>  UtilsVN
    |
    v
UtilsVN.to(string)  ==>  ParamsYamlVN (deserialized)
    |
    v
UtilsVN.upgradeTo(ParamsYamlVN)  ==>  ParamsYamlV(N+1)
    |
    v
UtilsVN.nextUtil()  ==>  UtilsV(N+1)
    |
    v
  ... repeat until nextUtil() returns null ...
    |
    v
ParamsYaml (current version)  <==  checkIntegrity()
```

For example, loading a version 1 SourceCode config with 5 versions defined:

```
V1 yaml  ==>  UtilsV1.to()  ==>  V1 object
  ==>  UtilsV1.upgradeTo()  ==>  V2 object
  ==>  UtilsV2.upgradeTo()  ==>  V3 object
  ==>  UtilsV3.upgradeTo()  ==>  V4 object
  ==>  UtilsV4.upgradeTo()  ==>  V5 object
  ==>  UtilsV5.upgradeTo()  ==>  SourceCodeParamsYaml (current)
```

## Downgrade Chain Flow

When serializing to an older version (via `toStringAsVersion()`), the reverse chain executes. Starting from the default (latest) utility, it iteratively calls `downgradeTo()` and follows `prevUtil()` until the target version is reached. Note that downgrade support is optional - many configurations only support upgrades and will throw `DowngradeNotSupportedException` if downgrade is attempted.

## How to Add a New Version

When the schema needs to evolve, follow these steps:

1. **Create a new versioned data class** - e.g., `FooParamsYamlV(N+1)` with the new schema. Copy the existing current non-suffixed data class (which represents the previous latest version) and rename it with a `V(N+1)` suffix. Suffix all inner classes with `V(N+1)` as well.

2. **Update the current data class** - Modify the non-suffixed `FooParamsYaml` to reflect the new schema changes. Increment its `version` field to `N+1`.

3. **Create a new utility class** - `FooParamsYamlUtilsV(N+1)` extending `AbstractParamsYamlUtils`. Implement `upgradeTo()` with the mapping from `V(N+1)` to the new current class. `nextUtil()` should return `null`, as this is now the last in the chain.

4. **Update the previous latest utility** - The old `FooParamsYamlUtilsVN` now needs to:
    - Change its `NextT` generic type from the current class to `FooParamsYamlV(N+1)`.
    - Change its `NextU` generic type to `FooParamsYamlUtilsV(N+1)`.
    - Update `upgradeTo()` to map from `VN` to `V(N+1)` instead of to the current class.
    - Update `nextUtil()` to return the `V(N+1)` utility.

5. **Update the registry** - In `FooParamsYamlUtils`, add the new utility instance, update `DEFAULT_UTILS` to point to it, and add it to the version map.

## Package Organization

The multi-versioning components are organized into two package hierarchies:

- **Data classes**: `ai.metaheuristic.api.data.<config_name>/` - Contains all versioned data classes (`*ParamsYamlV1`, `*ParamsYamlV2`, ...) and the current non-suffixed class.
- **Utility classes**: `ai.metaheuristic.commons.yaml.<config_name>/` - Contains all version-specific utilities (`*ParamsYamlUtilsV1`, ...) and the registry class (`*ParamsYamlUtils`).
- **Versioning framework**: `ai.metaheuristic.commons.yaml.versioning/` - Contains the reusable base classes (`BaseYamlUtils`, `AbstractParamsYamlUtils`, `ParamsYamlUtilsFactory`, `YamlForVersioning`).

## Configurations Using This Pattern

This multi-versioning mechanic is applied across many configuration types in the project, including but not limited to: SourceCode, SourceCodeStored, Task, TaskFile, Function, Environment, Batch, Variable, DataStorage, Auth, Scheme, BundleCfg, and others - each with its own independent version chain.
