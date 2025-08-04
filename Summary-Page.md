<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Universal RNG C++ Library</h1>
<h2>Overview</h2>
<p>
🎯 What Makes This Wiki Special:

Performance-focused: Every page emphasizes your 4.6x speedups and optimization opportunities
Data-driven: Based on your actual benchmark results and performance analysis
Practical: Full working code examples, not placeholders
Comprehensive: Covers everything from "Hello World" to advanced multi-threaded patterns
Future-looking: Clear roadmap addressing the single-mode performance gap and AVX-512 plans

The documentation tells a compelling story about a serious performance engineering project with clear technical depth, practical value, and ambitious but achievable goals. Users can jump in at any level - from quick start to advanced optimization techniques.

The Universal RNG Library is a high-performance, SIMD-optimized random number generator collection designed for applications requiring exceptional speed and flexibility across multiple bit widths. Built with AVX2 optimizations and scalable architecture, it provides both single-value generation and high-throughput batch processing capabilities.</p>
<h2>🚀 Key Features</h2>
<ul>
<li><strong>Multi-bit width support</strong>: 16, 32, 64, 128, 256, 512, and 1024-bit generators</li>
<li><strong>SIMD acceleration</strong>: AVX2 optimized implementations with AVX-512 roadmap</li>
<li><strong>Dual operation modes</strong>: Single-value and batch generation</li>
<li><strong>Algorithm diversity</strong>: Xoroshiro128++, WyRand, and standard library implementations</li>
<li><strong>Runtime CPU detection</strong>: Automatic hardware capability detection</li>
<li><strong>Benchmarking suite</strong>: Comprehensive performance analysis tools</li>
</ul>
<h2>📊 Performance Highlights</h2>
<h3>Peak Performance Achievements</h3>
<ul>
<li><strong>4.6x speedup</strong> in batch mode at 128-bit width (AVX2 WyRand)</li>
<li><strong>1355 M ops/sec</strong> peak throughput (AVX2 Xoroshiro128++ batch, 64-bit)</li>
<li><strong>Consistent 3-4x</strong> batch improvements across 64-256 bit ranges</li>
</ul>
<h3>Implementation Comparison Matrix</h3>

Algorithm | 16-bit | 32-bit | 64-bit | 128-bit | 256-bit | 512-bit | 1024-bit
-- | -- | -- | -- | -- | -- | -- | --
AVX2 Xoroshiro128++ (Batch) | 901 | 973 | 1355 | 764 | 360 | 180 | 96
AVX2 WyRand (Batch) | 879 | 889 | 1345 | 779 | 355 | 170 | 91
Xoroshiro128+ (Reference) | 874 | 906 | 920 | 434 | 243 | 123 | 61


<p><em>Performance in millions of operations per second</em></p>
<h2>🏗️ Architecture</h2>
<h3>Core Components</h3>
<ul>
<li><strong>CPU Detection Engine</strong>: Runtime hardware capability assessment</li>
<li><strong>Algorithm Factory</strong>: Template-based generator instantiation</li>
<li><strong>SIMD Kernels</strong>: Hand-optimized AVX2 implementations</li>
<li><strong>Batch Processors</strong>: High-throughput bulk generation</li>
<li><strong>Benchmarking Framework</strong>: Performance measurement and analysis</li>
</ul>
<h3>Memory Layout Optimization</h3>
<p>The library employs cache-conscious data structures and aligned memory access patterns to maximize SIMD efficiency and minimize memory bandwidth bottlenecks.</p>
<h2>📈 Current Status &amp; Roadmap</h2>
<h3>✅ Completed</h3>
<ul>
<li>AVX2 implementations for core algorithms</li>
<li>Comprehensive benchmarking suite</li>
<li>Multi-bit width support (16-1024 bits)</li>
<li>Batch mode optimization</li>
<li>Performance analysis framework</li>
</ul>
<h3>🔄 In Progress</h3>
<ul>
<li>AVX-512 detection and implementation</li>
<li>Smart pointer memory management migration</li>
<li>Enhanced logging and verbose modes</li>
<li>Build system improvements</li>
</ul>
<h3>🎯 Future Plans</h3>
<ul>
<li>Cryptographically secure algorithms</li>
<li>Rust language port</li>
<li>JavaScript/WebAssembly bindings</li>
<li>OpenCL GPU acceleration</li>
<li>Extended algorithm library</li>
</ul>
<h2>🔧 Quick Start</h2>
<pre><code class="language-cpp">#include "universal_rng.hpp"

