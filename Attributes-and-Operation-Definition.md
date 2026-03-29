# Attributes and Operation Definition

Manifold uses a declarative, attribute-driven model to define operations that can be exposed simultaneously as CLI commands and MCP tools. This page provides a comprehensive reference for every attribute in the `Manifold` namespace that participates in operation definition, parameter binding, surface routing, and result formatting. It covers both the **static-method** style and the **class-based** style of authoring operations.

All attributes described here are defined in the core `Manifold` package (`src/Manifold`) and are consumed at compile time by the incremental source generator in `Manifold.Generators`. For the generator pipeline that processes these attributes, see [Source Generator — Manifold.Generators](Source-Generator). For runtime parameter binding mechanics, see [Parameter Binding and Type Conversion](Parameter-Binding-and-Type-Conversion).

## Attribute Taxonomy

The twelve attributes divide into four functional categories: operation identity, parameter binding, surface routing, and result formatting.

```mermaid
flowchart TD
    subgraph Identity["Operation Identity"]
        OP["[Operation]"]
        CLI_CMD["[CliCommand]"]
        MCP_TOOL["[McpTool]"]
        ALIAS_OP["[Alias]"]
    end

    subgraph Binding["Parameter Binding"]
        OPT["[Option]"]
        ARG["[Argument]"]
        ALIAS_P["[Alias]"]
        CLI_N["[CliName]"]
        MCP_N["[McpName]"]
        FS["[FromServices]"]
    end

    subgraph Routing["Surface Routing"]
        CO["[CliOnly]"]
        MO["[McpOnly]"]
    end

    subgraph Formatting["Result Formatting"]
        RF["[ResultFormatter]"]
    end

    OP --> CLI_CMD
    OP --> MCP_TOOL
    OP --> CO
    OP --> MO
    OP --> RF
    OPT --> CLI_N
    OPT --> MCP_N
    ARG --> CLI_N
    ARG --> MCP_N
```

## Operation Identity Attributes

### [Operation]

The primary attribute that marks a method or class as a Manifold operation. Every operation must have exactly one `[Operation]` attribute.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `operationId` | `string` | Yes (constructor) | — | Unique identifier for the operation (trimmed, non-empty) |
| `Description` | `string?` | No | `null` | Human-readable description used in CLI help and MCP tool metadata |
| `Summary` | `string?` | No | `null` | Short summary text |
| `Hidden` | `bool` | No | `false` | When `true`, the operation is omitted from help output |

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public class OperationAttribute(string operationId) : Attribute
{
    public string OperationId { get; } = string.IsNullOrWhiteSpace(operationId)
        ? throw new ArgumentException("Operation id must be non-empty.", nameof(operationId))
        : operationId.Trim();
    public string? Description { get; set; }
    public string? Summary { get; set; }
    public bool Hidden { get; set; }
}
```

Sources: [src/Manifold/OperationAttribute.cs:1-15](src/Manifold/OperationAttribute.cs)

### [CliCommand]

Defines the CLI command path for the operation. The path segments form a hierarchical command structure (e.g., `"math", "add"` produces the CLI command `math add`).

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `pathSegments` | `string[]` | Yes (constructor) | — | One or more non-empty segments forming the CLI command path |

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class CliCommandAttribute(params string[] pathSegments) : Attribute
{
    public string[] PathSegments { get; } = pathSegments
        .Where(static segment => !string.IsNullOrWhiteSpace(segment))
        .Select(static segment => segment.Trim())
        .ToArray() is { Length: > 0 } normalized
            ? normalized
            : throw new ArgumentException("At least one CLI path segment is required.", nameof(pathSegments));
}
```

Sources: [src/Manifold/ParameterAttributes.cs:66-75](src/Manifold/ParameterAttributes.cs)

### [McpTool]

