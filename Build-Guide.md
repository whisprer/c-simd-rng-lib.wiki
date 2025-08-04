# Build Guide - Universal RNG Library

## 🚀 Quick Start

Get the Universal RNG Library running in under 5 minutes with optimal performance settings for your platform.

### Prerequisites Checklist
- **C++17** compatible compiler (GCC 7+, Clang 5+, MSVC 2019+)
- **CMake 3.14+** for build system management
- **Git** for repository access
- Platform-specific SIMD support (AVX2 recommended)

### One-Command Build
```bash
git clone [repository-url] && cd universal-rng
mkdir build && cd build
cmake -S .. -B . -DCMAKE_BUILD_TYPE=Release -DENABLE_AVX2=ON
cmake --build . --config Release -j$(nproc)
./rng_benchmark  # Verify installation
```

## 🏗️ Platform-Specific Setup

### Windows Development

#### Visual Studio 2019/2022 (Recommended)
```powershell
# Install dependencies via vcpkg (optional)
vcpkg install gtest benchmark

# Configure with MSVC
cmake -S . -B build -G "Visual Studio 16 2019" -A x64
cmake --build build --config Release

# Run tests
.\build\Release\rng_selftest.exe
```

**MSVC Optimization Flags:**
```cmake
# CMakeLists.txt additions for maximum performance
if(MSVC)
    target_compile_options(universal_rng PRIVATE
        /arch:AVX2      # Enable AVX2 instructions
        /O2             # Maximum optimization
        /Ob2            # Aggressive inlining
        /DNDEBUG        # Disable assertions
    )
endif()
```

#### MinGW64/MSYS2 (Alternative)
```bash
# Install MinGW64 toolchain
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-cmake

# Build with GCC-style flags
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build -j8
```

### Linux Development

#### Ubuntu/Debian
```bash
# Install dependencies
sudo apt update
sudo apt install build-essential cmake ninja-build

# Optional: Install performance analysis tools
sudo apt install perf linux-tools-generic

# Build with maximum optimization
cmake -S . -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_CXX_FLAGS="-march=native -O3 -funroll-loops"
ninja -C build
```

#### CentOS/RHEL/Fedora
```bash
# Install development tools
sudo dnf groupinstall "Development Tools"
sudo dnf install cmake ninja-build

# Build process identical to Ubuntu
```

### macOS Development

#### Xcode Command Line Tools
```bash
# Install Xcode tools
xcode-select --install

# Install Homebrew dependencies
brew install cmake ninja

# Build (AVX2 support varies by Mac model)
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
```

## ⚙️ Build Configuration Options

### CMake Configuration Variables

#### SIMD Acceleration Control
```cmake
# Enable specific SIMD instruction sets
-DENABLE_AVX2=ON          # AVX2 support (default: auto-detect)
-DENABLE_AVX512=OFF       # AVX-512 support (experimental)
-DENABLE_NEON=ON          # ARM NEON support (ARM platforms)
-DFORCE_SCALAR=OFF        # Disable all SIMD (debugging)
```

#### Performance Tuning
```cmake
# Build type optimization
-DCMAKE_BUILD_TYPE=Release        # Maximum optimization
-DCMAKE_BUILD_TYPE=RelWithDebInfo # Optimized + debug symbols
-DCMAKE_BUILD_TYPE=Debug          # Development/debugging

# Advanced performance flags
-DENABLE_LTO=ON                   # Link-time optimization
-DENABLE_PGO=ON                   # Profile-guided optimization
-DBENCHMARK_MODE=ON               # Benchmark-specific optimizations
```

#### Feature Toggles
```cmake
# Library components
-DBUILD_SHARED_LIBS=ON            # Build as shared library (.dll/.so)
-DBUILD_TESTING=ON                # Include unit tests
-DBUILD_BENCHMARKS=ON             # Include performance benchmarks
-DBUILD_C_API=ON                  # C language bindings
-DBUILD_GPU_SUPPORT=OFF           # OpenCL GPU acceleration (experimental)
```

### Compiler-Specific Optimizations

#### GCC Optimization (Linux/MinGW)
```cmake
set(CMAKE_CXX_FLAGS_RELEASE 
    "-O3 -march=native -mtune=native -funroll-loops -ffast-math -flto -DNDEBUG")
```

#### Clang Optimization
```cmake
set(CMAKE_CXX_FLAGS_RELEASE 
    "-O3 -march=native -mtune=native -funroll-loops -ffast-math -flto -DNDEBUG")
```

#### MSVC Optimization
```cmake
set(CMAKE_CXX_FLAGS_RELEASE 
    "/O2 /Ob2 /arch:AVX2 /DNDEBUG /GL")
set(CMAKE_EXE_LINKER_FLAGS_RELEASE "/LTCG")
```

## 🎯 Performance-Optimized Build Recipes

