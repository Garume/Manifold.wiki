# Result Types and Formatting

Manifold provides a layered result handling system that supports both high-performance zero-allocation fast paths and flexible object-based slow paths. The result types span the core `Manifold` package (`OperationInvocationResult`, `IResultFormatter<T>`), the CLI surface (`CliInvocationResult`, `FastCliInvocationResult`), and the MCP surface (`FastMcpInvocationResult`, `McpTextContentResponseWriter`). This page documents each result type, the union-based value overlay used by the fast-path structs, the custom formatting interface, and the JSON output serialization pipeline.

For how these result types integrate with the broader architecture, see [Architecture Overview](Architecture-Overview). For the CLI dispatch pipeline that consumes these results, see [CLI Runtime — Manifold.Cli](CLI-Runtime). For MCP-side result handling, see [MCP Runtime — Manifold.Mcp](MCP-Runtime). For performance characteristics of the fast-path design, see [Performance and Benchmarks](Performance-and-Benchmarks).

## Result Type Hierarchy

Manifold defines multiple result types at different layers of abstraction, each optimized for a specific dispatch path.

```mermaid
classDiagram
    class OperationInvocationResult {
        <<record struct>>
        +object? Result
        +Type ResultType
        +string? DisplayText
    }
    class CliInvocationResult {
        <<record struct>>
        +object? Result
        +Type ResultType
        +string? Text
        +byte[]? RawJsonPayload
    }
    class FastCliInvocationResult {
        <<struct>>
        +FastCliInvocationKind Kind
        +string? Text
        +bool Boolean
        +int Number
        +long LargeNumber
        +double RealNumber
        +decimal PreciseNumber
        +Guid Identifier
        +DateTimeOffset Timestamp
    }
    class FastMcpInvocationResult {
        <<struct>>
        +FastMcpInvocationKind Kind
        +string? Text
        +bool Boolean
        +int Number
        +long LargeNumber
        +double RealNumber
        +decimal PreciseNumber
        +Guid Identifier
        +DateTimeOffset Timestamp
        +object? StructuredValue
        +Type? StructuredValueType
    }
    class IResultFormatter~TResult~ {
        <<interface>>
        +FormatText(TResult, OperationContext) string?
    }

    OperationInvocationResult <|-- CliInvocationResult : extends concept
    FastCliInvocationResult ..> FastCliInvocationValue : uses overlay
    FastMcpInvocationResult ..> FastMcpInvocationValue : uses overlay
```

## OperationInvocationResult (Core Package)

The base result type defined in the core `Manifold` package. It carries the operation return value, its runtime type, and an optional display text string. This type is used by the generic `IMcpToolInvoker` interface for the MCP slow path.

```csharp
public readonly record struct OperationInvocationResult(
    object? Result,
    Type ResultType,
    string? DisplayText = null);
```

Sources: [Manifold/src/Manifold/OperationInvoker.cs:3-6](../../src/Manifold/OperationInvoker.cs)

| Field | Type | Description |
|-------|------|-------------|
| `Result` | `object?` | The boxed return value from the operation |
| `ResultType` | `Type` | The compile-time return type (used for serialization) |
| `DisplayText` | `string?` | Pre-formatted text representation; `null` if not set |

## CliInvocationResult

The CLI-specific result type extends the core concept with an additional `RawJsonPayload` field that enables pre-serialized JSON passthrough. This is the result type returned by `ICliInvoker.TryInvoke`.

```csharp
public readonly record struct CliInvocationResult(
    object? Result,
    Type ResultType,
    string? Text = null,
    byte[]? RawJsonPayload = null);
```

Sources: [Manifold/src/Manifold.Cli/CliInvocationResult.cs:1-7](../../src/Manifold.Cli/CliInvocationResult.cs)

