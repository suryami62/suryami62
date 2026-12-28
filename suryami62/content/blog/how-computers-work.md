---
title: "How Computers Work: From Source Code to Machine Instructions"
date: 2026-12-27T09:00:00+07:00
draft: false
description: "A practical guide to computer hardware, software layers, program execution in RAM, and how C# moves from source code to CIL and native machine instructions."
tags:
  - Computer Science
  - Programming
  - .NET
  - C#
  - Hardware
categories:
  - Notes
---
Every program you run follows the same path. Its files sit on an SSD or hard disk. The operating system copies the program into RAM. The CPU executes the copy instruction by instruction. When the program is written in C#, two translators stand between your source file and the processor: a compiler that produces intermediate code and a runtime that turns that code into native machine instructions.

This guide traces that path in six parts: machine language, hardware, software, execution, translation, and a short self-check.

## Why computers only understand machine language

Students search for information and send email, workers build presentations and analyze data, and people at home play games and talk to each other. A smartphone like an iPhone is a computer that runs software too.

Hardware does not understand natural languages such as Indonesian, English, or Greek. Human language is ambiguous, and a processor cannot resolve that ambiguity on its own. At the lowest level, hardware understands only machine language: a low-level language whose instructions are sequences of zeros and ones.

Writing those bit patterns by hand is impractical. Programmers therefore write instructions in a high-level language such as C#. The statements they type are called source code.

Four terms come up early in programming:

- **Algorithm:** a finite, strictly defined sequence of steps that solves a problem. It must reach an end point.
- **Source code:** the high-level statements a programmer writes in a code editor before translation to machine language.
- **IDE (Integrated Development Environment):** a single application that combines a code editor, autocomplete such as IntelliSense, a compiler or interpreter, and a debugger. Visual Studio and VS Code are two examples.
- **Debugging and breakpoints:** debugging is the work of tracking down and reducing logic bugs. A breakpoint pauses execution so you can inspect the current values of variables.

To see the gap between these two levels, look at what a simple addition looks like in machine code. The four instructions below come from the source guide:

| Machine code (binary)   | What the CPU does                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------- |
| `0010 0001 0000 0100` | Loads the first number from the referenced memory location into a working register. |
| `0001 0001 0000 0101` | Adds the value at the next memory address to the value already in the register.     |
| `0011 0001 0000 0110` | Stores the sum from the CPU register back into main memory (RAM).                   |
| `0111 0000 0000 0001` | Marks the finite addition procedure as finished and returns control to the system.  |

In C#, the same idea fits on one line:

```csharp
int result = firstNumber + secondNumber;
```

That line does not depend on one specific piece of hardware. A compiler translates it into the sequence of machine instructions the target processor expects.

## Six hardware components that work as one system

Hardware is the set of physical devices and components that make up a computer. A computer is not a single device. It is a system of parts exchanging data: the microprocessor, main memory, permanent storage, and the interfaces that connect the machine to the outside world.

### CPU (Central Processing Unit)

The CPU executes every task defined in a program. That includes basic arithmetic, logic operations, and control of input/output operations. A modern CPU packs multiple cores and hyperthreading onto one silicon chip, which lets it provide several hardware threads at once.

### RAM (Random Access Memory)

RAM is the main memory area that holds a program while it runs, along with the data that program is processing. It is volatile: when the computer powers off or is unplugged, everything in RAM is lost. A program stored on a hard disk or SSD must be copied into RAM before the CPU can execute it.

### ROM (Read Only Memory)

ROM is special memory that the computer can only read. Its contents cannot be changed by the user. It holds manufacturer instructions and the bootstrap loader, which begins starting the computer the moment power comes on. ROM is non-volatile, so its contents survive a shutdown.

### Secondary storage

Hard disk drives (HDD), solid-state drives (SSD), DVDs, and USB flash drives keep files for the long term. They are non-volatile, so program files and user data remain intact without power. The CPU never executes a program directly from secondary storage. The system must load it into RAM first.