Defines the MCP tool name for the operation. This name is exposed to MCP clients during tool discovery.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `name` | `string` | Yes (constructor) | — | The MCP tool name (trimmed, non-empty) |

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class McpToolAttribute(string name) : Attribute
{
    public string Name { get; } = string.IsNullOrWhiteSpace(name)
        ? throw new ArgumentException("MCP tool name must be non-empty.", nameof(name))
        : name.Trim();
}
```

Sources: [src/Manifold/ParameterAttributes.cs:77-83](src/Manifold/ParameterAttributes.cs)

### [Alias]

Defines alternative names for operations or parameters. Can be applied to methods, classes, parameters, or properties. This attribute is repeatable (`AllowMultiple = true`).

When applied to an operation, aliases provide alternative CLI command paths. When applied to a parameter, aliases provide alternative names for option or argument binding.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `aliases` | `string[]` | Yes (constructor) | — | One or more aliases; values are trimmed, deduplicated (case-insensitive), and validated |

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class | AttributeTargets.Parameter | AttributeTargets.Property,
    AllowMultiple = true, Inherited = false)]
public sealed class AliasAttribute(params string[] aliases) : Attribute
{
    public string[] Aliases { get; } = Normalize(aliases);
}
```

Sources: [src/Manifold/ParameterAttributes.cs:29-48](src/Manifold/ParameterAttributes.cs)

## Parameter Binding Attributes

### [Option]

Marks a parameter or property as a named option. In CLI, options are passed as `--option-name value`. In MCP, options map to named JSON properties.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `name` | `string` | Yes (constructor) | — | Option name (trimmed, non-empty) |
| `Description` | `string?` | No | `null` | Description for help text and MCP metadata |
| `Required` | `bool` | No | `true` | Whether the option is required |

```csharp
[AttributeUsage(AttributeTargets.Parameter | AttributeTargets.Property, AllowMultiple = false, Inherited = false)]
public class OptionAttribute(string name) : Attribute
{
    public string Name { get; } = string.IsNullOrWhiteSpace(name)
        ? throw new ArgumentException("Option name must be non-empty.", nameof(name))
        : name.Trim();
    public string? Description { get; set; }
    public bool Required { get; set; } = true;
}
```

Sources: [src/Manifold/ParameterAttributes.cs:3-13](src/Manifold/ParameterAttributes.cs)

### [Argument]

Marks a parameter or property as a positional argument. In CLI, positional arguments are parsed by position rather than by name.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `position` | `int` | Yes (constructor) | — | Zero-based position index (must be ≥ 0) |
| `Name` | `string?` | No | `null` | Display name for the argument |
| `Description` | `string?` | No | `null` | Description for help text |
| `Required` | `bool` | No | `true` | Whether the argument is required |

```csharp
[AttributeUsage(AttributeTargets.Parameter | AttributeTargets.Property, AllowMultiple = false, Inherited = false)]
public sealed class ArgumentAttribute(int position) : Attribute
{
    public int Position { get; } = position < 0
        ? throw new ArgumentOutOfRangeException(nameof(position), "Argument position must be zero or greater.")
        : position;
    public string? Name { get; set; }
    public string? Description { get; set; }
    public bool Required { get; set; } = true;
}
```

Sources: [src/Manifold/ParameterAttributes.cs:15-27](src/Manifold/ParameterAttributes.cs)

### [CliName]

Overrides the parameter or operation name when used on the CLI surface. This allows a single parameter to have different names on CLI and MCP.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `name` | `string` | Yes (constructor) | — | CLI-specific name (trimmed, non-empty) |

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class | AttributeTargets.Parameter | AttributeTargets.Property,
    AllowMultiple = false, Inherited = false)]
