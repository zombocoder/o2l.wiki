# O²L Programming Language Wiki
Welcome to the comprehensive technical documentation for the O²L Programming Language.

## 📚 Documentation Structure

### Language Reference
- [**Language Overview**](Language-Overview.md) - Complete introduction to O²L
- [**Syntax Guide**](Syntax-Guide.md) - Detailed syntax documentation
- [**Type System**](Type-System.md) - O²L's type system and data types
- [**Object System**](Object-System.md) - Objects, properties, and methods
- [**Memory Management**](Memory-Management.md) - Mutability and memory model
- [**Standard Library**](Standard-Library.md) - Built-in libraries and functions

### Advanced Topics  
- [**FFI Integration**](FFI-Integration.md) - Foreign Function Interface
- [**Protocol System**](Protocol-System.md) - Protocols and interfaces
- [**Module System**](Module-System.md) - Import/export and package management
- [**Error Handling**](Error-Handling.md) - Exception handling and result types
- [**Concurrency**](Concurrency.md) - Threading and async patterns
- [**Runtime Environment**](Runtime-Environment.md) - Virtual machine and execution

### Development
- [**Compiler Architecture**](Compiler-Architecture.md) - Lexer, parser, and interpreter
- [**AST Structure**](AST-Structure.md) - Abstract syntax tree documentation
- [**Runtime Systems**](Runtime-Systems.md) - Core runtime components
- [**Language Server**](Language-Server.md) - LSP implementation and tooling
- [**Build System**](Build-System.md) - CMake configuration and compilation

### Examples & Tutorials
- [**Getting Started**](Getting-Started.md) - Your first O²L program
- [**Code Examples**](Code-Examples.md) - Practical programming examples
- [**Best Practices**](Best-Practices.md) - Idiomatic O²L programming
- [**Migration Guide**](Migration-Guide.md) - Coming from other languages

---

## 🚀 Quick Start

```o2l
Object HelloWorld {
    @external method main(): Void {
        System.println("Hello, O²L World!")
    }
}
```

## 📖 About O²L

O²L is a modern programming language that emphasizes:
- **Object-oriented design** with immutable properties
- **Strong typing** with type inference
- **Memory safety** through controlled mutability  
- **FFI integration** for native library interop
- **Protocol-based interfaces** for flexible abstractions
- **Modern standard library** with built-in HTTP, JSON, and more

## 🛠 Language Features

- Dual mutability system (immutable object properties, mutable method variables)
- Advanced type system with records, enums, and protocols
- Native FFI support for C library integration
- Built-in HTTP client/server, JSON handling, regular expressions
- Comprehensive standard library for system operations
- Module system with import/export capabilities
- Exception handling with try-catch-finally blocks
- Iterator protocol for collections and custom types

---

*This documentation covers O²L version 0.0.1 and is continuously updated.*