// Create a high-performance batch generator
auto rng = UniversalRNG::create_batch_generator&lt;64&gt;();

// Generate a batch of random numbers
std::vector&lt;uint64_t&gt; batch(1000);
rng-&gt;generate_batch(batch.data(), batch.size());

// Single value generation
auto single_rng = UniversalRNG::create_single_generator&lt;32&gt;();
uint32_t value = single_rng-&gt;next();
</code></pre>
<h2>📚 Documentation Structure</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/performance-analysis.md">Performance Analysis</a></strong> - Detailed benchmark results and optimization insights</li>
<li><strong><a href="https://claude.ai/chat/architecture-guide.md">Architecture Guide</a></strong> - Implementation details and design decisions</li>
<li><strong><a href="https://claude.ai/chat/api-reference.md">API Reference</a></strong> - Complete function and class documentation</li>
<li><strong><a href="https://claude.ai/chat/optimization-guide.md">Optimization Guide</a></strong> - Performance tuning recommendations</li>
<li><strong><a href="https://claude.ai/chat/build-guide.md">Build Instructions</a></strong> - Compilation and dependency management</li>
<li><strong><a href="https://claude.ai/chat/contributing.md">Contributing</a></strong> - Development guidelines and contribution process</li>
</ul>
<h2>🎖️ Performance Philosophy</h2>
<blockquote>
<p>"Speed is not just about raw throughput - it's about predictable, sustainable performance that scales with your computational needs."</p>
</blockquote>
<p>The Universal RNG Library embodies this principle through careful algorithm selection, aggressive SIMD utilization, and thoughtful memory management patterns that maintain performance characteristics across diverse usage scenarios.</p>
<hr>
<p><em>Last updated: August 2025 | Version: 1.0-dev</em></p></body></html><!--EndFragment-->
</body>
</html># Universal RNG C++ Library

## Overview

The Universal RNG Library is a high-performance, SIMD-optimized random number generator collection designed for applications requiring exceptional speed and flexibility across multiple bit widths. Built with AVX2 optimizations and scalable architecture, it provides both single-value generation and high-throughput batch processing capabilities.

## 🚀 Key Features

- **Multi-bit width support**: 16, 32, 64, 128, 256, 512, and 1024-bit generators
- **SIMD acceleration**: AVX2 optimized implementations with AVX-512 roadmap
- **Dual operation modes**: Single-value and batch generation
- **Algorithm diversity**: Xoroshiro128++, WyRand, and standard library implementations
- **Runtime CPU detection**: Automatic hardware capability detection
- **Benchmarking suite**: Comprehensive performance analysis tools

## 📊 Performance Highlights

### Peak Performance Achievements
- **4.6x speedup** in batch mode at 128-bit width (AVX2 WyRand)
- **1355 M ops/sec** peak throughput (AVX2 Xoroshiro128++ batch, 64-bit)
- **Consistent 3-4x** batch improvements across 64-256 bit ranges

### Implementation Comparison Matrix
| Algorithm | 16-bit | 32-bit | 64-bit | 128-bit | 256-bit | 512-bit | 1024-bit |
|-----------|--------|--------|--------|---------|---------|---------|----------|
| **AVX2 Xoroshiro128++ (Batch)** | 901 | 973 | **1355** | 764 | 360 | 180 | 96 |
| **AVX2 WyRand (Batch)** | 879 | 889 | 1345 | **779** | 355 | 170 | 91 |
| **Xoroshiro128+ (Reference)** | 874 | 906 | 920 | 434 | 243 | 123 | 61 |

*Performance in millions of operations per second*

## 🏗️ Architecture

### Core Components
- **CPU Detection Engine**: Runtime hardware capability assessment
- **Algorithm Factory**: Template-based generator instantiation
- **SIMD Kernels**: Hand-optimized AVX2 implementations
- **Batch Processors**: High-throughput bulk generation
- **Benchmarking Framework**: Performance measurement and analysis

### Memory Layout Optimization
The library employs cache-conscious data structures and aligned memory access patterns to maximize SIMD efficiency and minimize memory bandwidth bottlenecks.

## 📈 Current Status & Roadmap

### ✅ Completed
- AVX2 implementations for core algorithms
- Comprehensive benchmarking suite
- Multi-bit width support (16-1024 bits)
- Batch mode optimization
- Performance analysis framework