### Input and output devices

Input devices gather data from the outside world and feed it into the computer. Keyboards, mice, and microphones are common examples. Output devices present processed results: monitors, printers, and speakers.

A touch screen does both jobs at once. It accepts finger input and displays visual output in the same piece of hardware.

| Memory or storage                      | Survives power off | Read and write                 | Runs code directly?                                      |
| -------------------------------------- | ------------------ | ------------------------------ | -------------------------------------------------------- |
| RAM                                    | No, volatile       | Fast read and write            | Yes. Running programs and their data live here.          |
| ROM                                    | Yes, non-volatile  | Read-only                      | Holds startup instructions such as the bootstrap loader. |
| Secondary storage (HDD, SSD, DVD, USB) | Yes, non-volatile  | Read and write, except DVD-ROM | No. The program must be copied to RAM first.             |

## Software layers from BIOS to applications

Software controls everything a computer does. From the top layer users interact with down to the layer closest to electrical signals, the stack looks like this:

1. **Application software.** Programs people use for daily tasks: web browsers, word processors, notepad, media players, and video games.
2. **System software.** Three main kinds:
   - Operating systems such as Windows, Linux, macOS, Android, and iOS manage basic operations, memory, and the execution of other programs.
   - Utility software, usually installed with the operating system, keeps the machine working efficiently. Antivirus and backup tools are typical examples.
   - Device drivers translate operating system instructions into commands that a specific piece of hardware understands, such as a mouse or a graphics card.
3. **BIOS (Basic Input/Output System).** The lowest software layer sits closest to the hardware. BIOS acts as a gatekeeper that turns logic into electrical signals so the layers above can reach storage and network cards. When power first arrives, the bootstrap loader stored in ROM starts the system.
4. **Physical foundation.** Below the software sits the hardware: CPU, RAM, ROM, secondary storage, and input/output devices.

A quick sorting exercise makes the layers concrete. Check each item against the categories above:

| Item                                       | Category             | Reason                                                                   |
| ------------------------------------------ | -------------------- | ------------------------------------------------------------------------ |
| Device driver for a mouse or graphics card | System software      | Translates operating system instructions for a specific hardware device. |
| Media player                               | Application software | Performs a daily task for the user.                                      |
| RAM                                        | Hardware             | Physical main memory that holds running programs.                        |
| Antivirus and backup utility               | System software      | Utility program installed to keep the computer working efficiently.      |
| Touch screen                               | Hardware             | Physical device that handles both input and output.                      |
| Web browser                                | Application software | Program users run to browse the web.                                     |

## How a program runs: stored on disk, executed from RAM

The terms "run" and "execute" mean the same thing. When you install an application, its files are copied to secondary storage such as a hard disk or SSD. The program is safe there without power, but it is not running, and the CPU does not execute it from that location.

The execution sequence has five steps:

1. The program is installed on secondary storage. Its files sit on the HDD or SSD and remain intact while the computer is off.
2. The user triggers Run or Execute. The operating system receives the request to start the program and prepares space in RAM.
3. The program copy loads into RAM. The system copies the program from storage into main memory. The original files stay where they are.
4. The CPU executes the copy in RAM. It reads instructions one by one, performs arithmetic and logic operations, and processes input and output data.
5. The program closes or the computer shuts down. The copy in RAM disappears because RAM is volatile. The original program remains on the SSD or HDD for the next launch.

RAM matters because it is much faster than secondary storage. Copying the program into RAM lets the CPU read and execute instructions directly and keeps the machine responsive.

## Compilers, interpreters, and the two-stage path in C#/.NET

Two kinds of software translators bridge high-level source code and machine code: compilers and interpreters. C# and .NET add a two-stage model on top of those ideas so one build can run across operating systems.