public sealed class CliNameAttribute(string name) : Attribute
{
    public string Name { get; } = string.IsNullOrWhiteSpace(name)
        ? throw new ArgumentException("CLI name must be non-empty.", nameof(name))
        : name.Trim();
}
```

Sources: [src/Manifold/ParameterAttributes.cs:50-56](src/Manifold/ParameterAttributes.cs)

### [McpName]

Overrides the parameter or operation name when used on the MCP surface.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `name` | `string` | Yes (constructor) | — | MCP-specific name (trimmed, non-empty) |

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class | AttributeTargets.Parameter | AttributeTargets.Property,
    AllowMultiple = false, Inherited = false)]
public sealed class McpNameAttribute(string name) : Attribute
{
    public string Name { get; } = string.IsNullOrWhiteSpace(name)
        ? throw new ArgumentException("MCP name must be non-empty.", nameof(name))
        : name.Trim();
}
```

Sources: [src/Manifold/ParameterAttributes.cs:58-64](src/Manifold/ParameterAttributes.cs)

### [FromServices]

Marks a parameter for dependency injection from the `IServiceProvider`. This attribute is valid only on method parameters (not on properties in request classes). For class-based operations, constructor injection is the preferred DI mechanism.

```csharp
[AttributeUsage(AttributeTargets.Parameter, AllowMultiple = false, Inherited = false)]
public sealed class FromServicesAttribute : Attribute;
```

Sources: [src/Manifold/ParameterAttributes.cs:91-92](src/Manifold/ParameterAttributes.cs)

For details on how services are resolved at runtime, see [Dependency Injection and Service Resolution](Dependency-Injection-and-Service-Resolution).

## Surface Routing Attributes

### [CliOnly]

Restricts the operation to the CLI surface only. The operation will not appear in MCP tool catalogs.

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class CliOnlyAttribute : Attribute;
```

Sources: [src/Manifold/ParameterAttributes.cs:85-86](src/Manifold/ParameterAttributes.cs)

### [McpOnly]

Restricts the operation to the MCP surface only. The operation will not appear in CLI command listings.

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class McpOnlyAttribute : Attribute;
```

Sources: [src/Manifold/ParameterAttributes.cs:88-89](src/Manifold/ParameterAttributes.cs)

**Constraint:** `[CliOnly]` and `[McpOnly]` cannot be applied to the same operation. Doing so produces compile-time diagnostic **DMCF001**. If neither attribute is present, the operation is available on both surfaces (`OperationVisibility.Both`).

Sources: [src/Manifold.Generators/OperationDescriptorGenerator.cs:27-33](src/Manifold.Generators/OperationDescriptorGenerator.cs)

## Result Formatting Attribute

### [ResultFormatter]

Specifies a custom `IResultFormatter<TResult>` implementation for formatting the operation's return value into text output.

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `formatterType` | `Type` | Yes (constructor) | — | A type implementing `IResultFormatter<TResult>` |

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class ResultFormatterAttribute(Type formatterType) : Attribute
{
    public Type FormatterType { get; } = formatterType ?? throw new ArgumentNullException(nameof(formatterType));
}
```

Sources: [src/Manifold/ParameterAttributes.cs:94-98](src/Manifold/ParameterAttributes.cs)

The formatter must implement `IResultFormatter<TResult>`:

```csharp
public interface IResultFormatter<in TResult>
{
    public string? FormatText(TResult result, OperationContext context);
}
```

Sources: [src/Manifold/IResultFormatter.cs:1-6](src/Manifold/IResultFormatter.cs)

For more on result handling, see [Result Types and Formatting](Result-Types-and-Formatting).

## Operation Authoring Styles

Manifold supports two styles for defining operations: static methods and class-based implementations. Both styles use the same set of attributes and produce identical runtime descriptors.

```mermaid
flowchart TD
    A["[Operation] Attribute"] --> B{"Target Type?"}
    B -->|Method| C["Static Method Style"]
    B -->|Class| D["Class-Based Style"]
    C --> E["Parameters on\nMethod Params"]
    D --> F["IOperation\nTRequest TResult"]
    F --> G["Parameters on\nRequest Properties"]
    E --> H["Source Generator\nAnalysis"]
    G --> H
    H --> I["OperationDescriptor"]
    I --> J["CLI Invoker"]
    I --> K["MCP Invoker"]
