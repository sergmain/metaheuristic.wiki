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

**IMPORTANT: All non-latest versioned data classes are immutable schemas.** Once a versioned class (e.g. `*ParamsYamlV3`) has been created as a frozen snapshot, its field structure must never be modified — no fields may be added, removed, or renamed. These classes represent the exact schema at that version number and serve as stable reference points for the upgrade chain. Only the version-less (latest) class may be modified with new schema changes.

The **current** (latest) version class is named without a version suffix, e.g. `SourceCodeParamsYaml`. **This class must be kept as a copy of the highest-numbered versioned class** (e.g. if the latest version is V5, then `SourceCodeParamsYaml` and `SourceCodeParamsYamlV5` must have the same fields and structure). The version-less class may contain minor refinements such as additional interface implementations or improved validation messages, but the data schema must remain identical. All inner classes in the version-less class are named without a version suffix (e.g. `Process` instead of `ProcessV5`). This is the only class that application business logic works with.

> **⚠ CRITICAL RULE: The version-less class and the highest-numbered versioned class MUST HAVE THE SAME SET OF FIELDS — always.** If a field exists in the version-less class, it must also exist in the latest versioned class, and vice versa. A mismatch between these two classes is a bug. Serialization uses the version-less class, but deserialization goes through the versioned class — so any field present in the serialized YAML but missing from the versioned class will cause a deserialization error (`Unable to find property`). This rule applies to all fields, including `@Nullable` ones.

**Exception — `@Nullable` fields do not require a version bump.** If a new field is declared as `@Nullable`, it can be added directly to both the version-less class and the corresponding highest-numbered versioned class without creating a new version. Because SnakeYAML is configured with `setSkipMissingProperties(true)`, older YAML documents that lack the new field will deserialize successfully — the field will simply remain `null`. This avoids unnecessary version proliferation for backward-compatible, optional additions.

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

This is the most common task when working with the multi-versioning system. Below is a detailed walkthrough. Suppose the current latest version is V5 and you need to create V6.

At the start, `FooParamsYamlV5` and `FooParamsYaml` (version 5) have the same set of fields. At the end, `FooParamsYamlV5` is the frozen old schema, and `FooParamsYamlV6` and `FooParamsYaml` (version 6) have the same set of fields — the CRITICAL RULE holds again, now for V6.

### Step 1. Update the current (version-less) data class

Modify `FooParamsYaml` with your schema changes (add/remove/rename fields, add new inner classes, etc.). Increment its version field:

```java
// Before
public final int version = 5;

// After
public final int version = 6;
```

The inner classes in `FooParamsYaml` stay without version suffixes. `FooParamsYamlV5` is not touched — it stays the exact V5 schema, so documents stored as version 5 keep loading.

### Step 2. Create the new versioned data class

Copy the **modified** version-less data class (`FooParamsYaml` as it is after Step 1) and rename the copy to `FooParamsYamlV6`. The copy carries the NEW schema — the same set of fields as `FooParamsYaml` — because every document written from now on carries `version: 6` and is read back through `FooParamsYamlV6` (see the CRITICAL RULE). Rename all inner classes to include the version suffix:
- `Process` becomes `ProcessV6`
- `Variable` becomes `VariableV6`
- etc.

Set `public final int version = 6;` in the new class.

Remember: after this step, `FooParamsYamlV5` is the frozen snapshot of the old schema and must never be modified, while `FooParamsYamlV6` and `FooParamsYaml` both carry the new schema. `FooParamsYamlV6` stays a copy of `FooParamsYaml` for as long as V6 is the latest version; it becomes frozen in its turn when V7 is added.

### Step 3. Create the new utility class

Create `FooParamsYamlUtilsV6` that upgrades from `FooParamsYamlV6` to `FooParamsYaml`. Since this is the latest version, its `nextUtil()` returns `null`:

