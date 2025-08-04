# API Reference - Universal RNG Library

## 🎯 Core Philosophy

The Universal RNG API is designed around **zero-overhead abstractions** and **compile-time optimization**. Every interface choice prioritizes performance while maintaining type safety and ease of use.

## 📚 API Overview

### Header Structure
```cpp
#include <universal_rng/core.hpp>        // Core generator interfaces
#include <universal_rng/algorithms.hpp>  // Algorithm implementations
#include <universal_rng/simd.hpp>        // SIMD acceleration
#include <universal_rng/batch.hpp>       // Batch generation
#include <universal_rng/c_api.h>         // C language bindings
```

### Namespace Organization
```cpp
namespace UniversalRNG {
    // Core generator types
    template<typename T, Algorithm A> class Generator;
    template<typename T, Algorithm A> class BatchGenerator;
    
    // Factory functions
    template<size_t BitWidth> auto create_generator(Algorithm algo);
    template<size_t BitWidth> auto create_batch_generator(Algorithm algo);
    
    // Utility functions
    namespace CPU { /* CPU detection utilities */ }
    namespace Benchmark { /* Performance measurement */ }
}
```

## 🏗️ Core Generator Interface

### Single-Value Generator

#### Template Declaration
```cpp
template<typename ValueType, Algorithm Algo>
class Generator {
public:
    using value_type = ValueType;
    static constexpr Algorithm algorithm = Algo;
    
    // Construction
    explicit Generator(uint64_t seed = default_seed());
    Generator(std::initializer_list<uint64_t> seeds);
    
    // Generation
    [[nodiscard]] value_type next() noexcept;
    [[nodiscard]] value_type operator()() noexcept;
    
    // State management
    void seed(uint64_t seed) noexcept;
    void jump() noexcept;              // Skip ahead in sequence
    void long_jump() noexcept;         // Skip far ahead
    
    // Introspection
    static constexpr std::string_view name() noexcept;
    static constexpr size_t state_size() noexcept;
    [[nodiscard]] std::string implementation_info() const noexcept;
};
```

#### Usage Example
```cpp
// Create 64-bit Xoroshiro128++ generator
auto rng = UniversalRNG::Generator<uint64_t, Algorithm::Xoroshiro128Plus>{12345};

// Generate single values
uint64_t value1 = rng.next();
uint64_t value2 = rng();

// Seed management
rng.seed(987654321);
rng.jump();  // Equivalent to 2^64 calls to next()
```

### Batch Generator Interface

#### Template Declaration
```cpp
template<typename ValueType, Algorithm Algo>
class BatchGenerator {
public:
    using value_type = ValueType;
    static constexpr Algorithm algorithm = Algo;
    
    // Construction
    explicit BatchGenerator(uint64_t seed = default_seed());
    
    // Batch generation (primary interface)
    void generate_batch(value_type* dest, size_t count) noexcept;
    void generate_batch(std::span<value_type> dest) noexcept;
    
    // Container-based generation
    template<typename Container>
    void fill(Container& container) noexcept;
    
    template<size_t N>
    std::array<value_type, N> generate_array() noexcept;
    
    // Performance introspection
    [[nodiscard]] size_t optimal_batch_size() const noexcept;
    [[nodiscard]] double theoretical_speedup() const noexcept;
    [[nodiscard]] std::string simd_implementation() const noexcept;
};
```

#### Usage Example
```cpp
// Create AVX2-optimized batch generator
auto batch_rng = UniversalRNG::BatchGenerator<uint64_t, Algorithm::Xoroshiro128Plus>{42};

// Generate large batches efficiently
std::vector<uint64_t> random_data(1000000);
batch_rng.generate_batch(random_data.data(), random_data.size());

// Or use container interface
batch_rng.fill(random_data);

// Check performance characteristics
std::cout << "SIMD: " << batch_rng.simd_implementation() << std::endl;
std::cout << "Speedup: " << batch_rng.theoretical_speedup() << "x" << std::endl;
```

## 🎛️ Factory Functions

### Generator Creation

#### Type-Deduced Factory
```cpp
// Automatic type deduction based on bit width
template<size_t BitWidth>
auto create_generator(Algorithm algo = Algorithm::Xoroshiro128Plus, 
                     uint64_t seed = default_seed()) {
    if constexpr (BitWidth <= 32) {
        return Generator<uint32_t, algo>{seed};
    } else if constexpr (BitWidth <= 64) {
        return Generator<uint64_t, algo>{seed};
    } else {
        return Generator<BigInt<BitWidth>, algo>{seed};
    }
}

// Usage
auto rng32 = UniversalRNG::create_generator<32>();
auto rng64 = UniversalRNG::create_generator<64>(Algorithm::WyRand, 12345);
auto rng256 = UniversalRNG::create_generator<256>();
```

#### Batch Generator Factory
```cpp
template<size_t BitWidth>
auto create_batch_generator(Algorithm algo = Algorithm::Xoroshiro128Plus,
                           uint64_t seed = default_seed()) {
    // Returns optimal batch generator for the platform
    // Automatically selects best SIMD implementation
}

// Usage - automatically gets AVX2 optimization if available
auto batch_rng = UniversalRNG::create_batch_generator<64>();
```