| Field | Type | Description |
|-------|------|-------------|
| `Result` | `object?` | The boxed return value from the operation |
| `ResultType` | `Type` | The runtime type for JSON serialization dispatch |
| `Text` | `string?` | Pre-formatted text output; `null` triggers `ToString()` fallback |
| `RawJsonPayload` | `byte[]?` | Pre-serialized JSON bytes for direct stream output |

### How CliInvocationResult Is Constructed

The source generator emits invoker methods that construct `CliInvocationResult` after calling the user's operation. For simple types, `CliBinding.FormatDefaultText` produces the text representation. For operations with a `[ResultFormatter]` attribute, the formatter is resolved from DI:

```csharp
// Generated code for a simple int-returning operation
int result = await SampleCliOperations.AddAsync(__uops_x, __uops_y, __uops_offsets, __uops_cancellationToken).ConfigureAwait(false);
string? text = global::Manifold.Cli.CliBinding.FormatDefaultText(result);
return new global::Manifold.Cli.CliInvocationResult(result, typeof(int), text);

// Generated code with a custom formatter
WeatherPreview result = await SampleCliOperations.PreviewAsync(__uops_city, __uops_temperature).ConfigureAwait(false);
WeatherPreviewFormatter formatter = global::Manifold.Cli.CliBinding.GetRequiredServiceOrThrow<WeatherPreviewFormatter>(services);
string? text = formatter.FormatText(result, global::Manifold.OperationContext.ForCli("weather.preview", services, cancellationToken: cancellationToken));
return new global::Manifold.Cli.CliInvocationResult(result, typeof(WeatherPreview), text);
```

Sources: [Manifold/tests/Manifold.Cli.Tests/.artifacts/generated-cli-tests/Manifold.Generators/Manifold.Generators.OperationDescriptorGenerator/GeneratedCliInvoker.g.cs:52-108](../../tests/Manifold.Cli.Tests/.artifacts/generated-cli-tests/Manifold.Generators/Manifold.Generators.OperationDescriptorGenerator/GeneratedCliInvoker.g.cs)

## FastCliInvocationResult

The zero-allocation fast-path result for CLI operations. This `readonly struct` uses a discriminated union pattern (via `FastCliInvocationKind`) combined with an explicit-layout value overlay (`FastCliInvocationValue`) to store primitive results without heap allocation.

```csharp
public readonly struct FastCliInvocationResult
{
    public static FastCliInvocationResult None { get; } = new(FastCliInvocationKind.None);

    private readonly FastCliInvocationValue value;
    private readonly string? text;

    public FastCliInvocationKind Kind { get; }
    public string? Text => text;
    public bool Boolean => value.Boolean;
    public int Number => value.Number;
    public long LargeNumber => value.LargeNumber;
    public double RealNumber => value.RealNumber;
    public decimal PreciseNumber => value.PreciseNumber;
    public Guid Identifier => value.Identifier;
    public DateTimeOffset Timestamp => value.Timestamp;
}
```

Sources: [Manifold/src/Manifold.Cli/FastCliInvocationResult.cs:6-103](../../src/Manifold.Cli/FastCliInvocationResult.cs)

### FastCliInvocationKind Enum

The discriminator that identifies which value is stored in the union overlay.

```csharp
public enum FastCliInvocationKind
{
    None = 0,
    Text = 1,
    Boolean = 2,
    Number = 3,
    LargeNumber = 4,
    RealNumber = 5,
    PreciseNumber = 6,
    Identifier = 7,
    Timestamp = 8
}
```

Sources: [Manifold/src/Manifold.Cli/FastCliInvocationResult.cs:105-116](../../src/Manifold.Cli/FastCliInvocationResult.cs)

| Kind | C# Type | Description |
|------|---------|-------------|
| `None` | — | No result (void operations) |
| `Text` | `string` | String result stored in the `text` field |
| `Boolean` | `bool` | Boolean result |
| `Number` | `int` | 32-bit integer |
| `LargeNumber` | `long` | 64-bit integer |
| `RealNumber` | `double` | Double-precision floating point |
| `PreciseNumber` | `decimal` | 128-bit decimal |
| `Identifier` | `Guid` | 128-bit GUID |
| `Timestamp` | `DateTimeOffset` | Date/time with timezone offset |