```

### Static Method Style

Operations are defined as static methods within a static class. Parameters are bound via method parameter attributes.

```csharp
public static class SampleOperations
{
    [Operation("math.add", Description = "Add two integers.", Summary = "Returns the sum of x and y.")]
    [CliCommand("math", "add")]
    [McpTool("math_add")]
    public static int Add(
        [Argument(0, Name = "x", Description = "Left operand")] int x,
        [Argument(1, Name = "y", Description = "Right operand")] int y)
    {
        return x + y;
    }
}
```

Sources: [samples/Manifold.Samples.Operations/SampleOperations.cs:3-14](samples/Manifold.Samples.Operations/SampleOperations.cs)

**Supported return types:** synchronous values (`T`), `Task<T>`, and `ValueTask<T>`. The generator unwraps the async wrapper to determine the result type.

**Special parameters:** In addition to `[Option]` and `[Argument]` parameters, static methods support:
- `[FromServices]` parameters for dependency injection
- `CancellationToken` parameters (recognized automatically, no attribute needed)

```csharp
[Operation("math.add", Description = "Add two integers.")]
[CliOnly]
[CliCommand("math", "add")]
[Alias("sum", "calc plus")]
public static Task<int> AddAsync(
    [Argument(0, Name = "x", Description = "Left operand")] int x,
    [Argument(1, Name = "y", Description = "Right operand")] int y,
    [FromServices] IServiceProvider services,
    CancellationToken cancellationToken = default)
{
    return Task.FromResult(x + y + services.GetHashCode() + cancellationToken.GetHashCode());
}
```

Sources: [tests/Manifold.Generators.Tests/Samples/SampleOperations.cs:19-30](tests/Manifold.Generators.Tests/Samples/SampleOperations.cs)

### Class-Based Style

Operations are defined as classes implementing `IOperation<TRequest, TResult>`. Parameters are bound via properties on a nested `Request` class.

```csharp
public interface IOperation<in TRequest, TResult>
{
    public ValueTask<TResult> ExecuteAsync(TRequest request, OperationContext context);
}
```

Sources: [src/Manifold/IOperation.cs:1-6](src/Manifold/IOperation.cs)

Example with full attribute usage:

```csharp
[Operation("weather.preview", Description = "Return a pretend weather summary.")]
[CliCommand("weather", "preview")]
[McpTool("weather_preview")]
public sealed class WeatherPreviewOperation : IOperation<WeatherPreviewOperation.Request, string>
{
    public ValueTask<string> ExecuteAsync(Request request, OperationContext context)
    {
        int days = request.Days <= 0 ? 1 : request.Days;
        string city = string.IsNullOrWhiteSpace(request.City) ? "unknown" : request.City.Trim();
        return ValueTask.FromResult($"Forecast for {city}: mild for the next {days} day(s).");
    }

    public sealed class Request
    {
        [Option("city", Description = "Target city")]
        public string City { get; init; } = string.Empty;