```java
public class FooParamsYamlUtilsV6
    extends AbstractParamsYamlUtils<
        FooParamsYamlV6,     // current versioned data
        FooParamsYaml,       // upgrades to the version-less (latest) class
        Void,                // no next utility (end of chain)
        Void, Void, Void>    // downgrade not supported
{
    @Override
    public int getVersion() { return 6; }

    @Override
    public Yaml getYaml() { return YamlUtils.init(FooParamsYamlV6.class); }

    @Override
    public FooParamsYaml upgradeTo(FooParamsYamlV6 v6) {
        v6.checkIntegrity();
        FooParamsYaml p = new FooParamsYaml();
        // ... map all fields from v6 to p - both classes have the same set of fields ...
        p.checkIntegrity();
        return p;
    }

    @Override
    public Void nextUtil() { return null; }  // end of chain

    @Override
    public Void prevUtil() { return null; }

    @Override
    public Void downgradeTo(Void yaml) {
        throw new DowngradeNotSupportedException();
    }

    @Override
    public FooParamsYamlV6 to(String s) {
        final FooParamsYamlV6 p = getYaml().load(s);
        // ... validate ...
        return p;
    }

    @Override
    public String toString(FooParamsYamlV6 yaml) {
        return getYaml().dump(yaml);
    }
}
```

### Step 4. Rewire the previous latest utility

The old `FooParamsYamlUtilsV5` was previously the end of the chain (upgrading V5 directly to FooParamsYaml). Now it must upgrade to V6 instead and point to V6 as the next link:

```java
// BEFORE (V5 was the last in the chain):
public class FooParamsYamlUtilsV5
    extends AbstractParamsYamlUtils<
        FooParamsYamlV5,
        FooParamsYaml,       // was upgrading to version-less
        Void,                // no next utility
        Void, Void, Void>

// AFTER (V5 now upgrades to V6):
public class FooParamsYamlUtilsV5
    extends AbstractParamsYamlUtils<
        FooParamsYamlV5,
        FooParamsYamlV6,             // now upgrades to V6
        FooParamsYamlUtilsV6,        // next utility is V6
        Void, Void, Void>
```

Update the methods accordingly:
- `upgradeTo()`: change return type from `FooParamsYaml` to `FooParamsYamlV6`, map V5 fields to V6 fields. This is where the schema change is actually applied: defaults for new fields and conversion of changed ones (e.g. `DispatcherEventYamlUtilsV2` turns the enum `event` of V2 into the `String` of V3 via `name()`).
- `nextUtil()`: return `FooParamsYamlUtils.BASE_YAML_UTILS.getForVersion(6)` instead of `null`.

### Step 5. Update the registry

In `FooParamsYamlUtils`, register the new utility and set it as default:

```java
// Add the new utility instance
private static final FooParamsYamlUtilsV6 YAML_UTILS_V_6 = new FooParamsYamlUtilsV6();

// Update DEFAULT_UTILS to point to the new latest
private static final FooParamsYamlUtilsV6 DEFAULT_UTILS = YAML_UTILS_V_6;

// Add to the version map
public static final BaseYamlUtils<FooParamsYaml> BASE_YAML_UTILS = new BaseYamlUtils<>(
    Map.of(
        1, YAML_UTILS_V_1,
        2, YAML_UTILS_V_2,
        3, YAML_UTILS_V_3,
        4, YAML_UTILS_V_4,
        5, YAML_UTILS_V_5,
        6, YAML_UTILS_V_6    // new entry
    ),
    DEFAULT_UTILS
);
```

### Summary checklist

- [ ] Version-less data class updated with new schema changes and incremented version field
- [ ] New versioned data class created (`*V6`) as a copy of the **updated** version-less class — the same set of fields — with all inner classes suffixed
- [ ] All previously created versioned data classes (`*V1` through `*V5`) are left untouched — their field structures are immutable
- [ ] New utility class created (`*UtilsV6`) with `upgradeTo()` mapping V6 to version-less, `nextUtil()` returns null
- [ ] Previous utility (`*UtilsV5`) rewired: generic types changed, `upgradeTo()` now maps V5 to V6, `nextUtil()` returns V6 utility
- [ ] Registry updated: new utility added to the map, `DEFAULT_UTILS` updated