### Maximum Performance Build
```bash
# For production use - maximum speed, minimal size
cmake -S . -B build-performance \
    -DCMAKE_BUILD_TYPE=Release \
    -DENABLE_AVX2=ON \
    -DENABLE_LTO=ON \
    -DBUILD_SHARED_LIBS=OFF \
    -DCMAKE_CXX_FLAGS="-O3 -march=native -DNDEBUG -funroll-loops" \
    -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=ON

cmake --build build-performance -j$(nproc)
```

### Development Build
```bash
# For development - fast compilation, good debugging
cmake -S . -B build-dev \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DBUILD_TESTING=ON \
    -DBUILD_BENCHMARKS=ON \
    -DCMAKE_EXPORT_COMPILE_COMMANDS=ON  # For IDE integration

cmake --build build-dev -j$(nproc)
```

### Benchmark/Profiling Build
```bash
# For performance analysis and optimization work
cmake -S . -B build-profile \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DBENCHMARK_MODE=ON \
    -DENABLE_PROFILING=ON \
    -DCMAKE_CXX_FLAGS="-O2 -g -fno-omit-frame-pointer"

cmake --build build-profile -j$(nproc)
```

## 🔧 Troubleshooting Build Issues

### Common Problems and Solutions

#### AVX2 Detection Failures
**Problem:** CMake fails to detect AVX2 support
```bash
# Check CPU capabilities
cat /proc/cpuinfo | grep avx2    # Linux
sysctl machdep.cpu.features      # macOS

# Force AVX2 if supported but not detected
cmake -DENABLE_AVX2=ON -DFORCE_AVX2=ON
```

#### Compiler Version Issues
**Problem:** C++17 features not available
```bash
# Check compiler version
gcc --version
clang --version

# Specify modern compiler explicitly
cmake -DCMAKE_CXX_COMPILER=g++-9
```

#### SIMD Instruction Errors
**Problem:** Illegal instruction crashes at runtime
```bash
# Verify CPU support matches build flags
./rng_selftest --simd-test

# Build with runtime detection instead of compile-time
cmake -DRUNTIME_SIMD_DETECTION=ON
```

#### Link-Time Optimization Failures
**Problem:** LTO causes build failures or crashes
```bash
# Disable LTO for debugging
cmake -DENABLE_LTO=OFF

# Alternative: Use partial LTO
cmake -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF
```

### Build System Debugging

#### Verbose Build Output
```bash
# See exact compiler commands
cmake --build build --verbose

# Or with make
make VERBOSE=1

# Or with ninja
ninja -v
```

#### CMake Configuration Debugging
```bash
# See all CMake variables
cmake -S . -B build -LH

# Check feature detection results
cmake -S . -B build --debug-find
```

## 📊 Build Validation

### Performance Verification
```bash
# Run comprehensive benchmark suite
./rng_benchmark --benchmark_filter=".*" --benchmark_format=console

# Quick performance check
./rng_benchmark --benchmark_filter="AVX2.*64bit" --benchmark_min_time=1

# Compare against reference implementation
./rng_benchmark --reference_comparison=true
```

### Correctness Testing
```bash
# Run all unit tests
./rng_selftest

# Run statistical quality tests (if available)
./rng_statistical_test --algorithm=all --samples=1000000

# Cross-platform compatibility test
./rng_platform_test
```

### Installation Verification
```bash
# Install library
cmake --install build --prefix=/usr/local

# Test installed library
pkg-config --cflags --libs universal-rng
```

## 🎛️ Advanced Build Configurations

### Cross-Compilation Setup

#### ARM64 Cross-Compilation (Linux)
```bash
# Install cross-compiler
sudo apt install gcc-aarch64-linux-gnu

# Configure for ARM64
cmake -S . -B build-arm64 \
    -DCMAKE_SYSTEM_NAME=Linux \
    -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
    -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc \
    -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
    -DENABLE_NEON=ON
```

#### Windows Cross-Compilation (from Linux)
```bash
# Install MinGW cross-compiler
sudo apt install mingw-w64

# Configure for Windows
cmake -S . -B build-windows \
    -DCMAKE_SYSTEM_NAME=Windows \
    -DCMAKE_C_COMPILER=x86_64-w64-mingw32-gcc \
    -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++
```

### Custom Toolchain Integration

#### Intel Compiler Integration
```bash
# Use Intel C++ Compiler (if available)
cmake -S . -B build-intel \
    -DCMAKE_CXX_COMPILER=icpc \
    -DCMAKE_CXX_FLAGS="-O3 -xHost -ipo"
```

## 📋 Build Checklist

Before considering your build complete:

- [ ] **Compilation successful** with zero warnings
- [ ] **All tests pass** (`./rng_selftest`)
- [ ] **Benchmark runs** and shows expected performance ratios
- [ ] **SIMD detection** reports correct CPU capabilities
- [ ] **Installation works** (if building for deployment)
- [ ] **Performance meets targets** (see Performance Analysis wiki)

---

## 📚 Next Steps

After successful build:
1. **Run benchmarks** to verify your performance expectations
2. **Explore the API** with the provided examples
3. **Integrate into your project** using the installation
4. **Report performance results** to help improve the library

---
*Build guide optimized for maximum performance across all supported platforms | Updated: August 2025*