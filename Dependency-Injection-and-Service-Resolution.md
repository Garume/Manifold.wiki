# Dependency Injection and Service Resolution

Manifold integrates with `Microsoft.Extensions.DependencyInjection` to provide service injection at operation invocation time. Services flow from the host application's `IServiceProvider` through invoker interfaces, binding helpers, and `OperationContext`, enabling both parameter-level injection via the `[FromServices]` attribute and constructor injection for class-based operations. This page documents every layer of the dependency injection pipeline: attribute declaration, source generator analysis, generated code emission, runtime resolution, and host registration patterns.

This page covers the core `Manifold` package (attribute, context, binding utilities), `Manifold.Cli` and `Manifold.Mcp` (surface-specific binding helpers), and `Manifold.Generators` (code generation for service resolution). For the overall architecture, see [Architecture Overview](Architecture-Overview). For parameter binding mechanics, see [Parameter Binding and Type Conversion](Parameter-Binding-and-Type-Conversion).

## Overview of the DI Pipeline

The following diagram shows the end-to-end flow of an `IServiceProvider` from host registration through to operation execution.

```mermaid
flowchart TD
    A["Host Application"] -->|registers services| B["IServiceProvider"]
    B -->|passed to| C["CliApplication / MCP Host"]
    C -->|threads through| D["Invoker Interface"]
    D -->|delegates to| E["Generated Invoker"]
    E -->|calls| F["CliBinding / McpBinding"]
    F -->|GetRequiredService| G["Resolved Service"]
    E -->|creates| H["OperationContext"]
    H -->|carries IServiceProvider| I["Operation Method"]
    G -->|injected as parameter| I
```

## The [FromServices] Attribute

The `[FromServices]` attribute is a simple marker attribute that indicates a method parameter should be resolved from the dependency injection container rather than bound from user input (CLI arguments/options or MCP JSON arguments).

```csharp
[AttributeUsage(AttributeTargets.Parameter, AllowMultiple = false, Inherited = false)]
public sealed class FromServicesAttribute : Attribute;
```

Sources: [Manifold/src/Manifold/ParameterAttributes.cs:91-92](../../../Github/Manifold/src/Manifold/ParameterAttributes.cs)

### Usage Example — Static Method

```csharp
[Operation("math.add", Description = "Add two integers.")]
[CliCommand("math", "add")]
public static Task<int> AddAsync(
    [Argument(0, Name = "x")] int x,
    [Argument(1, Name = "y")] int y,
    [FromServices] IMathOffsetProvider offsets,
    CancellationToken cancellationToken = default)
{
    return Task.FromResult(x + y + offsets.Offset);
}
```

Sources: [Manifold/tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs:63-73](../../../Github/Manifold/tests/Manifold.Cli.Tests/Samples/SampleCliOperations.cs)

Parameters marked with `[FromServices]` are excluded from CLI help text, MCP tool schemas, and user-facing parameter lists. They are invisible to consumers and resolved entirely at runtime.

## ParameterSource.Service Enum Value

The source generator maps `[FromServices]` parameters to the `ParameterSource.Service` enum value. This value is part of the `ParameterDescriptor` record, which describes each parameter's binding strategy.

```csharp
public enum ParameterSource
{
    Option = 0,
    Argument = 1,
    Service = 2,
    CancellationToken = 3
}
```

Sources: [Manifold/src/Manifold/DescriptorModels.cs:18-24](../../../Github/Manifold/src/Manifold/DescriptorModels.cs)

The `ParameterDescriptor` record carries the `Source` field, which the runtime uses to determine how each parameter is bound:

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

Sources: [Manifold/src/Manifold/DescriptorModels.cs:26-36](../../../Github/Manifold/src/Manifold/DescriptorModels.cs)

## Source Generator Analysis of [FromServices]

The incremental source generator detects `[FromServices]` during parameter analysis and emits the appropriate service resolution code. The generator recognizes the attribute by its metadata name and creates a `ParameterCandidate` with `ParameterSourceCandidate.Service`.