### Factory Methods

All factory methods are annotated with `[MethodImpl(MethodImplOptions.AggressiveInlining)]` for maximum performance. The `FromText` method returns `None` for null or whitespace input:

```csharp
public static FastCliInvocationResult FromText(string? text)
{
    return string.IsNullOrWhiteSpace(text)
        ? None
        : new FastCliInvocationResult(FastCliInvocationKind.Text, text: text);
}

[MethodImpl(MethodImplOptions.AggressiveInlining)]
public static FastCliInvocationResult FromBoolean(bool value)
{
    return new FastCliInvocationResult(
        FastCliInvocationKind.Boolean,
        value: FastCliInvocationValue.FromBoolean(value));
}
```

Sources: [Manifold/src/Manifold.Cli/FastCliInvocationResult.cs:41-102](../../src/Manifold.Cli/FastCliInvocationResult.cs)

### Union-Based Value Overlay (FastCliInvocationValue)

The core of the zero-allocation design. This `internal readonly struct` uses `[StructLayout(LayoutKind.Explicit, Size = 16)]` to overlay all primitive value types at the same memory offset (0), functioning as a C-style union. The 16-byte size accommodates the largest types (`decimal`, `Guid`, `DateTimeOffset`).

```csharp
[StructLayout(LayoutKind.Explicit, Size = 16)]
internal readonly struct FastCliInvocationValue
{
    [FieldOffset(0)] private readonly bool boolean;
    [FieldOffset(0)] private readonly int number;
    [FieldOffset(0)] private readonly long largeNumber;
    [FieldOffset(0)] private readonly double realNumber;
    [FieldOffset(0)] private readonly decimal preciseNumber;
    [FieldOffset(0)] private readonly Guid identifier;
    [FieldOffset(0)] private readonly DateTimeOffset timestamp;
}
```

Sources: [Manifold/src/Manifold.Cli/FastCliInvocationResult.cs:118-239](../../src/Manifold.Cli/FastCliInvocationResult.cs)

Each constructor zeroes the struct first (`this = default`) before writing the target field, ensuring clean reads through any accessor:

```csharp
private FastCliInvocationValue(int value)
{
    this = default;
    number = value;
}
```

```mermaid
flowchart TD
    A[Operation Returns] --> B{Return Type?}
    B -->|string| C[FromText]
    B -->|bool| D[FromBoolean]
    B -->|int| E[FromNumber]
    B -->|long| F[FromLargeNumber]
    B -->|double| G[FromRealNumber]
    B -->|decimal| H[FromPreciseNumber]
    B -->|Guid| I[FromIdentifier]
    B -->|DateTimeOffset| J[FromTimestamp]
    C --> K[FastCliInvocationResult]
    D --> K
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L["WriteFastResult()"]
    L --> M[TextWriter Output]
```

## FastMcpInvocationResult

The MCP counterpart to `FastCliInvocationResult`, with the same union-based value overlay plus an additional `Structured` kind for complex object types. The `reference` field stores both `Text` (as `string`) and `StructuredValue` (as `object?`), differentiated by `Kind`.

```csharp
public readonly struct FastMcpInvocationResult
{
    public static FastMcpInvocationResult None { get; } = new(FastMcpInvocationKind.None);

    private readonly FastMcpInvocationValue value;
    private readonly object? reference;
    private readonly Type? structuredValueType;

    public FastMcpInvocationKind Kind { get; }
    public string? Text => reference as string;
    public object? StructuredValue => reference;
    public Type? StructuredValueType => structuredValueType;
    // ... same primitive accessors as CLI version
}
```

Sources: [Manifold/src/Manifold.Mcp/FastMcpInvocationResult.cs:6-119](../../src/Manifold.Mcp/FastMcpInvocationResult.cs)