        [Option("days", Description = "Number of forecast days")]
        public int Days { get; init; } = 3;
    }
}
```

Sources: [samples/Manifold.Samples.Operations/SampleOperations.cs:16-40](samples/Manifold.Samples.Operations/SampleOperations.cs)

**Constructor injection:** Class-based operations support constructor injection for services. The `IServiceProvider` resolves constructor parameters at invocation time.

```csharp
[Operation("math.scale", Description = "Scale an integer using an injected offset.")]
[CliCommand("math", "scale")]
internal sealed class MathScaleOperation(IMathOffsetProvider offsets)
    : IOperation<MathScaleOperation.Request, int>
{
    public ValueTask<int> ExecuteAsync(Request request, OperationContext context)
    {
        return ValueTask.FromResult(request.Value * offsets.Offset);
    }

    internal sealed class Request
    {
        [Argument(0, Name = "value", Description = "Input value")]
        public int Value { get; init; }
    }
}
```

Sources: [tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs:23-40](tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs)

**Request property requirements:** Properties on the request class must have a public `init` or `set` accessor. The source generator reports **DMCF005** if a property lacks a writable accessor.

Sources: [src/Manifold.Generators/OperationDescriptorGenerator.cs:55-61](src/Manifold.Generators/OperationDescriptorGenerator.cs)

### Comparison of Styles

| Feature | Static Method | Class-Based |
|---------|--------------|-------------|
| Parameter location | Method parameters | Request class properties |
| DI mechanism | `[FromServices]` on parameters | Constructor injection |
| `CancellationToken` | Method parameter | Via `OperationContext` |
| Return type | `T`, `Task<T>`, `ValueTask<T>` | `ValueTask<TResult>` only |
| State encapsulation | None (stateless) | Class instance per invocation |
| `OperationContext` access | Not directly available | Passed to `ExecuteAsync` |

## Surface-Specific Naming

A single operation or parameter can use different names on each surface through `[CliName]` and `[McpName]`. This is particularly useful when CLI conventions (kebab-case, short flags) differ from MCP conventions (camelCase, descriptive names).

```csharp
[Operation("sample.class-hello", Description = "Say hello from a class.")]
[CliCommand("sample", "class-hello")]
[McpTool("sample_class_hello")]
internal sealed class SampleClassHelloOperation : IOperation<SampleClassHelloOperation.Request, string>
{
    public ValueTask<string> ExecuteAsync(Request request, OperationContext context)
    {
        return ValueTask.FromResult($"Hello, {request.Name}:{context.Surface}");
    }

    internal sealed class Request
    {
        [Option("name", Description = "User name")]
        [CliName("person")]
        [McpName("targetName")]
        [Alias("n", "username")]
        public string Name { get; init; } = string.Empty;
    }
}
```

Sources: [tests/Manifold.Generators.Tests/Samples/SampleClassOperations.cs:1-24](tests/Manifold.Generators.Tests/Samples/SampleClassOperations.cs)

In this example, the parameter named `"name"` in the `[Option]` attribute resolves to:
- CLI: `--person` (or `-n`, `--username` via aliases)
- MCP: `targetName` in JSON input

```mermaid
flowchart TD
    P["Parameter: Name"] --> BASE["[Option] name = 'name'"]
    BASE --> CLI["CLI Surface"]
    BASE --> MCP["MCP Surface"]
    CLI --> CN["[CliName] = 'person'"]
    MCP --> MN["[McpName] = 'targetName'"]
    CN --> AL["[Alias] 'n', 'username'"]
    AL --> FINAL_CLI["--person, -n, --username"]
    MN --> FINAL_MCP["targetName in JSON"]
```

## Result Formatting Example

The `[ResultFormatter]` attribute binds a custom formatter to transform operation results into text output.

```csharp
internal sealed class WeatherPreviewFormatter : IResultFormatter<WeatherPreview>
{
    public string? FormatText(WeatherPreview result, OperationContext context)
    {
        return $"{result.City}:{result.Temperature}:{context.Surface}";
    }
}

[Operation("weather.preview", Description = "Preview the weather.")]
[CliCommand("weather", "preview")]
[ResultFormatter(typeof(WeatherPreviewFormatter))]
public static ValueTask<WeatherPreview> PreviewAsync(
    [Option("city", Description = "Target city")] string city,
    [Option("temperature", Description = "Degrees", Required = false)] int? temperature = null)
{
    return ValueTask.FromResult(new WeatherPreview(city, temperature ?? 20));
}
```

Sources: [tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs:15-94](tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs)

## OperationContext

The `OperationContext` class provides runtime context to operations, including the invocation surface, service provider, and cancellation token.

```csharp
public sealed class OperationContext
{
    public string? OperationId { get; }
    public InvocationSurface Surface { get; }
    public IServiceProvider? Services { get; }
    public CancellationToken CancellationToken { get; }
    public object? State { get; }

    public static OperationContext ForCli(...);
    public static OperationContext ForMcp(...);
    public static OperationContext ForProtocol(...);