### Runtime Algorithm Selection
```cpp
// For dynamic algorithm choice (slight performance overhead)
class DynamicGenerator {
public:
    explicit DynamicGenerator(Algorithm algo, uint64_t seed = default_seed());
    
    uint64_t next() noexcept;
    void switch_algorithm(Algorithm new_algo, uint64_t seed = default_seed());
    
    Algorithm current_algorithm() const noexcept;
    std::string performance_profile() const noexcept;
};
```

## 🧮 Algorithm Enumeration

### Supported Algorithms
```cpp
enum class Algorithm : uint8_t {
    // High-performance general purpose
    Xoroshiro128Plus,    // Default: excellent speed/quality balance
    Xoroshiro128PlusPlus, // Slightly better quality than Plus
    
    // Ultra-fast algorithms
    WyRand,              // Extremely fast, good quality
    SplitMix64,          // Fast initialization, good for seeding
    
    // Standard library compatibility
    Mt19937_64,          // Mersenne Twister (compatibility)
    LinearCongruential,  // Simple LCG (testing only)
    
    // Cryptographically secure (future)
    ChaCha20,            // Planned: crypto-secure PRNG
    AES_CTR              // Planned: AES-based secure PRNG
};

// Algorithm properties
constexpr std::string_view algorithm_name(Algorithm algo) noexcept;
constexpr uint64_t algorithm_period(Algorithm algo) noexcept;
constexpr bool is_cryptographically_secure(Algorithm algo) noexcept;
```

## 🎯 Bit Width Support

### Fixed-Width Types
```cpp
// Native integer types (highest performance)
using Generator32 = Generator<uint32_t, Algorithm::Xoroshiro128Plus>;
using Generator64 = Generator<uint64_t, Algorithm::Xoroshiro128Plus>;

// Extended precision (software implementation)
template<size_t Bits>
using GeneratorBig = Generator<BigInt<Bits>, Algorithm::Xoroshiro128Plus>;

// Convenience aliases
using Generator128 = GeneratorBig<128>;
using Generator256 = GeneratorBig<256>;
using Generator512 = GeneratorBig<512>;
using Generator1024 = GeneratorBig<1024>;
```

### BigInt Interface
```cpp
template<size_t Bits>
class BigInt {
public:
    static constexpr size_t bit_width = Bits;
    static constexpr size_t word_count = (Bits + 63) / 64;
    
    // Construction
    BigInt() = default;
    BigInt(uint64_t value) noexcept;
    BigInt(std::initializer_list<uint64_t> words) noexcept;
    
    // Arithmetic operations
    BigInt operator+(const BigInt& other) const noexcept;
    BigInt operator^(const BigInt& other) const noexcept;
    BigInt operator<<(size_t shift) const noexcept;
    BigInt operator>>(size_t shift) const noexcept;
    
    // Conversion
    uint64_t to_uint64() const noexcept;  // Truncates to 64 bits
    std::string to_hex() const;
    std::array<uint64_t, word_count> to_words() const noexcept;
};
```

## 🖥️ CPU Detection API

### Feature Detection
```cpp
namespace UniversalRNG::CPU {
    // SIMD capability detection
    bool has_avx2() noexcept;
    bool has_avx512f() noexcept;
    bool has_avx512vl() noexcept;
    bool has_neon() noexcept;     // ARM platforms
    
    // CPU information
    std::string cpu_brand() noexcept;
    size_t l1_cache_size() noexcept;
    size_t l2_cache_size() noexcept;
    size_t l3_cache_size() noexcept;
    
    // Performance recommendations
    Algorithm recommended_algorithm() noexcept;
    size_t optimal_batch_size() noexcept;
    
    struct CPUInfo {
        bool avx2_support;
        bool avx512_support;
        bool neon_support;
        size_t cache_line_size;
        size_t recommended_batch_size;
        Algorithm recommended_algorithm;
    };
    
    CPUInfo detect_capabilities() noexcept;
}
```

## 📊 Benchmarking API

### Performance Measurement
```cpp
namespace UniversalRNG::Benchmark {
    // Single measurement
    struct PerformanceResult {
        double operations_per_second;
        double operations_per_nanosecond;
        double speedup_vs_scalar;
        size_t iterations_run;
        std::chrono::nanoseconds total_time;
    };
    
    // Benchmark single generator
    template<typename Generator>
    PerformanceResult measure_performance(
        Generator& gen,
        size_t iterations = 1000000,
        std::chrono::milliseconds min_time = std::chrono::milliseconds{100}
    );
    
    // Benchmark batch generator
    template<typename BatchGenerator>
    PerformanceResult measure_batch_performance(
        BatchGenerator& gen,
        size_t batch_size = 10000,
        size_t iterations = 1000
    );
    
    // Comprehensive algorithm comparison
    struct ComparisonResult {
        std::map<Algorithm, PerformanceResult> single_mode;
        std::map<Algorithm, PerformanceResult> batch_mode;
        Algorithm fastest_single;
        Algorithm fastest_batch;
    };
    
    template<size_t BitWidth>
    ComparisonResult compare_all_algorithms();
}
```