### FastMcpInvocationKind Enum

Extends the CLI kind set with a `Structured` variant for complex types that require JSON serialization:

```csharp
public enum FastMcpInvocationKind
{
    None = 0,
    Text = 1,
    Boolean = 2,
    Number = 3,
    LargeNumber = 4,
    RealNumber = 5,
    PreciseNumber = 6,
    Identifier = 7,
    Timestamp = 8,
    Structured = 9
}
```

Sources: [Manifold/src/Manifold.Mcp/FastMcpInvocationResult.cs:121-133](../../src/Manifold.Mcp/FastMcpInvocationResult.cs)

### FromStructured Factory Method

The MCP-exclusive factory for complex return types. It stores the result object and its type metadata for deferred JSON serialization:

```csharp
public static FastMcpInvocationResult FromStructured(object? value, Type resultType)
{
    ArgumentNullException.ThrowIfNull(resultType);
    return new FastMcpInvocationResult(
        FastMcpInvocationKind.Structured,
        reference: value,
        structuredValueType: resultType);
}
```

Sources: [Manifold/src/Manifold.Mcp/FastMcpInvocationResult.cs:111-118](../../src/Manifold.Mcp/FastMcpInvocationResult.cs)

### Comparison: CLI vs. MCP Fast Result

| Feature | FastCliInvocationResult | FastMcpInvocationResult |
|---------|------------------------|-------------------------|
| Primitive kinds | 8 (None through Timestamp) | 8 (same as CLI) |
| Structured kind | Not supported | `Structured = 9` |
| Text storage | Dedicated `string? text` field | `object? reference` cast as `string` |
| Structured storage | — | `object? reference` + `Type? structuredValueType` |
| Value overlay | `FastCliInvocationValue` | `FastMcpInvocationValue` (identical layout) |

## IResultFormatter Interface

The generic interface for custom result text formatting. Implementations receive both the typed result and the `OperationContext`, enabling surface-aware formatting logic.

```csharp
public interface IResultFormatter<in TResult>
{
    public string? FormatText(TResult result, OperationContext context);
}
```

Sources: [Manifold/src/Manifold/IResultFormatter.cs:1-6](../../src/Manifold/IResultFormatter.cs)

### ResultFormatterAttribute

Operations declare their formatter via the `[ResultFormatter]` attribute, which the source generator uses to emit formatter-resolution code:

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class ResultFormatterAttribute(Type formatterType) : Attribute
{
    public Type FormatterType { get; } = formatterType ?? throw new ArgumentNullException(nameof(formatterType));
}
```

Sources: [Manifold/src/Manifold/ParameterAttributes.cs:94-98](../../src/Manifold/ParameterAttributes.cs)

### Example: Custom Formatter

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

Sources: [Manifold/tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs:15-94](../../tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs)

### Default Text Formatting

When no custom formatter is specified, the generated invoker calls `CliBinding.FormatDefaultText`, which delegates to `ToString()`:

```csharp
public static string? FormatDefaultText<T>(T value)
{
    if (value is null)
        return null;

    if (value is string text)
        return text;

    return value.ToString();
}
```

Sources: [Manifold/src/Manifold.Cli/CliBinding.cs:331-340](../../src/Manifold.Cli/CliBinding.cs)

```mermaid
flowchart TD
    A["Operation Result"] --> B{"Has [ResultFormatter]?"}
    B -->|Yes| C["Resolve Formatter via DI"]
    C --> D["formatter.FormatText(result, context)"]
    D --> E["CliInvocationResult.Text"]
    B -->|No| F["CliBinding.FormatDefaultText()"]
    F -->|null value| G["Text = null"]
    F -->|string value| H["Text = value"]
    F -->|other types| I["Text = value.ToString()"]
    G --> E
    H --> E
    I --> E