```mermaid
flowchart TD
    A["Analyze Parameter"] --> B{"Has [FromServices]?"}
    B -->|Yes| C["Create ParameterCandidate\nSource = Service"]
    B -->|No| D{"Has [Option]?"}
    D -->|Yes| E["Source = Option"]
    D -->|No| F{"Has [Argument]?"}
    F -->|Yes| G["Source = Argument"]
    F -->|No| H{"Is CancellationToken?"}
    H -->|Yes| I["Source = CancellationToken"]
    H -->|No| J["Emit DMCF003 Error"]
```

Key generator logic:

```csharp
bool hasFromServices = HasAttribute(parameterSymbol, FromServicesAttributeMetadataName);
// ...
if (hasFromServices)
    return ParameterAnalysisResult.FromCandidate(
        new ParameterCandidate(parameterSymbol.Name, parameterTypeName,
            ParameterSourceCandidate.Service, false, null, null, aliases, cliName, mcpName));
```

Sources: [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:22](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs), [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:294-327](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs)

If a parameter has neither `[Option]`, `[Argument]`, `[FromServices]`, nor is a `CancellationToken`, the generator emits diagnostic `DMCF003`:

> Parameter '{0}' on operation '{1}' must be bound with [Option], [Argument], [FromServices], or be a CancellationToken

Sources: [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:41-47](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs)

## IServiceProvider Threading Through Invokers

Every invoker interface in Manifold accepts an `IServiceProvider? services` parameter, ensuring the DI container is available at every dispatch level. The following table summarizes all invoker interfaces and how they carry the service provider.

| Interface | Package | Method | Services Parameter |
|---|---|---|---|
| `IOperationInvoker` | Manifold | `TryInvoke` | `IServiceProvider? services` |
| `ICliInvoker` | Manifold.Cli | `TryInvoke` | `IServiceProvider? services` |
| `IFastCliInvoker` | Manifold.Cli | `TryInvokeFast` | `IServiceProvider? services` |
| `IFastSyncCliInvoker` | Manifold.Cli | `TryInvokeFastSync` | `IServiceProvider? services` |
| `IMcpToolInvoker` | Manifold.Mcp | `TryInvoke` | `IServiceProvider? services` |
| `IFastMcpToolInvoker` | Manifold.Mcp | `TryInvokeFast` | `IServiceProvider? services` |
| `IFastSyncMcpToolInvoker` | Manifold.Mcp | `TryInvokeFastSync` | `IServiceProvider? services` |

Sources: [Manifold/src/Manifold/OperationInvoker.cs:8-17](../../../Github/Manifold/src/Manifold/OperationInvoker.cs), [Manifold/src/Manifold.Cli/ICliInvoker.cs:3-13](../../../Github/Manifold/src/Manifold.Cli/ICliInvoker.cs), [Manifold/src/Manifold.Cli/IFastCliInvoker.cs:1-19](../../../Github/Manifold/src/Manifold.Cli/IFastCliInvoker.cs), [Manifold/src/Manifold.Mcp/McpInvoker.cs:7-35](../../../Github/Manifold/src/Manifold.Mcp/McpInvoker.cs)

### Service Flow in CliApplication

`CliApplication` stores the `IServiceProvider?` from its constructor and passes it to every invoker call:

```csharp
public CliApplication(
    IReadOnlyList<OperationDescriptor> operations,
    ICliInvoker cliInvoker,
    IServiceProvider? services = null,
    Stream? rawOutput = null,
    JsonSerializerOptions? jsonSerializerOptions = null)
```

When executing commands, the service provider is forwarded to the invoker:

```csharp
// Fast sync path
fastSyncCliInvoker.TryInvokeFastSync(commandTokens, services, cancellationToken, out ...);

// Fast async path
fastCliInvoker.TryInvokeFast(commandTokens, services, cancellationToken, out ...);

// Standard path
cliInvoker.TryInvoke(operationId, input.Options, input.Arguments, services, ...);
```

Sources: [Manifold/src/Manifold.Cli/CliApplication.cs:19-39](../../../Github/Manifold/src/Manifold.Cli/CliApplication.cs), [Manifold/src/Manifold.Cli/CliApplication.cs:123-130](../../../Github/Manifold/src/Manifold.Cli/CliApplication.cs), [Manifold/src/Manifold.Cli/CliApplication.cs:167-177](../../../Github/Manifold/src/Manifold.Cli/CliApplication.cs)

### Service Flow in Generated MCP Tools

For MCP hosts, the generated `GeneratedMcpTools` class receives `IServiceProvider?` via constructor injection from the DI container itself:

```csharp
[McpServerToolType]
public sealed class GeneratedMcpTools
{
    private readonly IServiceProvider? services;

    public GeneratedMcpTools(IServiceProvider? services = null)
    {
        this.services = services;
    }
    // ... tool methods use this.services for resolution
}
```

Sources: [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:1010-1018](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs)

```mermaid
flowchart TD
    A["Host DI Container"] -->|constructor injection| B["GeneratedMcpTools"]
    B -->|this.services| C["McpBinding.GetRequiredService"]
    C -->|resolves| D["[FromServices] Parameters"]
    B -->|this.services| E["McpBinding.GetRequiredServiceOrThrow"]
    E -->|resolves| F["Class-Based Operation Instance"]
    B -->|this.services| G["OperationContext.ForMcp"]
    G -->|carries services to| H["IOperation.ExecuteAsync"]
```

## Service Resolution Helpers

Manifold provides three parallel implementations of `GetRequiredService` — one in each relevant package. Each follows the same pattern: attempt to resolve from the nullable `IServiceProvider`, throw `InvalidOperationException` if not found.

### OperationBinding.GetRequiredService (Manifold)

```csharp
public static class OperationBinding
{
    public static TService GetRequiredService<TService>(IServiceProvider? services)
        where TService : class
    {
        object? service = services?.GetService(typeof(TService));
        if (service is TService typedService)
            return typedService;

        throw new InvalidOperationException(
            $"Required service '{typeof(TService).FullName}' was not available.");
    }
}
```

Sources: [Manifold/src/Manifold/OperationBinding.cs:1-14](../../../Github/Manifold/src/Manifold/OperationBinding.cs)

### CliBinding.GetRequiredService (Manifold.Cli)

```csharp
public static TService GetRequiredService<TService>(IServiceProvider? services)
    where TService : class
{
    return (TService)GetRequiredService(services, typeof(TService));
}

public static object GetRequiredService(IServiceProvider? services, Type serviceType)
{
    ArgumentNullException.ThrowIfNull(serviceType);
    object? service = services?.GetService(serviceType);
    if (service is not null)
        return service;

    throw new InvalidOperationException(
        $"Required service '{serviceType.FullName}' was not available.");
}
```

Sources: [Manifold/src/Manifold.Cli/CliBinding.cs:239-254](../../../Github/Manifold/src/Manifold.Cli/CliBinding.cs)

### McpBinding.GetRequiredService (Manifold.Mcp)

```csharp
public static TService GetRequiredService<TService>(IServiceProvider? services)
    where TService : class
{
    return (TService)GetRequiredService(services, typeof(TService));
}

public static object GetRequiredService(IServiceProvider? services, Type serviceType)
{
    ArgumentNullException.ThrowIfNull(serviceType);
    object? service = services?.GetService(serviceType);
    if (service is not null)
        return service;

    throw new InvalidOperationException(
        $"Required service '{serviceType.FullName}' was not available.");
}
```

Sources: [Manifold/src/Manifold.Mcp/McpBinding.cs:1-31](../../../Github/Manifold/src/Manifold.Mcp/McpBinding.cs)

### Summary of Resolution Methods

| Method | Package | Used For |
|---|---|---|
| `CliBinding.GetRequiredService<T>` | Manifold.Cli | `[FromServices]` in CLI invokers |
| `CliBinding.GetRequiredServiceOrThrow<T>` | Manifold.Cli | Class-based operation instance resolution (CLI) |
| `McpBinding.GetRequiredService<T>` | Manifold.Mcp | `[FromServices]` in MCP invokers |
| `McpBinding.GetRequiredServiceOrThrow<T>` | Manifold.Mcp | Class-based operation instance resolution (MCP) |
| `OperationBinding.GetRequiredService<T>` | Manifold | Generic operation invoker |
| `OperationContext.GetService<T>` | Manifold | Optional service access within operations |
| `OperationContext.GetRequiredService<T>` | Manifold | Required service access within operations |

## OperationContext and Service Access

`OperationContext` carries the `IServiceProvider` into operation implementations. It is created by the generated invokers and passed to `IOperation<TRequest, TResult>.ExecuteAsync`.