    public TService? GetService<TService>() where TService : class;
    public TService GetRequiredService<TService>() where TService : class;
}
```

Sources: [src/Manifold/OperationContext.cs:1-84](src/Manifold/OperationContext.cs)

The `InvocationSurface` enum indicates which surface invoked the operation:

| Value | Int | Description |
|-------|-----|-------------|
| `Unknown` | 0 | Not specified |
| `Cli` | 1 | Invoked via CLI |
| `Mcp` | 2 | Invoked via MCP |
| `Protocol` | 3 | Invoked via protocol layer |

Sources: [src/Manifold/DescriptorModels.cs:3-9](src/Manifold/DescriptorModels.cs)

## Descriptor Models

At runtime, the source generator produces `OperationDescriptor` and `ParameterDescriptor` records that capture the full metadata extracted from attributes.

### OperationDescriptor

```csharp
public sealed record OperationDescriptor(
    string OperationId,
    Type DeclaringType,
    string MethodName,
    Type ResultType,
    OperationVisibility Visibility,
    IReadOnlyList<ParameterDescriptor> Parameters,
    string? Description = null,
    string? Summary = null,
    IReadOnlyList<string>? CliCommandPath = null,
    IReadOnlyList<IReadOnlyList<string>>? CliCommandAliases = null,
    string? McpToolName = null,
    bool Hidden = false,
    Type? RequestType = null);
```

### ParameterDescriptor

```csharp
public sealed record ParameterDescriptor(
    string Name,
    Type ParameterType,
    ParameterSource Source,
    bool Required,
    int? Position = null,
    string? Description = null,
    IReadOnlyList<string>? Aliases = null,
    string? CliName = null,
    string? McpName = null,
    string? RequestPropertyName = null);
```

Sources: [src/Manifold/DescriptorModels.cs:26-51](src/Manifold/DescriptorModels.cs)

```mermaid
classDiagram
    class OperationDescriptor {
        +string OperationId
        +Type DeclaringType
        +string MethodName
        +Type ResultType
        +OperationVisibility Visibility
        +IReadOnlyList~ParameterDescriptor~ Parameters
        +string? Description
        +string? Summary
        +IReadOnlyList~string~? CliCommandPath
        +string? McpToolName
        +bool Hidden
        +Type? RequestType
    }

    class ParameterDescriptor {
        +string Name
        +Type ParameterType
        +ParameterSource Source
        +bool Required
        +int? Position
        +string? Description
        +IReadOnlyList~string~? Aliases
        +string? CliName
        +string? McpName
        +string? RequestPropertyName
    }

    class OperationVisibility {
        <<enumeration>>
        Both
        CliOnly
        McpOnly
    }

    class ParameterSource {
        <<enumeration>>
        Option
        Argument
        Service
        CancellationToken
    }

    OperationDescriptor "1" --> "*" ParameterDescriptor : Parameters
    OperationDescriptor --> OperationVisibility
    ParameterDescriptor --> ParameterSource