```

## CLI Output Pipeline

`CliApplication` uses two distinct output methods depending on which invocation path was taken.

### Standard Path: WriteResultAsync

For `CliInvocationResult`, the output method supports both text and JSON modes:

```csharp
private Task<int> WriteResultAsync(
    TextWriter output,
    CliInvocationResult invocationResult,
    bool json,
    CancellationToken cancellationToken)
{
    cancellationToken.ThrowIfCancellationRequested();

    if (json)
    {
        if (invocationResult.RawJsonPayload is { Length: > 0 } rawJsonPayload)
        {
            if (rawOutput is not null)
                return WriteRawJsonAsync(rawOutput, rawJsonPayload, cancellationToken);

            return WriteLineAndReturnAsync(output, Encoding.UTF8.GetString(rawJsonPayload), SuccessExitCodeTask);
        }

        string jsonText = JsonSerializer.Serialize(
            invocationResult.Result, invocationResult.ResultType, jsonSerializerOptions);
        return WriteLineAndReturnAsync(output, jsonText, SuccessExitCodeTask);
    }

    if (string.IsNullOrWhiteSpace(invocationResult.Text))
        return SuccessExitCodeTask;

    return WriteLineAndReturnAsync(output, invocationResult.Text, SuccessExitCodeTask);
}
```

Sources: [Manifold/src/Manifold.Cli/CliApplication.cs:393-419](../../src/Manifold.Cli/CliApplication.cs)

JSON serialization uses `System.Text.Json.JsonSerializer` with the application's configured `JsonSerializerOptions` (defaults to `JsonSerializerDefaults.Web` with `WriteIndented = true`).

Sources: [Manifold/src/Manifold.Cli/CliApplication.cs:41-44](../../src/Manifold.Cli/CliApplication.cs)

### Fast Path: WriteFastResult

For `FastCliInvocationResult`, each kind maps to a specialized output method. Numeric types use `ISpanFormattable` with stack-allocated buffers to avoid allocation:

```csharp
private static Task<int> WriteFastResult(TextWriter output, FastCliInvocationResult result)
{
    return result.Kind switch
    {
        FastCliInvocationKind.None => SuccessExitCodeTask,
        FastCliInvocationKind.Text => WriteLineAndReturnAsync(output, result.Text!, SuccessExitCodeTask),
        FastCliInvocationKind.Boolean => WriteSpanLineAndReturn(output, result.Boolean ? bool.TrueString : bool.FalseString),
        FastCliInvocationKind.Number => WriteFormattableLineAndReturn(output, result.Number),
        FastCliInvocationKind.LargeNumber => WriteFormattableLineAndReturn(output, result.LargeNumber),
        FastCliInvocationKind.RealNumber => WriteFormattableLineAndReturn(output, result.RealNumber),
        FastCliInvocationKind.PreciseNumber => WriteFormattableLineAndReturn(output, result.PreciseNumber),
        FastCliInvocationKind.Identifier => WriteFormattableLineAndReturn(output, result.Identifier),
        FastCliInvocationKind.Timestamp => WriteFormattableLineAndReturn(output, result.Timestamp),
        _ => throw new InvalidOperationException(...)
    };
}
```

Sources: [Manifold/src/Manifold.Cli/CliApplication.cs:421-436](../../src/Manifold.Cli/CliApplication.cs)

The `WriteFormattableLineAndReturn` helper uses a 64-character stack-allocated buffer via `ISpanFormattable.TryFormat`:

```csharp
private static Task<int> WriteFormattableLineAndReturn<T>(TextWriter writer, T value)
    where T : ISpanFormattable
{
    Span<char> buffer = stackalloc char[64];
    if (value.TryFormat(buffer, out int charsWritten, default, CultureInfo.InvariantCulture))
        return WriteSpanLineAndReturn(writer, buffer[..charsWritten]);

    return WriteLineAndReturnAsync(writer, value.ToString(null, CultureInfo.InvariantCulture), SuccessExitCodeTask);
}
```

Sources: [Manifold/src/Manifold.Cli/CliApplication.cs:503-511](../../src/Manifold.Cli/CliApplication.cs)

```mermaid
sequenceDiagram
    participant User as User
    participant App as CliApplication
    participant Invoker as Generated Invoker
    participant Writer as TextWriter

    User->>App: ExecuteAsync(args)
    App->>App: Parse command tokens

    alt Fast Sync Path Available
        App->>Invoker: TryInvokeFastSync()
        Invoker-->>App: FastCliInvocationResult
        App->>App: WriteFastResult()
        App->>Writer: WriteFormattableLineAndReturn()
    else Fast Async Path Available
        App->>Invoker: TryInvokeFast()
        Invoker-->>App: ValueTask of FastCliInvocationResult
        App->>App: WriteFastResult()
        App->>Writer: WriteFormattableLineAndReturn()
    else Standard Path
        App->>Invoker: TryInvoke()
        Invoker-->>App: ValueTask of CliInvocationResult
        App->>App: WriteResultAsync()
        alt JSON Mode
            App->>Writer: JsonSerializer.Serialize()
        else Text Mode
            App->>Writer: WriteLineAsync(text)
        end
    end

    App-->>User: Exit code