```csharp
public sealed class OperationContext
{
    public OperationContext(
        string? operationId,
        InvocationSurface surface,
        IServiceProvider? services = null,
        object? state = null,
        CancellationToken cancellationToken = default)
    {
        // ...
        Services = services;
    }

    public IServiceProvider? Services { get; }
}
```

Sources: [Manifold/src/Manifold/OperationContext.cs:1-84](../../../Github/Manifold/src/Manifold/OperationContext.cs)

### Service Access Methods

| Method | Return Type | Behavior |
|---|---|---|
| `GetService<TService>()` | `TService?` | Returns `null` if service not found |
| `GetService(Type)` | `object?` | Returns `null` if service not found |
| `GetRequiredService<TService>()` | `TService` | Throws `InvalidOperationException` if not found |
| `GetRequiredService(Type)` | `object` | Throws `InvalidOperationException` if not found |

The `GetService` methods are null-safe — if `Services` is `null`, they return `null` without throwing:

```csharp
public TService? GetService<TService>() where TService : class
{
    return Services?.GetService(typeof(TService)) as TService;
}
```

Sources: [Manifold/src/Manifold/OperationContext.cs:56-83](../../../Github/Manifold/src/Manifold/OperationContext.cs)

### Factory Methods

`OperationContext` provides surface-specific factory methods used by generated invokers:

```csharp
public static OperationContext ForCli(
    string? operationId = null, IServiceProvider? services = null,
    object? state = null, CancellationToken cancellationToken = default);

public static OperationContext ForMcp(
    string? operationId = null, IServiceProvider? services = null,
    object? state = null, CancellationToken cancellationToken = default);

public static OperationContext ForProtocol(
    string? operationId = null, IServiceProvider? services = null,
    object? state = null, CancellationToken cancellationToken = default);
```

Sources: [Manifold/src/Manifold/OperationContext.cs:29-54](../../../Github/Manifold/src/Manifold/OperationContext.cs)

## Generated Code for Service Resolution

The source generator emits different service resolution code depending on the invoker type and operation style.

### CLI Invoker — Static Method with [FromServices]

For static methods, the generated CLI invoker calls `CliBinding.GetRequiredService<T>`:

```csharp
// Generated code (simplified)
private static async ValueTask<CliInvocationResult> InvokeMathAddAsync(
    IReadOnlyDictionary<string, string> options,
    IReadOnlyList<string> arguments,
    IServiceProvider? services,
    CancellationToken cancellationToken)
{
    int __uops_x = CliBinding.ParseInt32(CliBinding.GetRequiredArgument(arguments, 0, "x"), "x");
    int __uops_y = CliBinding.ParseInt32(CliBinding.GetRequiredArgument(arguments, 1, "y"), "y");
    IMathOffsetProvider __uops_offsets = CliBinding.GetRequiredService<IMathOffsetProvider>(services);
    // ...
}
```

Sources: [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:1404-1408](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs)

### MCP Tools — Static Method with [FromServices]

For the `GeneratedMcpTools` class, the generated tool methods resolve services from `this.services`:

```csharp
// Generated code (simplified)
public Task<string> SampleHelloAsync(string targetName, CancellationToken cancellationToken)
{
    IGreetingPrefixProvider __uops_provider = McpBinding.GetRequiredService<IGreetingPrefixProvider>(services);
    return Task.FromResult(SampleMcpOperations.Hello(targetName, __uops_provider, cancellationToken));
}
```

Sources: [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:1859-1868](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs)

### MCP Tools — Class-Based Operation

For class-based operations (`IOperation<TRequest, TResult>`), the generated code resolves the operation instance itself from the DI container and passes `services` into `OperationContext`:

```csharp
// Generated code (simplified)
WeatherPreviewOperation __operation = McpBinding.GetRequiredServiceOrThrow<WeatherPreviewOperation>(services);
__operation.ExecuteAsync(__request, OperationContext.ForMcp("weather.preview", services, cancellationToken: ct));
```

Sources: [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:1872-1883](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs)

```mermaid
sequenceDiagram
    participant Host as Host Application
    participant DI as IServiceProvider
    participant Invoker as Generated Invoker
    participant Binding as CliBinding / McpBinding
    participant Op as Operation Method

    Host->>DI: Register services
    Host->>Invoker: TryInvoke(services)
    Invoker->>Binding: GetRequiredService<T>(services)
    Binding->>DI: GetService(typeof(T))
    DI-->>Binding: Service instance
    Binding-->>Invoker: Resolved service
    Invoker->>Op: Call with injected args
    Note over Op: Also receives OperationContext<br/>with Services property
```