```

## Attribute-to-Descriptor Mapping

The following table shows how each attribute maps to fields in the runtime descriptor models.

| Attribute | Descriptor Field | Notes |
|-----------|-----------------|-------|
| `[Operation].OperationId` | `OperationDescriptor.OperationId` | Primary key |
| `[Operation].Description` | `OperationDescriptor.Description` | Help text |
| `[Operation].Summary` | `OperationDescriptor.Summary` | Short text |
| `[Operation].Hidden` | `OperationDescriptor.Hidden` | Omits from listings |
| `[CliCommand]` | `OperationDescriptor.CliCommandPath` | CLI routing path |
| `[McpTool]` | `OperationDescriptor.McpToolName` | MCP tool ID |
| `[Alias]` (on operation) | `OperationDescriptor.CliCommandAliases` | Alternative CLI paths |
| `[CliOnly]` | `OperationDescriptor.Visibility = CliOnly` | Surface filter |
| `[McpOnly]` | `OperationDescriptor.Visibility = McpOnly` | Surface filter |
| `[ResultFormatter]` | Used by invoker at runtime | Not stored in descriptor |
| `[Option].Name` | `ParameterDescriptor.Name` | Parameter identity |
| `[Argument].Position` | `ParameterDescriptor.Position` | Positional index |
| `[Option].Required` / `[Argument].Required` | `ParameterDescriptor.Required` | Binding constraint |
| `[CliName]` (on parameter) | `ParameterDescriptor.CliName` | CLI override |
| `[McpName]` (on parameter) | `ParameterDescriptor.McpName` | MCP override |
| `[Alias]` (on parameter) | `ParameterDescriptor.Aliases` | Alternative names |
| `[FromServices]` | `ParameterDescriptor.Source = Service` | DI binding |

## Compile-Time Validation

The source generator validates attribute combinations and reports diagnostics when invalid configurations are detected.

| Code | Title | Trigger |
|------|-------|---------|
| **DMCF001** | Conflicting CLI and MCP visibility | `[CliOnly]` and `[McpOnly]` on the same operation |
| **DMCF002** | Conflicting parameter binding | `[Option]` and `[Argument]` on the same parameter |
| **DMCF003** | Unsupported parameter binding | Parameter lacks `[Option]`, `[Argument]`, `[FromServices]`, and is not `CancellationToken` |
| **DMCF004** | Unsupported operation class | Class with `[Operation]` does not implement `IOperation<TRequest, TResult>` |
| **DMCF005** | Unsupported request property binding | Request property lacks a public `init` or `set` accessor |

Sources: [src/Manifold.Generators/OperationDescriptorGenerator.cs:27-61](src/Manifold.Generators/OperationDescriptorGenerator.cs)

For detailed diagnostic documentation, see [Diagnostics and Compile-Time Validation](Diagnostics-and-Compile-Time-Validation).

```mermaid
flowchart TD
    SRC["Source Code with\n[Operation] Attributes"] --> GEN["Incremental\nSource Generator"]
    GEN --> CHK{"Validation\nChecks"}
    CHK -->|DMCF001| E1["Error: Conflicting\nCliOnly + McpOnly"]
    CHK -->|DMCF002| E2["Error: Option +\nArgument Conflict"]
    CHK -->|DMCF003| E3["Error: Unbound\nParameter"]
    CHK -->|DMCF004| E4["Error: Missing\nIOperation Interface"]
    CHK -->|DMCF005| E5["Error: Non-Writable\nProperty"]
    CHK -->|Valid| OUT["Generated Registry\nand Invokers"]