```

## CLI Exit Codes

The CLI output pipeline maps operation outcomes to standard exit codes:

```csharp
public static class CliExitCodes
{
    public const int Success = 0;
    public const int UnhandledFailure = 1;
    public const int UsageError = 2;
    public const int Unavailable = 3;
}
```

Sources: [Manifold/src/Manifold.Cli/CliExitCodes.cs:1-9](../../src/Manifold.Cli/CliExitCodes.cs)

| Exit Code | Constant | Trigger |
|-----------|----------|---------|
| 0 | `Success` | Operation completed, result written |
| 1 | `UnhandledFailure` | Unhandled exception |
| 2 | `UsageError` | `ArgumentException` (missing/invalid parameters) |
| 3 | `Unavailable` | `InvalidOperationException` (operation not found) |

## McpTextContentResponseWriter

A high-performance static writer that serializes `FastMcpInvocationResult` into the MCP protocol response envelope. It uses raw UTF-8 byte manipulation and `IBufferWriter<byte>` for zero-copy output.

### Output Format

All MCP tool responses are wrapped in the standard MCP content envelope:

```json
{
  "isError": false,
  "content": [
    {
      "type": "text",
      "text": "<result_value>"
    }
  ]
}
```

### Fast Path vs. Slow Path

The writer implements a two-tier strategy. For `None`, `Boolean`, `Number`, and `LargeNumber` kinds, it writes raw UTF-8 bytes directly to the buffer. For all other kinds, it falls through to `WriteSlow` which uses `Utf8JsonWriter`:

```csharp
public static void WriteCallToolResponse(IBufferWriter<byte> writer, in FastMcpInvocationResult invocation)
{
    switch (invocation.Kind)
    {
        case FastMcpInvocationKind.None:
            WriteEmpty(writer);
            return;
        case FastMcpInvocationKind.Boolean:
            WriteBoolean(writer, invocation.Boolean);
            return;
        case FastMcpInvocationKind.Number:
            WriteInt32(writer, invocation.Number);
            return;
        case FastMcpInvocationKind.LargeNumber:
            WriteInt64(writer, invocation.LargeNumber);
            return;
    }

    WriteSlow(writer, in invocation);
}
```

Sources: [Manifold/src/Manifold.Mcp/McpTextContentResponseWriter.cs:9-131](../../src/Manifold.Mcp/McpTextContentResponseWriter.cs)

### Text Content Formatting by Kind

The `GetTextContent` method converts each result kind to its string representation for embedding in the MCP envelope:

| Kind | Formatting Strategy |
|------|-------------------|
| `None` | `string.Empty` |
| `Text` | Direct string value |
| `Boolean` | `"true"` / `"false"` |
| `Number` | `int.ToString(InvariantCulture)` |
| `LargeNumber` | `long.ToString(InvariantCulture)` |
| `RealNumber` | `double.ToString(InvariantCulture)` |
| `PreciseNumber` | `decimal.ToString(InvariantCulture)` |
| `Identifier` | `Guid.ToString()` |
| `Timestamp` | `DateTimeOffset.ToString("O", InvariantCulture)` (ISO 8601) |
| `Structured` | `JsonSerializer.Serialize(value, type)` |

Sources: [Manifold/src/Manifold.Mcp/McpTextContentResponseWriter.cs:84-102](../../src/Manifold.Mcp/McpTextContentResponseWriter.cs)

### Binary-Level Optimizations

The fast-path methods write UTF-8 literal spans directly. The response prefix and suffix are compiled as UTF-8 byte literals using the `u8` suffix:

```csharp
private static ReadOnlySpan<byte> ResponsePrefix => "{\"isError\":false,\"content\":[{\"type\":\"text\",\"text\":\""u8;
private static ReadOnlySpan<byte> ResponseSuffix => "\"}]}"u8;
```

Integer formatting uses `Utf8Formatter.TryFormat` to write directly into the buffer without string intermediation:

```csharp
private static void WriteFormatted(IBufferWriter<byte> writer, int value)
{
    Span<byte> destination = writer.GetSpan(11);
    if (!Utf8Formatter.TryFormat(value, destination, out int written))
        throw new InvalidOperationException("Failed to format MCP int response.");
    writer.Advance(written);
}
```

Sources: [Manifold/src/Manifold.Mcp/McpTextContentResponseWriter.cs:11-12](../../src/Manifold.Mcp/McpTextContentResponseWriter.cs), [McpTextContentResponseWriter.cs:112-130](../../src/Manifold.Mcp/McpTextContentResponseWriter.cs)

```mermaid
flowchart TD
    A["FastMcpInvocationResult"] --> B{"Kind?"}
    B -->|None| C["WriteEmpty: prefix + suffix"]
    B -->|Boolean| D["WriteBoolean: prefix + true/false + suffix"]
    B -->|Number| E["WriteInt32: prefix + Utf8Formatter + suffix"]
    B -->|LargeNumber| F["WriteInt64: prefix + Utf8Formatter + suffix"]
    B -->|Text, RealNumber, PreciseNumber,\nIdentifier, Timestamp, Structured| G["WriteSlow: Utf8JsonWriter"]
    G --> H["GetTextContent()"]
    H --> I["Utf8JsonWriter envelope"]
    C --> J["IBufferWriter output"]
    D --> J
    E --> J
    F --> J
    I --> J