## 🔧 C API Bindings

### Opaque Handle Interface
```c
// C API Header: universal_rng_c.h
#include <stdint.h>
#include <stddef.h>

#ifdef __cplusplus
extern "C" {
#endif

// Opaque handle types
typedef struct URng_Generator* URng_Generator_t;
typedef struct URng_BatchGenerator* URng_BatchGenerator_t;

// Algorithm enumeration (matches C++ enum)
typedef enum {
    URNG_XOROSHIRO128_PLUS = 0,
    URNG_XOROSHIRO128_PLUS_PLUS = 1,
    URNG_WYRAND = 2,
    URNG_MT19937_64 = 3
} URng_Algorithm;

// Error handling
typedef enum {
    URNG_SUCCESS = 0,
    URNG_ERROR_INVALID_ALGORITHM = -1,
    URNG_ERROR_NULL_POINTER = -2,
    URNG_ERROR_ALLOCATION_FAILED = -3
} URng_Result;

// Single generator API
URng_Result urng_create_generator(URng_Generator_t* generator,
                                 URng_Algorithm algorithm,
                                 uint64_t seed);
URng_Result urng_destroy_generator(URng_Generator_t generator);
URng_Result urng_next_uint64(URng_Generator_t generator, uint64_t* result);
URng_Result urng_seed(URng_Generator_t generator, uint64_t seed);

// Batch generator API
URng_Result urng_create_batch_generator(URng_BatchGenerator_t* generator,
                                       URng_Algorithm algorithm,
                                       uint64_t seed);
URng_Result urng_destroy_batch_generator(URng_BatchGenerator_t generator);
URng_Result urng_generate_batch(URng_BatchGenerator_t generator,
                               uint64_t* dest,
                               size_t count);

// Utility functions
const char* urng_algorithm_name(URng_Algorithm algorithm);
const char* urng_error_string(URng_Result result);

#ifdef __cplusplus
}
#endif
```

### C Usage Example
```c
#include "universal_rng_c.h"
#include <stdio.h>
#include <stdlib.h>

int main() {
    URng_Generator_t rng;
    URng_Result result;
    
    // Create generator
    result = urng_create_generator(&rng, URNG_XOROSHIRO128_PLUS, 12345);
    if (result != URNG_SUCCESS) {
        fprintf(stderr, "Failed to create generator: %s\n", 
                urng_error_string(result));
        return 1;
    }
    
    // Generate random numbers
    for (int i = 0; i < 10; ++i) {
        uint64_t value;
        result = urng_next_uint64(rng, &value);
        if (result == URNG_SUCCESS) {
            printf("Random value %d: %lu\n", i, value);
        }
    }
    
    // Cleanup
    urng_destroy_generator(rng);
    return 0;
}
```

## 🎯 Performance Optimization Guidelines

### Optimal Usage Patterns

#### For Maximum Single-Value Performance
```cpp
// Use stack-allocated generator with compile-time algorithm selection
auto rng = UniversalRNG::Generator<uint64_t, Algorithm::Xoroshiro128Plus>{seed};

// Prefer member operator() for slightly better optimization
uint64_t value = rng();  // Slightly faster than rng.next()

// Keep generator in scope to avoid construction overhead
for (size_t i = 0; i < many_iterations; ++i) {
    process(rng());
}
```

#### For Maximum Batch Performance
```cpp
// Use batch generator for bulk operations
auto batch_rng = UniversalRNG::create_batch_generator<64>();

// Pre-allocate destination buffer
std::vector<uint64_t> buffer(batch_rng.optimal_batch_size());

// Generate in optimal batch sizes
while (need_more_data) {
    batch_rng.generate_batch(buffer.data(), buffer.size());
    process_batch(buffer);
}
```

#### Memory Alignment Considerations
```cpp
// For maximum SIMD performance, ensure 32-byte alignment
alignas(32) uint64_t aligned_buffer[1024];
batch_rng.generate_batch(aligned_buffer, 1024);

// Or use aligned allocator
std::vector<uint64_t, AlignedAllocator<uint64_t, 32>> simd_buffer(1024);
```

## 📋 API Design Principles

### Zero-Overhead Abstractions
- **Template-based dispatch**: No virtual function overhead
- **Compile-time algorithm selection**: Optimal code generation
- **RAII resource management**: Automatic cleanup, no leaks

### Type Safety
- **Strong typing**: Prevent mixing incompatible generators
- **Constexpr validation**: Catch errors at compile time
- **SFINAE-friendly**: Works with template metaprogramming

### Performance Transparency
- **Introspection APIs**: Query implementation details
- **Performance measurement**: Built-in benchmarking
- **Optimal defaults**: Best performance out of the box

---
*API Reference designed for maximum performance and ease of use | Complete coverage of all public interfaces*