## Two Styles of Service Injection

Manifold supports two complementary DI styles, corresponding to its two operation authoring patterns.

### Style 1: Parameter Injection via [FromServices]

Used with **static method** operations. The `[FromServices]` attribute marks method parameters for resolution at invocation time. The generated invoker calls `CliBinding.GetRequiredService<T>` or `McpBinding.GetRequiredService<T>`.

```csharp
[Operation("sample.hello")]
[McpTool("sample_hello")]
public static string Hello(
    [Option("name")] string name,
    [FromServices] IGreetingPrefixProvider provider,
    CancellationToken cancellationToken = default)
{
    return $"{provider.Prefix}{name}";
}
```

### Style 2: Constructor Injection via DI Container

Used with **class-based operations** implementing `IOperation<TRequest, TResult>`. The operation class is registered in the DI container, and the generated invoker resolves the entire instance. Constructor parameters are injected by the container.

```csharp
[Operation("math.scale")]
[CliCommand("math", "scale")]
internal sealed class MathScaleOperation(IMathOffsetProvider offsets) : IOperation<MathScaleOperation.Request, int>
{
    public ValueTask<int> ExecuteAsync(Request request, OperationContext context)
    {
        return ValueTask.FromResult(request.Value * offsets.Offset);
    }
}
```

The class-based operation accesses additional services at runtime through `OperationContext.GetService<T>()` if needed.

```mermaid
flowchart TD
    subgraph Static["Static Method Operations"]
        A1["[FromServices] parameter"] --> A2["Generator emits\nGetRequiredService call"]
        A2 --> A3["Service resolved\nat invocation time"]
    end

    subgraph Class["Class-Based Operations"]
        B1["Constructor parameters"] --> B2["Resolved by DI container\nwhen instance created"]
        B2 --> B3["Operation instance\nresolved via GetRequiredServiceOrThrow"]
        B3 --> B4["OperationContext.Services\navailable for additional resolution"]
    end
```

## Service Registration Patterns in Host Applications

### CLI Host

The CLI host manually builds a `ServiceCollection`, registers operation types, and passes the built `IServiceProvider` to `CliApplication`:

```csharp
ServiceCollection services = new();
services.AddTransient<WeatherPreviewOperation>();

IServiceProvider serviceProvider = services.BuildServiceProvider();

CliApplication application = new(
    GeneratedOperationRegistry.Operations,
    new GeneratedCliInvoker(),
    serviceProvider,
    rawOutput: Console.OpenStandardOutput(),
    jsonSerializerOptions: new JsonSerializerOptions(JsonSerializerDefaults.Web)
    {
        WriteIndented = true
    });

return await application.ExecuteAsync(args, Console.Out, Console.Error);
```

Sources: [Manifold/samples/Manifold.Samples.CliHost/Program.cs:1-22](../../../Github/Manifold/samples/Manifold.Samples.CliHost/Program.cs)

### MCP Stdio Host

The MCP stdio host uses the .NET Generic Host pattern with the generated `AddGeneratedMcpServer()` extension method:

```csharp
HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
builder.Services.AddTransient<WeatherPreviewOperation>();
builder.Services.AddGeneratedMcpServer()
    .WithStdioServerTransport();

IHost host = builder.Build();
await host.RunAsync();
```

Sources: [Manifold/samples/Manifold.Samples.McpStdioHost/Program.cs:1-12](../../../Github/Manifold/samples/Manifold.Samples.McpStdioHost/Program.cs)

### MCP HTTP Host

The MCP HTTP host uses ASP.NET Core's `WebApplicationBuilder`, which provides built-in DI:

```csharp
WebApplicationBuilder builder = WebApplication.CreateBuilder(args);
builder.Services.AddTransient<WeatherPreviewOperation>();
builder.Services.AddGeneratedMcpServer()
    .WithHttpTransport();

WebApplication app = builder.Build();
app.MapMcp("/mcp");
await app.RunAsync();
```

