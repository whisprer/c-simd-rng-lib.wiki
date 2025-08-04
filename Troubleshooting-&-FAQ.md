# Troubleshooting & FAQ - Universal RNG Library

## 🔧 Quick Diagnostics

### Performance Issues Checklist
```bash
# 1. Verify SIMD detection
./rng_selftest --simd-check

# 2. Check if AVX2 is actually being used
./rng_benchmark --show-implementation

# 3. Compare against reference performance
./rng_benchmark --reference-comparison --algorithm=Xoroshiro128Plus
```

### Build Issues Checklist
```bash
# 1. Verify compiler supports C++17
g++ --version  # Should be 7+ for GCC
clang --version  # Should be 5+ for Clang

# 2. Check CMake version
cmake --version  # Should be 3.14+

# 3. Verify CPU features
cat /proc/cpuinfo | grep flags | grep avx2  # Linux
sysctl -a | grep cpu.features  # macOS
```

## 🚨 Common Build Problems

### Problem: CMake fails to detect AVX2
```
Error: AVX2 support not detected but CPU supports it
```

**Symptoms:**
- Build completes but only scalar implementations available
- Performance significantly below expectations
- `rng_selftest --simd-check` shows "AVX2: Not Available"

**Solutions:**

#### Solution 1: Force AVX2 Detection
```bash
# Override automatic detection
cmake -S . -B build -DENABLE_AVX2=ON -DFORCE_AVX2=ON
```

#### Solution 2: Compiler-Specific Flags
```bash
# GCC/Clang
cmake -S . -B build -DCMAKE_CXX_FLAGS="-mavx2 -mfma"

# MSVC
cmake -S . -B build -DCMAKE_CXX_FLAGS="/arch:AVX2"
```

#### Solution 3: Check Compiler Target Architecture
```bash
# Ensure 64-bit target
cmake -S . -B build -DCMAKE_SYSTEM_PROCESSOR=x86_64
```

### Problem: AVX-512 Build Failures
```
Error: AVX-512 detection conflicts in build system
```

**Current Status:** AVX-512 is deliberately disabled due to build system issues.

**Workaround:**
```bash
# Explicitly disable AVX-512 for now
cmake -S . -B build -DENABLE_AVX512=OFF
```

**Tracking:** This is a known issue. AVX-512 support is planned for future releases.

### Problem: Linking Errors with Shared Libraries
```
Error: undefined reference to SIMD functions
```

**Symptoms:**
- Static builds work fine
- Shared library (.dll/.so) builds fail to link
- Missing symbols related to AVX2 implementations

**Solutions:**

#### Solution 1: Use Static Linking
```bash
# Build static library instead
cmake -S . -B build -DBUILD_SHARED_LIBS=OFF
```

#### Solution 2: Fix Symbol Export (Windows)
```cpp
// Ensure proper DLL export decoration
#ifdef _WIN32
    #define URNG_API __declspec(dllexport)
#else
    #define URNG_API __attribute__((visibility("default")))
#endif
```

#### Solution 3: Check Linker Flags
```bash
# Ensure proper linking
cmake -S . -B build -DCMAKE_SHARED_LINKER_FLAGS="-Wl,--no-undefined"
```

### Problem: Cross-Platform Build Differences
```
Error: Build works on Linux but fails on Windows/macOS
```

**Common Issues:**

#### Windows MSVC vs MinGW Differences
```bash
# MSVC approach
cmake -G "Visual Studio 16 2019" -A x64

# MinGW approach  
cmake -G "MinGW Makefiles" -DCMAKE_CXX_COMPILER=g++
```

#### macOS Architecture Issues
```bash
# Intel Macs
cmake -DCMAKE_OSX_ARCHITECTURES=x86_64

# Apple Silicon (limited AVX2 support)
cmake -DCMAKE_OSX_ARCHITECTURES=arm64 -DENABLE_AVX2=OFF -DENABLE_NEON=ON
```

## ⚡ Performance Issues

### Problem: Single-Mode Performance Below Expectations
```
Expected: 800+ M ops/sec
Actual: 200-300 M ops/sec
```

**Root Cause:** Known issue with AVX2 single-mode implementations underperforming.

**Current Status:** 30-70% performance penalty vs reference implementations.

**Workarounds:**

#### Use Reference Implementation for Single Values
```cpp
// For single-value generation, use standard library temporarily
std::mt19937_64 fast_single{seed};  // Better single performance
auto batch_rng = UniversalRNG::create_batch_generator<64>();  // Use our batch mode
```