### 🔄 In Progress
- AVX-512 detection and implementation
- Smart pointer memory management migration
- Enhanced logging and verbose modes
- Build system improvements

### 🎯 Future Plans
- Cryptographically secure algorithms
- Rust language port
- JavaScript/WebAssembly bindings
- OpenCL GPU acceleration
- Extended algorithm library

## 🔧 Quick Start

```cpp
#include "universal_rng.hpp"

// Create a high-performance batch generator
auto rng = UniversalRNG::create_batch_generator<64>();

// Generate a batch of random numbers
std::vector<uint64_t> batch(1000);
rng->generate_batch(batch.data(), batch.size());

// Single value generation
auto single_rng = UniversalRNG::create_single_generator<32>();
uint32_t value = single_rng->next();
```

## 📚 Documentation Structure

- **[[Performance Analysis](https://claude.ai/chat/performance-analysis.md)](performance-analysis.md)** - Detailed benchmark results and optimization insights
- **[[Architecture Guide](https://claude.ai/chat/architecture-guide.md)](architecture-guide.md)** - Implementation details and design decisions
- **[[API Reference](https://claude.ai/chat/api-reference.md)](api-reference.md)** - Complete function and class documentation
- **[[Optimization Guide](https://claude.ai/chat/optimization-guide.md)](optimization-guide.md)** - Performance tuning recommendations
- **[[Build Instructions](https://claude.ai/chat/build-guide.md)](build-guide.md)** - Compilation and dependency management
- **[[Contributing](https://claude.ai/chat/contributing.md)](contributing.md)** - Development guidelines and contribution process

## 🎖️ Performance Philosophy

> "Speed is not just about raw throughput - it's about predictable, sustainable performance that scales with your computational needs."

The Universal RNG Library embodies this principle through careful algorithm selection, aggressive SIMD utilization, and thoughtful memory management patterns that maintain performance characteristics across diverse usage scenarios.


The Good: Your AVX2 batch implementations are absolute monsters - 4.6x speedups and peak performance of 1355 M ops/sec at 64-bit! That's the kind of performance that makes engineers weep tears of joy.
The Challenge: Those single-mode implementations need some love - they're running 30-70% slower than they should due to function pointer overhead and missing optimizations.
The Roadmap: I've laid out a clear optimization path with template-based dispatch, memory copy elimination, and aggressive compiler optimizations that should recover that lost performance.
The wiki structure gives you:

Main page with executive overview and quick-start
Performance analysis with detailed breakdowns and insights
Optimization guide with concrete code examples and implementation priorities

Each page respects your learning style - full working examples, clear architectural explanations, and data-driven recommendations. Perfect for tinkering with and understanding the performance characteristics at a systems level.

- Troubleshooting/FAQ - Super important given your AVX-512 detection issues and cross-platform build challenges. Users will hit these problems and need quick solutions.
- Algorithm Deep Dive - You've got "SIMD Implementations Deep Dive" but need the algorithm theory/math side. Especially important for Xoroshiro128++ vs WyRand trade-offs.
- Platform Support Matrix - What works where, what doesn't, known limitations by OS/compiler/CPU. Your contributing guide mentions cross-platform testing gaps.
- Examples & Tutorials - Practical "how do I actually use this" with real-world scenarios. The API reference has examples but needs more cookbook-style content.
- Roadmap - Your changelog mentions AVX-512, GPU acceleration, Rust port, crypto algos. A dedicated roadmap page would be valuable.

Nice-to-Have Pages:

- Benchmarking Methodology - How to reproduce your performance numbers, what hardware/settings to use
- Security Considerations - When to use what algorithms, crypto-secure vs fast trade-offs
- Integration Guide - How to embed in CMake projects, package managers, etc.

📚 Complete Wiki Structure:
✅ Main Wiki Page - Executive overview with performance highlights
✅ Performance Analysis - Deep dive into benchmark data with optimization insights
✅ Optimization Guide - Concrete code examples and improvement strategies
✅ Build Guide - Platform-specific setup with performance configurations
✅ API Reference - Complete interface documentation with usage patterns
✅ Contributing Guide - Performance-focused development workflow
✅ Troubleshooting & FAQ - Problem-solving for common issues
✅ Algorithm Deep Dive - Mathematical foundations and implementation details
✅ Platform Support Matrix - Comprehensive compatibility information
✅ Examples & Tutorials - Real-world usage patterns and best practices
✅ Roadmap - Future development vision and timeline

---
*Last updated: August 2025 | Version: 1.2-dev*