| Aspect            | Compiler                                                                               | Interpreter                                                                              |
| ----------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| How it translates | Translates the entire source program at once into a separate machine-language program. | Translates and immediately executes statements line by line.                             |
| Output file       | Produces a standalone machine-language executable.                                     | Produces no separate machine-language file and works directly on source code.            |
| Running again     | No recompilation is needed unless source code changes.                                 | The interpreter must be present every time because translation happens during execution. |
| Software category | Software.                                                                              | Software.                                                                                |

### Why C# compiles code twice

Languages such as C and C++ compile directly to native machine code for one hardware architecture. C# takes a different route. It is designed to be platform-independent: you write and compile a program once, then run it on Windows, Linux, or macOS as long as the .NET runtime is installed.

Stage one runs at build time. The C# compiler, Roslyn, converts source code into Common Intermediate Language (CIL, also called IL) and stores it with type metadata inside an assembly. An assembly is an `.exe` or `.dll` file. CIL is neutral about the target platform.

Stage two runs when the program starts. The virtual machine CLR, or CoreCLR in modern .NET, uses the Just-In-Time (JIT) compiler to translate CIL into native machine instructions for the CPU on that machine.

The same assembly runs on each target platform:

- On Windows x64, CoreCLR JIT translates CIL into instructions for the x64 CPU.
- On Linux x64 or ARM64, the Linux .NET runtime JIT-compiles CIL for the matching architecture.
- On macOS with Apple Silicon, the macOS runtime JIT-compiles CIL for that processor.

If you edit the source, Roslyn rebuilds the assembly once. That new CIL assembly can run on each platform without rewriting the source. The JIT step differs by platform; the CIL stays the same. A native compiler, by contrast, must run again for each target platform after a source change, while an interpreter reads the edited source on its next run without producing a standalone binary.

Java follows a similar pattern. The Java compiler produces bytecode (`.class` files), the JVM initially interprets it, and then JIT-compiles frequently executed parts to native machine code.

In .NET, the CLR also handles automatic memory management through the Garbage Collector (GC) while managed code runs.

The two compilation models differ in when translation happens:

- **Just-In-Time (JIT)** translates IL to machine code exactly when it is needed at run time. Because JIT knows the actual processor, it can optimize code without requiring developers to ship many different binaries.
- **Ahead-of-Time (AOT)** converts code earlier, before it runs, like a traditional compiler. It can cut startup time for large applications and helps meet strict platform rules on some mobile devices.

Every layer in this chain has a job: storage keeps the file, RAM holds the running copy, the CPU executes instructions, and compilers or interpreters close the gap between human-readable code and machine code. Once you can trace that path, compiler errors, startup time, and memory use stop looking like vague symptoms. Each one points to a specific stage in the pipeline.

## Sources

This guide adapts material from:

- Bouras, A. S. (2024). *C# and Algorithmic Thinking for the Complete Beginner: Learn to Think Like a Programmer*
- Price, M. J. (2025). *C# 14 and .NET 10 – Modern Cross-Platform Development Fundamentals: Build modern websites and services with ASP.NET Core, Blazor, and EF Core using Visual Studio 2026*
- *Albahari, J. (2023). *C# 12 in a Nutshell : The Definitive Reference**
- *Albahari, J., & Albahari, B. (2023). C# 12 Pocket Reference: Instant Help for C# 12 Programmers*
- *Stellman, A., & Greene, J. (2024). *Head First C#: A Learner’s Guide to Real-World Programming with C# and .NET**
- *Vroegop, D. (2024). Systems Programming with C# and .NET: Building robust system solutions with C# 12 and .NET 8*
- *Griffiths, I. (2024). Programming C# 12: Build Cloud, Web, and Desktop Applications*
- *Microsoft, *.NET Fundamentals* documentation*

<a href="https://trakteer.id/suryami62/tip" target="_blank" style="height: 72px !important; width: 198px !important;">
  <img src="https://edge-cdn.trakteer.id/images/embed-v2/trakteer-button-red.png?v=14-05-2025"
       alt="Support Me on Trakteer">
</a>