Sources: [Manifold/samples/Manifold.Samples.McpHttpHost/Program.cs:1-19](../../../Github/Manifold/samples/Manifold.Samples.McpHttpHost/Program.cs)

### Generated AddGeneratedMcpServer Extension

The source generator emits a `GeneratedMcpServiceCollectionExtensions` class with an `AddGeneratedMcpServer` extension method that registers the MCP server with the `GeneratedMcpTools` class:

```csharp
// Generated code
public static class GeneratedMcpServiceCollectionExtensions
{
    public static IMcpServerBuilder AddGeneratedMcpServer(
        this IServiceCollection services)
    {
        ArgumentNullException.ThrowIfNull(services);
        IMcpServerBuilder builder = McpServerServiceCollectionExtensions
            .AddMcpServer(services, static _ => { });
        return McpServerBuilderExtensions.WithTools<GeneratedMcpTools>(builder);
    }
}
```

Sources: [Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs:1029-1041](../../../Github/Manifold/src/Manifold.Generators/OperationDescriptorGenerator.cs)

## Service Registration Checklist

When setting up a Manifold host, the following services must be registered:

| Registration | Required When | Lifetime |
|---|---|---|
| Class-based operation types (e.g., `WeatherPreviewOperation`) | Using `IOperation<TRequest, TResult>` style | Transient recommended |
| Service interfaces used with `[FromServices]` (e.g., `IMathOffsetProvider`) | Any operation uses `[FromServices]` | Any (Singleton/Scoped/Transient) |
| `IResultFormatter` implementations | Using `[ResultFormatter]` attribute | Singleton recommended |

### Test Registration Example

```csharp
private static ServiceProvider CreateServices()
{
    ServiceCollection services = new();
    services.AddSingleton<IMathOffsetProvider>(new ConstantMathOffsetProvider(7));
    services.AddSingleton<WeatherPreviewFormatter>();
    services.AddTransient<MathScaleOperation>();
    services.AddTransient<CounterPreviewOperation>();
    return services.BuildServiceProvider();
}
```

Sources: [Manifold/tests/Manifold.Cli.Tests/GeneratedCliInvokerTests.cs:75-83](../../../Github/Manifold/tests/Manifold.Cli.Tests/GeneratedCliInvokerTests.cs), [Manifold/tests/Manifold.Mcp.Tests/GeneratedMcpInvokerTests.cs:13-17](../../../Github/Manifold/tests/Manifold.Mcp.Tests/GeneratedMcpInvokerTests.cs)

## Error Handling

All service resolution methods throw `InvalidOperationException` with a descriptive message when a required service is not available:

```
Required service 'MyNamespace.IMyService' was not available.
```

This error occurs when:
- The `IServiceProvider` is `null` (services were not configured)
- The requested service type was not registered in the container
- The DI container fails to construct the service instance

The error surfaces at invocation time, not at registration time, so missing service registrations manifest as runtime exceptions when the affected operation is first called.

## Related Pages

- [Architecture Overview](Architecture-Overview) — High-level system architecture and package relationships
- [Core Contracts — Manifold Package](Core-Contracts) — `OperationContext`, `OperationBinding`, `ParameterDescriptor`, and `ParameterSource`
- [Attributes and Operation Definition](Attributes-and-Operation-Definition) — `[FromServices]` and all other operation-defining attributes
- [Source Generator — Manifold.Generators](Source-Generator) — How the generator analyzes `[FromServices]` and emits resolution code
- [Parameter Binding and Type Conversion](Parameter-Binding-and-Type-Conversion) — Full parameter binding pipeline including service injection
- [CLI Runtime — Manifold.Cli](CLI-Runtime) — `CliApplication` and `CliBinding` service resolution
- [MCP Runtime — Manifold.Mcp](MCP-Runtime) — `McpBinding` service resolution and `GeneratedMcpTools`
- [Sample — CLI Host](Sample-CLI-Host) — CLI host service registration walkthrough
- [Samples — MCP Hosts (Stdio and HTTP)](Samples-MCP-Hosts) — MCP host service registration patterns
- [Sample Operations Reference](Sample-Operations-Reference) — Operation examples demonstrating both DI styles
- [Diagnostics and Compile-Time Validation](Diagnostics-and-Compile-Time-Validation) — DMCF003 diagnostic for unsupported parameter binding