```

## MCP Invoker Interfaces

The MCP surface defines three invoker interfaces, mirroring the CLI pattern:

```csharp
public interface IMcpToolInvoker
{
    public bool TryInvoke(
        string toolName, JsonElement? arguments,
        IServiceProvider? services, CancellationToken cancellationToken,
        out ValueTask<OperationInvocationResult> invocation);
}

public interface IFastMcpToolInvoker
{
    public bool TryInvokeFast(
        string toolName, JsonElement? arguments,
        IServiceProvider? services, CancellationToken cancellationToken,
        out ValueTask<FastMcpInvocationResult> invocation);
}

public interface IFastSyncMcpToolInvoker
{
    public bool TryInvokeFastSync(
        string toolName, JsonElement? arguments,
        IServiceProvider? services, CancellationToken cancellationToken,
        out FastMcpInvocationResult invocation);
}
```

Sources: [Manifold/src/Manifold.Mcp/McpInvoker.cs:7-35](../../src/Manifold.Mcp/McpInvoker.cs)

## JSON Output Serialization

### CLI JSON Mode

When the `--json` flag is passed, the CLI output pipeline follows a priority chain:

1. **Pre-serialized payload**: If `RawJsonPayload` is non-null and non-empty, write directly to the output stream (zero-copy when `rawOutput` Stream is available)
2. **Dynamic serialization**: Use `JsonSerializer.Serialize(result, resultType, options)` with the configured `JsonSerializerOptions`

The default JSON options use `JsonSerializerDefaults.Web` (camelCase naming) with `WriteIndented = true`:

```csharp
this.jsonSerializerOptions = jsonSerializerOptions ?? new JsonSerializerOptions(JsonSerializerDefaults.Web)
{
    WriteIndented = true
};
```

Sources: [Manifold/src/Manifold.Cli/CliApplication.cs:41-44](../../src/Manifold.Cli/CliApplication.cs)

### MCP JSON Serialization

The MCP surface uses `McpTextContentResponseWriter` for fast-path results, which embeds the text representation inside the MCP response envelope. For `Structured` kinds, the value is serialized via `JsonSerializer.Serialize` using the stored `StructuredValueType`:

```csharp
FastMcpInvocationKind.Structured => invocation.StructuredValue is null
    ? string.Empty
    : JsonSerializer.Serialize(invocation.StructuredValue,
        invocation.StructuredValueType ?? invocation.StructuredValue.GetType()),