```

## Source Generator Processing

The `OperationDescriptorGenerator` processes attributes through its incremental generator pipeline. It registers for the `Manifold.OperationAttribute` metadata name and dispatches to method or class candidate analysis based on the target symbol type.

```csharp
public void Initialize(IncrementalGeneratorInitializationContext context)
{
    IncrementalValuesProvider<OperationAnalysisResult> candidates = context.SyntaxProvider
        .ForAttributeWithMetadataName(
            OperationAttributeMetadataName,
            static (_, _) => true,
            static (attributeContext, cancellationToken) => CreateCandidate(attributeContext, cancellationToken));

    IncrementalValueProvider<(Compilation Left, ImmutableArray<OperationAnalysisResult> Right)> generationInputs =
        context.CompilationProvider.Combine(candidates.Collect());

    context.RegisterSourceOutput(generationInputs, static (productionContext, input) =>
        Execute(productionContext, input.Left, input.Right));
}
```

Sources: [src/Manifold.Generators/OperationDescriptorGenerator.cs:63-76](src/Manifold.Generators/OperationDescriptorGenerator.cs)

The generator recognizes all twelve attribute metadata names as constants:

```csharp
private const string OperationAttributeMetadataName = "Manifold.OperationAttribute";
private const string OptionAttributeMetadataName = "Manifold.OptionAttribute";
private const string ArgumentAttributeMetadataName = "Manifold.ArgumentAttribute";
private const string AliasAttributeMetadataName = "Manifold.AliasAttribute";
private const string CliCommandAttributeMetadataName = "Manifold.CliCommandAttribute";
private const string CliNameAttributeMetadataName = "Manifold.CliNameAttribute";
private const string McpToolAttributeMetadataName = "Manifold.McpToolAttribute";
private const string McpNameAttributeMetadataName = "Manifold.McpNameAttribute";
private const string CliOnlyAttributeMetadataName = "Manifold.CliOnlyAttribute";
private const string McpOnlyAttributeMetadataName = "Manifold.McpOnlyAttribute";
private const string FromServicesAttributeMetadataName = "Manifold.FromServicesAttribute";
private const string ResultFormatterAttributeMetadataName = "Manifold.ResultFormatterAttribute";
```

Sources: [src/Manifold.Generators/OperationDescriptorGenerator.cs:12-23](src/Manifold.Generators/OperationDescriptorGenerator.cs)

```mermaid
sequenceDiagram
    participant Compiler as C# Compiler
    participant Gen as OperationDescriptorGenerator
    participant Method as CreateMethodCandidate
    participant Class as CreateClassCandidate

    Compiler->>Gen: Initialize()
    Gen->>Gen: Register for [Operation] metadata
    Compiler->>Gen: ForAttributeWithMetadataName callback
    Gen->>Gen: CreateCandidate()
    alt Target is IMethodSymbol
        Gen->>Method: Analyze method + params
        Method-->>Gen: OperationAnalysisResult
    else Target is INamedTypeSymbol
        Gen->>Class: Analyze class + request
        Class-->>Gen: OperationAnalysisResult
    end
    Gen->>Gen: Execute() — emit source
    Gen-->>Compiler: Generated source files
```

## Complete Attribute Reference Summary

| Attribute | Targets | AllowMultiple | Key Properties |
|-----------|---------|---------------|----------------|
| `[Operation]` | Method, Class | No | `OperationId`, `Description`, `Summary`, `Hidden` |
| `[CliCommand]` | Method, Class | No | `PathSegments` |
| `[McpTool]` | Method, Class | No | `Name` |
| `[Alias]` | Method, Class, Parameter, Property | **Yes** | `Aliases` |
| `[Option]` | Parameter, Property | No | `Name`, `Description`, `Required` |
| `[Argument]` | Parameter, Property | No | `Position`, `Name`, `Description`, `Required` |
| `[CliName]` | Method, Class, Parameter, Property | No | `Name` |
| `[McpName]` | Method, Class, Parameter, Property | No | `Name` |
| `[CliOnly]` | Method, Class | No | (none) |
| `[McpOnly]` | Method, Class | No | (none) |
| `[FromServices]` | Parameter | No | (none) |
| `[ResultFormatter]` | Method, Class | No | `FormatterType` |

## Related Pages

- [Core Contracts — Manifold Package](Core-Contracts) — Foundation types including `IOperation`, `OperationContext`, and descriptor models
- [Source Generator — Manifold.Generators](Source-Generator) — How the generator processes these attributes into generated code
- [Parameter Binding and Type Conversion](Parameter-Binding-and-Type-Conversion) — Runtime binding of parameters from CLI strings and MCP JSON
- [Dependency Injection and Service Resolution](Dependency-Injection-and-Service-Resolution) — `[FromServices]` and constructor injection details
- [Result Types and Formatting](Result-Types-and-Formatting) — `IResultFormatter` and result handling pipeline
- [Diagnostics and Compile-Time Validation](Diagnostics-and-Compile-Time-Validation) — Diagnostic rules DMCF001–DMCF005
- [Sample Operations Reference](Sample-Operations-Reference) — Practical examples of both authoring styles
- [CLI Runtime — Manifold.Cli](CLI-Runtime) — How CLI dispatches to operations
- [MCP Runtime — Manifold.Mcp](MCP-Runtime) — How MCP dispatches to operations
