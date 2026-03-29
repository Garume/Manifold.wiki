# Home

Manifold is a .NET framework for defining an operation once and exposing it through both CLI and MCP (Model Context Protocol) surfaces. This wiki serves as the comprehensive reference for the Manifold project — its architecture, packages, source generator, runtime surfaces, and supporting infrastructure. All documentation covers the [Manifold repository](https://github.com/Garume/Manifold).

This page provides a high-level orientation: what Manifold does, its core concepts, how to get started, and a navigational index to every other wiki page. For architectural details, see [Architecture Overview](Architecture-Overview). For the full directory layout, see [Project Structure and Tech Stack](Project-Structure-and-Tech-Stack).

## What is Manifold?

Manifold is a source-generator-driven framework that lets developers write a single operation definition and automatically generate the plumbing needed to expose that operation as both a CLI command and an MCP tool. The framework is intentionally transport-agnostic — it provides operation definition, binding, metadata, and fast dispatch, but does not own hosting, transport, or product-specific runtime.

The core model is:

1. **Define** an operation using attributes (`[Operation]`, `[CliCommand]`, `[McpTool]`)
2. **Generate** descriptors and invokers at compile time via an incremental source generator
3. **Wire** those generated artifacts into a CLI and/or MCP host application

Sources: [README.md:11-21](https://github.com/Garume/Manifold/blob/main/README.md)

## Package Overview

Manifold is organized into four NuGet packages, each with a distinct responsibility:

| Package | Target Framework | Purpose |
|---------|-----------------|---------|
| `Manifold` | net10.0 | Core contracts, descriptors, attributes, and binding primitives |
| `Manifold.Cli` | net10.0 | CLI runtime: command parsing, argument binding, and fast invocation |
| `Manifold.Generators` | netstandard2.0 | Incremental source generator emitting registries, invokers, and catalogs |
| `Manifold.Mcp` | net10.0 | MCP metadata, JSON argument parsing, and invocation helpers |

Sources: [src/Manifold/Manifold.csproj:1-19](https://github.com/Garume/Manifold/blob/main/src/Manifold/Manifold.csproj), [src/Manifold.Cli/Manifold.Cli.csproj:1-22](https://github.com/Garume/Manifold/blob/main/src/Manifold.Cli/Manifold.Cli.csproj), [src/Manifold.Generators/Manifold.Generators.csproj:1-45](https://github.com/Garume/Manifold/blob/main/src/Manifold.Generators/Manifold.Generators.csproj), [src/Manifold.Mcp/Manifold.Mcp.csproj:1-26](https://github.com/Garume/Manifold/blob/main/src/Manifold.Mcp/Manifold.Mcp.csproj)

```mermaid
flowchart TD
    subgraph Core["Manifold (Core)"]
        A[IOperation Interface]
        B[Attributes]
        C[Descriptors]
    end
    subgraph Gen["Manifold.Generators"]
        D[Source Generator]
    end
    subgraph CLI["Manifold.Cli"]
        E[CliApplication]
        F[CLI Invokers]
    end
    subgraph MCP["Manifold.Mcp"]
        G[MCP Invokers]
        H[MCP Catalog]
    end

    D -->|analyzes| Core
    D -->|emits| F
    D -->|emits| G
    D -->|emits| H
    CLI -->|depends on| Core
    MCP -->|depends on| Core
```

For a deeper look at how these packages interact, see [Architecture Overview](Architecture-Overview).

## Core Concepts

### Operations

An **operation** is the fundamental unit of work in Manifold. Each operation has a canonical identifier (e.g., `"math.add"`), optional surface-specific names, parameter bindings, and a return type. Operations are the single source of truth from which all CLI commands and MCP tools are derived.

Manifold supports two authoring styles:

| Style | When to Use | DI Required? |
|-------|------------|--------------|
| **Static method** | Simple, stateless operations | Only if `[FromServices]` is used |
| **Class-based** (`IOperation<TRequest, TResult>`) | Operations requiring DI, rich request types, or lifecycle management | Yes — register in DI container |

Sources: [src/Manifold/IOperation.cs:1-9](https://github.com/Garume/Manifold/blob/main/src/Manifold/IOperation.cs), [README.md:46-49](https://github.com/Garume/Manifold/blob/main/README.md)

### Source Generation Pipeline

The `Manifold.Generators` package contains an incremental C# source generator that runs at compile time. It analyzes all methods and classes annotated with `[Operation]` and emits four generated types:

| Generated Type | Purpose |
|---------------|---------|
| `GeneratedOperationRegistry` | Registry of all operation descriptors |
| `GeneratedCliInvoker` | CLI binding and dispatch layer |
| `GeneratedMcpCatalog` | MCP tool discovery metadata |
| `GeneratedMcpInvoker` | MCP binding and dispatch layer |

Sources: [src/Manifold.Generators/OperationDescriptorGenerator.cs:10-76](https://github.com/Garume/Manifold/blob/main/src/Manifold.Generators/OperationDescriptorGenerator.cs), [README.md:37-44](https://github.com/Garume/Manifold/blob/main/README.md)

```mermaid
flowchart TD
    A["[Operation] Attribute"] --> B[Source Generator]
    B --> C[GeneratedOperationRegistry]
    B --> D[GeneratedCliInvoker]
    B --> E[GeneratedMcpCatalog]
    B --> F[GeneratedMcpInvoker]
    C --> G[CLI Host]
    D --> G
    E --> H[MCP Host]
    F --> H
```

For full details on the generator, see [Source Generator — Manifold.Generators](Source-Generator).

### Dual-Surface Dispatch

Manifold exposes operations through two runtime surfaces:

- **CLI Surface** — Command-line parsing, positional arguments, named options, help text, and exit codes. See [CLI Runtime — Manifold.Cli](CLI-Runtime).
- **MCP Surface** — JSON-based argument parsing, tool discovery metadata, and integration with the Model Context Protocol SDK. See [MCP Runtime — Manifold.Mcp](MCP-Runtime).

Operations can be restricted to a single surface using `[CliOnly]` or `[McpOnly]`, or exposed on both (the default).

```mermaid
flowchart TD
    OP[Operation Definition] --> GEN[Source Generator]
    GEN --> CLI_INV[GeneratedCliInvoker]
    GEN --> MCP_INV[GeneratedMcpInvoker]
    CLI_INV --> CLI_APP[CliApplication]
    MCP_INV --> MCP_HOST[MCP Host]
    CLI_APP --> TERM[Terminal User]
    MCP_HOST --> AI[AI Agent / LLM]
```

Sources: [src/Manifold/DescriptorModels.cs:3-16](https://github.com/Garume/Manifold/blob/main/src/Manifold/DescriptorModels.cs)

## Quick-Start Guide

### 1. Install Packages

Choose the packages based on your scenario:

| Scenario | Packages |
|----------|----------|
| Define operations only | `Manifold`, `Manifold.Generators` |
| CLI application | `Manifold`, `Manifold.Generators`, `Manifold.Cli` |
| MCP host | `Manifold`, `Manifold.Generators`, `Manifold.Mcp` |
| Both CLI and MCP | All four packages |

Example for a CLI application:

```xml
<ItemGroup>
  <PackageReference Include="Manifold" Version="1.0.0" />
  <PackageReference Include="Manifold.Generators" Version="1.0.0" PrivateAssets="all" />
  <PackageReference Include="Manifold.Cli" Version="1.0.0" />
</ItemGroup>
```

Sources: [README.md:53-86](https://github.com/Garume/Manifold/blob/main/README.md)

### 2. Define an Operation

**Static method style:**

```csharp
using Manifold;

public static class MathOperations
{
    [Operation("math.add", Summary = "Adds two integers.")]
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

**Class-based style:**

```csharp
using Manifold;

[Operation("weather.preview", Description = "Return a pretend weather summary.")]
[CliCommand("weather", "preview")]
[McpTool("weather_preview")]
public sealed class WeatherPreviewOperation : IOperation<WeatherPreviewOperation.Request, string>
{
    public ValueTask<string> ExecuteAsync(Request request, OperationContext context)
    {
        return ValueTask.FromResult(
            $"{request.City}: sunny, {request.Days} day(s) ahead.");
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

Sources: [samples/Manifold.Samples.Operations/SampleOperations.cs:4-40](https://github.com/Garume/Manifold/blob/main/samples/Manifold.Samples.Operations/SampleOperations.cs)

For all available attributes and patterns, see [Attributes and Operation Definition](Attributes-and-Operation-Definition) and [Sample Operations Reference](Sample-Operations-Reference).

### 3. Wire a CLI Host

```csharp
using Manifold.Cli;
using Manifold.Generated;
using Microsoft.Extensions.DependencyInjection;

ServiceCollection services = new();
services.AddTransient<WeatherPreviewOperation>();
IServiceProvider serviceProvider = services.BuildServiceProvider();

CliApplication application = new(
    GeneratedOperationRegistry.Operations,
    new GeneratedCliInvoker(),
    serviceProvider,
    rawOutput: Console.OpenStandardOutput());

return await application.ExecuteAsync(args, Console.Out, Console.Error);
```

Run it:

```powershell
dotnet run -- math add 2 3
dotnet run -- weather preview --city Tokyo --days 3
```

Sources: [samples/Manifold.Samples.CliHost/Program.cs:1-23](https://github.com/Garume/Manifold/blob/main/samples/Manifold.Samples.CliHost/Program.cs)

For a detailed walkthrough, see [Sample — CLI Host](Sample-CLI-Host).

### 4. Wire an MCP Host

**Stdio transport:**

```csharp
using Manifold.Generated;

HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
builder.Services.AddTransient<WeatherPreviewOperation>();
builder.Services.AddGeneratedMcpServer()
    .WithStdioServerTransport();

IHost host = builder.Build();
await host.RunAsync();
```

**HTTP transport:**

```csharp
using Manifold.Generated;

WebApplicationBuilder builder = WebApplication.CreateBuilder(args);
builder.Services.AddTransient<WeatherPreviewOperation>();
builder.Services.AddGeneratedMcpServer()
    .WithHttpTransport();

WebApplication app = builder.Build();
app.MapMcp("/mcp");
await app.RunAsync();
```

Sources: [samples/Manifold.Samples.McpStdioHost/Program.cs:1-12](https://github.com/Garume/Manifold/blob/main/samples/Manifold.Samples.McpStdioHost/Program.cs), [samples/Manifold.Samples.McpHttpHost/Program.cs:1-19](https://github.com/Garume/Manifold/blob/main/samples/Manifold.Samples.McpHttpHost/Program.cs)

For detailed walkthroughs, see [Samples — MCP Hosts (Stdio and HTTP)](Samples-MCP-Hosts).

## End-to-End Flow

The following diagram shows the complete lifecycle from operation definition through source generation to runtime dispatch on both surfaces:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant SG as Source Generator
    participant Reg as GeneratedOperationRegistry
    participant CLI as CliApplication
    participant MCP as MCP Host
    participant User as Terminal User
    participant AI as AI Agent

    Dev->>SG: Annotate with [Operation]
    SG->>Reg: Emit registry & invokers
    Dev->>CLI: Wire registry + CLI invoker
    Dev->>MCP: Wire registry + MCP invoker

    User->>CLI: math add 2 3
    CLI->>CLI: Parse args, resolve operation
    CLI->>CLI: Invoke via GeneratedCliInvoker
    CLI->>User: Output: 5

    AI->>MCP: Call tool "math_add" {x:2, y:3}
    MCP->>MCP: Parse JSON, resolve tool
    MCP->>MCP: Invoke via GeneratedMcpInvoker
    MCP->>AI: Result: 5
```

## Key Design Principles

| Principle | Description |
|-----------|-------------|
| **Define once, expose everywhere** | A single `[Operation]` definition drives both CLI and MCP surfaces |
| **Compile-time safety** | The source generator validates operations at build time with diagnostics DMCF001–DMCF005 |
| **Zero-allocation fast paths** | `FastCliInvocationResult` and `FastMcpInvocationResult` use union-overlay structs for hot-path dispatch |
| **Transport agnostic** | The framework provides binding primitives, not hosting; transport is the application's responsibility |
| **Minimal ceremony** | Static method operations require no DI, no base class, and no interface implementation |

Sources: [src/Manifold.Cli/FastCliInvocationResult.cs:1-240](https://github.com/Garume/Manifold/blob/main/src/Manifold.Cli/FastCliInvocationResult.cs), [src/Manifold.Generators/OperationDescriptorGenerator.cs:27-61](https://github.com/Garume/Manifold/blob/main/src/Manifold.Generators/OperationDescriptorGenerator.cs)

For performance details and benchmark results, see [Performance and Benchmarks](Performance-and-Benchmarks).

## Repository Structure

```
Manifold/
├── src/
│   ├── Manifold/                    # Core contracts and attributes
│   ├── Manifold.Cli/                # CLI runtime
│   ├── Manifold.Generators/         # Source generator
│   └── Manifold.Mcp/               # MCP runtime
├── tests/
│   ├── Manifold.Tests/
│   ├── Manifold.Cli.Tests/
│   ├── Manifold.Generators.Tests/
│   ├── Manifold.Mcp.Tests/
│   └── Manifold.Samples.Tests/
├── samples/
│   ├── Manifold.Samples.Operations/ # Shared sample operations
│   ├── Manifold.Samples.CliHost/    # CLI host example
│   ├── Manifold.Samples.McpStdioHost/  # MCP stdio host example
│   └── Manifold.Samples.McpHttpHost/   # MCP HTTP host example
├── benchmarks/
├── build/                           # PowerShell build scripts
├── Directory.Build.props            # Global build configuration
└── Manifold.slnx                    # Solution file
```

Sources: [Manifold.slnx:1-22](https://github.com/Garume/Manifold/blob/main/Manifold.slnx), [Directory.Build.props:1-34](https://github.com/Garume/Manifold/blob/main/Directory.Build.props)

For the full breakdown, see [Project Structure and Tech Stack](Project-Structure-and-Tech-Stack).

## Wiki Navigation Index

### Architecture and Design
- [Architecture Overview](Architecture-Overview) — Four-package design, dependency graph, and dual-surface dispatch model
- [Project Structure and Tech Stack](Project-Structure-and-Tech-Stack) — Directory layout, all 16 projects, frameworks, and tooling

### Core Framework
- [Core Contracts — Manifold Package](Core-Contracts) — IOperation, OperationContext, descriptors, and enums
- [Attributes and Operation Definition](Attributes-and-Operation-Definition) — Complete attribute reference and authoring patterns
- [Parameter Binding and Type Conversion](Parameter-Binding-and-Type-Conversion) — Argument/option binding, type conversion, service injection
- [Result Types and Formatting](Result-Types-and-Formatting) — Result structs, IResultFormatter, and JSON serialization
- [Dependency Injection and Service Resolution](Dependency-Injection-and-Service-Resolution) — `[FromServices]`, service provider threading, registration patterns

### Source Generator
- [Source Generator — Manifold.Generators](Source-Generator) — Generation pipeline, emitted artifacts, and diagnostics
- [Diagnostics and Compile-Time Validation](Diagnostics-and-Compile-Time-Validation) — DMCF001–DMCF005 diagnostic rules

### Runtime Surfaces
- [CLI Runtime — Manifold.Cli](CLI-Runtime) — CliApplication, command parsing, fast-path invocation, exit codes
- [MCP Runtime — Manifold.Mcp](MCP-Runtime) — MCP invokers, JSON binding, tool catalog, response formatting
- [Performance and Benchmarks](Performance-and-Benchmarks) — Zero-allocation design, frozen dictionaries, benchmark results

### Samples
- [Sample — CLI Host](Sample-CLI-Host) — CLI host wiring walkthrough
- [Samples — MCP Hosts (Stdio and HTTP)](Samples-MCP-Hosts) — MCP transport host walkthroughs
- [Sample Operations Reference](Sample-Operations-Reference) — Pattern catalog of sample operations

### Build and Quality
- [Build System and Scripts](Build-System-and-Scripts) — PowerShell scripts, MSBuild configuration, NuGet packing
- [CI/CD and Release Pipeline](CI-CD-and-Release-Pipeline) — GitHub Actions workflows, release flow
- [Testing Strategy](Testing-Strategy) — xUnit v3, test projects, coverage enforcement
- [Architecture Validation and Code Quality](Architecture-Validation-and-Code-Quality) — Structural validation, code style, analyzer rules

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Project Structure and Tech Stack](Project-Structure-and-Tech-Stack)
- [Core Contracts — Manifold Package](Core-Contracts)
- [Attributes and Operation Definition](Attributes-and-Operation-Definition)
- [Source Generator — Manifold.Generators](Source-Generator)
- [CLI Runtime — Manifold.Cli](CLI-Runtime)
- [MCP Runtime — Manifold.Mcp](MCP-Runtime)
- [Sample — CLI Host](Sample-CLI-Host)
- [Samples — MCP Hosts (Stdio and HTTP)](Samples-MCP-Hosts)
- [Parameter Binding and Type Conversion](Parameter-Binding-and-Type-Conversion)
- [Sample Operations Reference](Sample-Operations-Reference)
- [Diagnostics and Compile-Time Validation](Diagnostics-and-Compile-Time-Validation)
- [Build System and Scripts](Build-System-and-Scripts)
- [CI/CD and Release Pipeline](CI-CD-and-Release-Pipeline)
- [Testing Strategy](Testing-Strategy)
- [Performance and Benchmarks](Performance-and-Benchmarks)
- [Dependency Injection and Service Resolution](Dependency-Injection-and-Service-Resolution)
- [Result Types and Formatting](Result-Types-and-Formatting)
- [Architecture Validation and Code Quality](Architecture-Validation-and-Code-Quality)