#### Batch Small Amounts
```cpp
// Generate small batches instead of single values
constexpr size_t MINI_BATCH = 16;
std::array<uint64_t, MINI_BATCH> buffer;

auto rng = UniversalRNG::create_batch_generator<64>();
size_t index = MINI_BATCH;  // Force refill

uint64_t get_next() {
    if (index >= MINI_BATCH) {
        rng.generate_batch(buffer.data(), MINI_BATCH);
        index = 0;
    }
    return buffer[index++];
}
```

### Problem: Batch Mode Not Achieving Theoretical Speedup
```
Expected: 4x speedup
Actual: 1.5-2x speedup
```

**Diagnostic Steps:**

#### Check Memory Alignment
```cpp
// Verify destination buffer alignment
void* ptr = buffer.data();
bool is_aligned = (reinterpret_cast<uintptr_t>(ptr) % 32) == 0;
std::cout << "Buffer aligned: " << is_aligned << std::endl;
```

#### Use Aligned Allocation
```cpp
// Force proper alignment
alignas(32) uint64_t aligned_buffer[1000];
rng.generate_batch(aligned_buffer, 1000);

// Or use aligned allocator
std::vector<uint64_t, boost::alignment::aligned_allocator<uint64_t, 32>> vec(1000);
```

#### Check Batch Size
```cpp
// Use optimal batch sizes
auto rng = UniversalRNG::create_batch_generator<64>();
size_t optimal_size = rng.optimal_batch_size();
std::cout << "Optimal batch size: " << optimal_size << std::endl;
```

### Problem: Performance Varies Drastically Between Runs
```
Run 1: 1200 M ops/sec
Run 2: 400 M ops/sec  
Run 3: 1100 M ops/sec
```

**Causes and Solutions:**

#### CPU Frequency Scaling
```bash
# Linux: Disable CPU scaling
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Check current frequency
cat /proc/cpuinfo | grep MHz
```

#### Thermal Throttling
```bash
# Monitor CPU temperature during benchmarks
sensors  # Linux
sudo powermetrics --sample-rate 1000 --sample-count 5  # macOS
```

#### System Load
```bash
# Run benchmarks on idle system
htop  # Check for other processes
systemctl stop unnecessary-services  # Linux

# Use process priority
nice -n -10 ./rng_benchmark
```

## 🖥️ Platform-Specific Issues

### Windows Specific Problems

#### Visual Studio Linker Issues
```
Error: LNK2019 unresolved external symbol
```

**Solution:**
```cmake
# Ensure proper MSVC linking
if(MSVC)
    set_target_properties(universal_rng PROPERTIES
        WINDOWS_EXPORT_ALL_SYMBOLS ON
    )
endif()
```

#### MinGW64 Path Issues
```bash
# Ensure MinGW64 is in PATH
export PATH="/mingw64/bin:$PATH"

# Use specific MinGW toolchain
cmake -G "MinGW Makefiles" -DCMAKE_MAKE_PROGRAM=mingw32-make
```

### Linux Specific Problems

#### GCC Version Compatibility
```bash
# Check if GCC supports required features
g++ -Q --help=target | grep avx2

# Use specific GCC version
cmake -DCMAKE_CXX_COMPILER=g++-11
```

#### Missing Development Packages
```bash
# Ubuntu/Debian
sudo apt install build-essential libc6-dev

# CentOS/RHEL/Fedora
sudo dnf groupinstall "Development Tools"
```

### macOS Specific Problems

#### Xcode Command Line Tools
```bash
# Install if missing
xcode-select --install

# Verify installation
xcode-select -p
```

#### Apple Silicon Limitations
```
Note: AVX2 not available on Apple Silicon
Use NEON implementations instead
```

```bash
# Apple Silicon build
cmake -DENABLE_AVX2=OFF -DENABLE_NEON=ON -DCMAKE_OSX_ARCHITECTURES=arm64
```

## 🔍 Runtime Issues

### Problem: Illegal Instruction Crashes
```
Signal: SIGILL (Illegal instruction)
```

**Cause:** Using SIMD instructions on CPU that doesn't support them.

**Diagnostic:**
```bash
# Check actual CPU capabilities
lscpu | grep Flags  # Linux
sysctl machdep.cpu.features  # macOS

# Run CPU detection test
./rng_selftest --cpu-info
```

**Solutions:**

#### Force Scalar Mode
```bash
# Build without SIMD
cmake -DFORCE_SCALAR=ON
```

#### Runtime Detection Fix
```cpp
// Check before using SIMD
if (UniversalRNG::CPU::has_avx2()) {
    auto rng = create_avx2_generator();
} else {
    auto rng = create_scalar_generator();
}
```

### Problem: Memory Access Violations
```
Signal: SIGSEGV (Segmentation fault)
```

**Common Causes:**