## Package Organization

The multi-versioning components are organized into two package hierarchies:

- **Data classes**: `ai.metaheuristic.api.data.<config_name>/` - Contains all versioned data classes (`*ParamsYamlV1`, `*ParamsYamlV2`, ...) and the current non-suffixed class.
- **Utility classes**: `ai.metaheuristic.commons.yaml.<config_name>/` - Contains all version-specific utilities (`*ParamsYamlUtilsV1`, ...) and the registry class (`*ParamsYamlUtils`).
- **Versioning framework**: `ai.metaheuristic.commons.yaml.versioning/` - Contains the reusable base classes (`BaseYamlUtils`, `AbstractParamsYamlUtils`, `ParamsYamlUtilsFactory`, `YamlForVersioning`).

## Configurations Using This Pattern

This multi-versioning mechanic is applied across many configuration types in the project, including but not limited to: SourceCode, SourceCodeStored, Task, TaskFile, Function, Environment, Batch, Variable, DataStorage, Auth, Scheme, BundleCfg, and others - each with its own independent version chain.


---

# Multi-Versioning Mechanic for JSON Configurations

## Overview

In addition to the YAML mechanic described above, the project provides a parallel JSON-based multi-versioning system with identical semantics. It is used when a configuration is persisted as JSON (for example, in a database `TEXT`/`LONGTEXT`/`MEDIUMTEXT` column) rather than as a YAML file. The conceptual model — frozen versioned classes, a version-less current class, per-version utilities forming an upgrade chain, a registry, and a core engine — is exactly the same. Only the serialization format and the names of the framework classes differ.

The JSON variant is the right choice for params stored inline on JPA entities (e.g. `RG_PRODUCT_PROJECT.PARAMS`, `RG_PRODUCT_PROJECT.BACK_REFERENCES`). Business logic still works only with the version-less class; the database may hold any prior version.

## JSON-Specific Class Mapping

The JSON framework mirrors the YAML one class-for-class. The naming convention drops the `Yaml` infix:

| Concern | YAML framework | JSON framework |
|---|---|---|
| Versioned data class | `FooParamsYamlV<N>` | `FooParamsV<N>` |
| Version-less data class | `FooParamsYaml` | `FooParams` |
| Per-version utility | `FooParamsYamlUtilsV<N>` | `FooParamsJsonUtilsV<N>` |
| Registry | `FooParamsYamlUtils` (`BASE_YAML_UTILS`) | `FooParamsUtils` (`BASE_JSON_UTILS`) |
| Abstract utility base | `AbstractParamsYamlUtils` | `AbstractParamsJsonUtils` |
| Core engine | `BaseYamlUtils<T>` | `BaseJsonUtils<T>` |
| Version detection | `YamlForVersioning.getParamsVersion` | `JsonForVersioning.getParamsVersion` |
| Framework package | `ai.metaheuristic.commons.yaml.versioning` | `ai.metaheuristic.commons.json.versioning_json` |

All the invariants from the YAML section apply unchanged, in particular:

> **⚠ CRITICAL RULE: the version-less class and the highest-numbered versioned class MUST HAVE THE SAME SET OF FIELDS.** A field present in the serialized JSON but missing from the versioned class causes a deserialization error. The version-less class is what serialization uses; deserialization goes through the versioned class.

The `BaseParams` contract is also identical: each data class declares `public final int version = <N>;`, and Lombok `@Data` generates the `getVersion()` getter that satisfies the interface. **Do not hand-write a `getVersion()` method** — a hand-written `@JsonIgnore`-annotated getter hides the `version` field from Jackson, which then omits it from the serialized JSON and breaks version detection on read-back.

## JSON Utility Example (latest, single-version chain)

When a config has only V1 so far, the V1 utility is simultaneously the chain head and the producer of the version-less class. Inner types are mapped element-by-element, exactly as in the YAML latest-utility example:

```java
public class FooParamsJsonUtilsV1
    extends AbstractParamsJsonUtils<
        FooParamsV1,     // current versioned data
        FooParams,       // upgrades to the version-less (latest) class
        Void,            // no next utility (end of chain)
        Void, Void, Void>
{
    @Override
    public int getVersion() { return 1; }

    @Override
    public FooParams upgradeTo(FooParamsV1 src) {
        src.checkIntegrity();
        FooParams trg = new FooParams();
        // version is `public final int version = 1` on both sides; nothing to copy.
        src.items.stream().map(this::toItem)
            .collect(Collectors.toCollection(() -> trg.items));
        trg.checkIntegrity();
        return trg;
    }

    private FooParams.Item toItem(FooParamsV1.Item src) {
        FooParams.Item trg = new FooParams.Item();
        // ... copy every field ...
        return trg;
    }

    @Override
    public Void nextUtil() { return null; }  // end of chain

    @Override
    public Void prevUtil() { return null; }

    @Override
    public Void downgradeTo(Void unused) {
        throw new DowngradeNotSupportedException();
    }

    @Override
    public FooParamsV1 to(String s) {
        try {
            return BaseJsonUtils.getMapper().readValue(s, FooParamsV1.class);
        }
        catch (JsonProcessingException e) {
            throw new ParamsProcessingException("Error: " + e.getMessage(), e);
        }
    }

    @Override
    public String toString(FooParamsV1 json) {
        try {
            return BaseJsonUtils.getMapper().writeValueAsString(json);
        }
        catch (JsonProcessingException e) {
            throw new ParamsProcessingException("Error: " + e.getMessage(), e);
        }
    }
}
```

The registry is the JSON analogue of the YAML one:

```java
public class FooParamsUtils {

    private static final FooParamsJsonUtilsV1 UTILS_V_1 = new FooParamsJsonUtilsV1();
    private static final FooParamsJsonUtilsV1 DEFAULT_UTILS = UTILS_V_1;

    @SuppressWarnings({"rawtypes", "unchecked"})
    public static final BaseJsonUtils<FooParams> BASE_JSON_UTILS =
        new BaseJsonUtils<>(
            (Map) Map.of(
                1, (AbstractParamsJsonUtils) UTILS_V_1
            ),
            (AbstractParamsJsonUtils) DEFAULT_UTILS
        );
}
```

Callers use `FooParamsUtils.BASE_JSON_UTILS.to(jsonString)` to read (returns the version-less class, upgrading through the chain) and `FooParamsUtils.BASE_JSON_UTILS.toString(fooParams)` to write. The "How to Add a New Version" walkthrough from the YAML section applies verbatim, substituting the JSON class names from the table above.

## Version Detection in JSON

`JsonForVersioning.getParamsVersion(String json)` extracts the **top-level** `version` field from the JSON using a streaming Jackson `JsonParser`, without building a full object tree. It walks the token stream of the root object and:

- considers only `FIELD_NAME` tokens that are direct children of the root object;
- skips the value subtree of every non-`version` field via `skipChildren()`;
- returns the integer value of the first top-level `"version"` field whose value is a `VALUE_NUMBER_INT`;
- ignores any `version` field nested inside a child object or array — only the top-level field counts;
- defaults to version 1 when no top-level `version` field is present.

The input is assumed to be well-formed JSON produced by this codebase. The detector does not defend against malformed or adversarial JSON.

> **Historical note.** A prior implementation of `JsonForVersioning.getParamsVersion` called `skipChildren()` while positioned at the root `START_OBJECT`, which consumed the entire object body; the loop guard `while (nextToken() != END_OBJECT)` then spun forever because end-of-stream returns `null` (which is `!= END_OBJECT`). The corrected implementation iterates on `FIELD_NAME` tokens and treats top-level matches only. This bug was latent until the first database-backed JSON params consumer exercised the read path.