```

Sources: [Manifold/src/Manifold.Mcp/McpTextContentResponseWriter.cs:97-99](../../src/Manifold.Mcp/McpTextContentResponseWriter.cs)

## End-to-End Result Flow

```mermaid
sequenceDiagram
    participant Op as User Operation
    participant Gen as Generated Invoker
    participant Fmt as IResultFormatter
    participant CLI as CliApplication
    participant MCP as McpTextContentResponseWriter
    participant Out as Output

    Op->>Gen: Return value

    alt CLI Surface - Fast Path
        Gen->>Gen: FastCliInvocationResult.FromXxx()
        Gen-->>CLI: FastCliInvocationResult
        CLI->>CLI: WriteFastResult()
        CLI->>Out: Stack-alloc formatted text
    end

    alt CLI Surface - Standard Path
        Gen->>Gen: CliBinding.FormatDefaultText()
        opt Has ResultFormatter
            Gen->>Fmt: FormatText(result, context)
            Fmt-->>Gen: Formatted string
        end
        Gen-->>CLI: CliInvocationResult
        alt --json flag
            CLI->>Out: JsonSerializer.Serialize()
        else text mode
            CLI->>Out: WriteLineAsync(text)
        end
    end

    alt MCP Surface
        Gen->>Gen: FastMcpInvocationResult.FromXxx()
        Gen-->>MCP: FastMcpInvocationResult
        alt Primitive kind
            MCP->>Out: Raw UTF-8 bytes
        else Complex kind
            MCP->>MCP: GetTextContent()
            MCP->>Out: Utf8JsonWriter envelope
        end
    end
```

## Related Pages

- [Architecture Overview](Architecture-Overview) — High-level system architecture and the dual-surface dispatch model
- [Core Contracts — Manifold Package](Core-Contracts) — `IResultFormatter`, `OperationContext`, and core enums
- [CLI Runtime — Manifold.Cli](CLI-Runtime) — Complete CLI dispatch pipeline including result output
- [MCP Runtime — Manifold.Mcp](MCP-Runtime) — MCP invoker interfaces and response formatting
- [Source Generator — Manifold.Generators](Source-Generator) — How invokers and result construction code are generated
- [Attributes and Operation Definition](Attributes-and-Operation-Definition) — `[ResultFormatter]` attribute reference
- [Performance and Benchmarks](Performance-and-Benchmarks) — Zero-allocation fast-path design and benchmark data
- [Sample Operations Reference](Sample-Operations-Reference) — Practical examples of result formatting patterns
- [Dependency Injection and Service Resolution](Dependency-Injection-and-Service-Resolution) — How formatters are resolved from DI