#### Unaligned Memory Access
```cpp
// BAD: Unaligned buffer
uint64_t* buffer = new uint64_t[1000];  // Might not be 32-byte aligned

// GOOD: Properly aligned buffer  
uint64_t* buffer = aligned_alloc(1000 * sizeof(uint64_t), 32);
```

#### Buffer Overflow
```cpp
// Check buffer size
void generate_safe(uint64_t* dest, size_t count) {
    assert(dest != nullptr);
    assert(count > 0);
    // Ensure dest has space for count * sizeof(uint64_t) bytes
}
```

## 📊 Performance Debugging

### Diagnosing Slow Performance

#### Profile with perf (Linux)
```bash
# Profile the benchmark
perf record ./rng_benchmark --algorithm=Xoroshiro128Plus
perf report

# Look for:
# - High instruction cache misses
# - Branch mispredictions  
# - Memory stalls
```

#### Check Assembly Output
```bash
# Generate assembly to verify SIMD usage
g++ -S -O3 -mavx2 rng_implementation.cpp
grep "vmov\|vadd\|vxor" rng_implementation.s  # Should see AVX2 instructions
```

#### Memory Usage Analysis
```bash
# Check for memory leaks
valgrind --tool=memcheck ./rng_benchmark

# Profile memory usage
valgrind --tool=massif ./rng_benchmark
```

### Compiler Optimization Issues

#### Verify Optimization Flags
```bash
# Check actual compiler flags used
make VERBOSE=1 2>&1 | grep "c++"

# Should see: -O3 -mavx2 -march=native (or similar)
```

#### Profile-Guided Optimization
```bash
# Generate profile
cmake -DENABLE_PGO=ON -DPGO_STAGE=GENERATE
./rng_benchmark  # Generate profile data

# Use profile for optimization
cmake -DPGO_STAGE=USE
make  # Build with PGO
```

## 🎯 FAQ - Frequently Asked Questions

### Q: Why is single-value generation slower than reference implementations?
**A:** This is a known limitation. Current AVX2 single-mode implementations have 30-70% overhead due to function pointer dispatch. Use batch mode for optimal performance, or reference implementations for single values until this is optimized.

### Q: Which algorithm should I use for maximum performance?
**A:** For batch generation: **Xoroshiro128++** with AVX2. For single values: **Standard Xoroshiro128+** until single-mode optimization is complete. See Performance Analysis page for detailed comparisons.

### Q: Can I use this library in commercial projects?
**A:** Yes! The library uses a hybrid CC0/MIT license, making it freely available for any purpose, including commercial use.

### Q: What's the minimum CPU requirement for SIMD acceleration?
**A:** AVX2 support requires Intel Haswell (2013+) or AMD Excavator (2015+). Older CPUs will automatically fall back to scalar implementations.

### Q: How do I verify I'm getting SIMD acceleration?
```cpp
auto rng = UniversalRNG::create_batch_generator<64>();
std::cout << "Implementation: " << rng.simd_implementation() << std::endl;
// Should show "AVX2" if properly accelerated
```

### Q: Why doesn't AVX-512 work?
**A:** AVX-512 support is temporarily disabled due to build system conflicts. It's planned for future releases. Current AVX2 implementations provide excellent performance.

### Q: Can I use this on embedded systems?
**A:** Yes, but disable SIMD for most embedded targets:
```bash
cmake -DFORCE_SCALAR=ON -DCMAKE_BUILD_TYPE=MinSizeRel
```

### Q: How do I integrate this into my CMake project?
```cmake
# Add as subdirectory
add_subdirectory(universal-rng)
target_link_libraries(my_project universal_rng)

# Or use find_package after installation
find_package(UniversalRNG REQUIRED)
target_link_libraries(my_project UniversalRNG::universal_rng)
```

### Q: What if I need cryptographically secure random numbers?
**A:** Current algorithms (Xoroshiro128++, WyRand) are **not** cryptographically secure. Use system random sources (`/dev/urandom`, `CryptGenRandom`) for security purposes. Crypto-secure algorithms are planned for future releases.

## 🆘 Getting Help

### Before Reporting Issues
1. **Check this troubleshooting guide** for known solutions
2. **Run diagnostics** using the quick checklist above  
3. **Search existing issues** in the GitHub repository
4. **Provide complete information** when creating new issues

### Information to Include in Bug Reports
```
- OS and version
- Compiler and version  
- CPU model and features
- CMake version
- Build command used
- Complete error message
- Output of ./rng_selftest --cpu-info
```

### Performance Issue Reports
```
- Hardware specifications
- Build configuration (Release/Debug)
- Benchmark results showing the problem
- Expected vs actual performance
- Output of ./rng_benchmark --show-implementation
```

---
*Most issues can be resolved with proper build configuration and SIMD detection. When in doubt, start with the diagnostic checklist!*