<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Optimization Guide - Universal RNG Library</h1>
<h2>🎯 Optimization Strategy Framework</h2>
<p>This guide provides concrete optimization pathways based on performance analysis of the Universal RNG Library. Each optimization is categorized by impact level and implementation complexity.</p>
<h2>🚀 Critical Path Optimizations (High Impact)</h2>
<h3>1. Single-Mode Performance Recovery</h3>
<p><strong>Problem</strong>: AVX2 single implementations underperform by 30-70% vs reference algorithms</p>
<h4>Template-Based Dispatch Migration</h4>
<pre><code class="language-cpp">// BEFORE: Runtime polymorphism overhead
class UniversalRNG {
    std::unique_ptr&lt;Generator&gt; generator;
public:
    uint64_t next() { return generator-&gt;next(); } // Virtual call overhead
};

// AFTER: Compile-time dispatch
template&lt;Algorithm Algo, SIMDLevel Level&gt;
class OptimizedRNG {
public:
    constexpr uint64_t next() noexcept {
        if constexpr (Level == SIMDLevel::AVX2) {
            return avx2_direct_impl&lt;Algo&gt;();
        } else {
            return scalar_direct_impl&lt;Algo&gt;();
        }
    }
};
</code></pre>
<p><strong>Expected Improvement</strong>: 40-60% performance recovery in single-mode</p>
<h4>Inline Critical Path</h4>
<pre><code class="language-cpp">// Force inline the hot path
template&lt;Algorithm A&gt;
[[gnu::always_inline, gnu::hot]]
constexpr auto next_optimized() noexcept {
    // Direct algorithm implementation without abstraction layers
    if constexpr (A == Algorithm::Xoroshiro128Plus) {
        return xoroshiro128plus_direct();
    }
    // ... other algorithms
}
</code></pre>
<h3>2. AVX2 Kernel Enhancement</h3>
<h4>Memory Copy Elimination</h4>
<pre><code class="language-cpp">// BEFORE: Unnecessary copies in batch mode
void generate_batch(uint64_t* output, size_t count) {
    std::vector&lt;uint64_t&gt; temp(count);
    avx2_generate(temp.data(), count);
    std::copy(temp.begin(), temp.end(), output); // ELIMINATE THIS
}

// AFTER: Direct output generation
void generate_batch_optimized(uint64_t* output, size_t count) {
    avx2_generate_direct(output, count); // Write directly to output
}
</code></pre>
<h4>Loop Unrolling Strategy</h4>
<pre><code class="language-cpp">// Optimal unroll factor for AVX2 (256-bit registers)
template&lt;size_t UnrollFactor = 4&gt;
void avx2_batch_unrolled(uint64_t* output, size_t count) {
    const size_t block_size = UnrollFactor * 4; // 4 uint64_t per AVX2 register
    
    for (size_t i = 0; i &lt; count; i += block_size) {
        // Process 4 AVX2 registers in parallel
        #pragma unroll
        for (int j = 0; j &lt; UnrollFactor; ++j) {
            __m256i result = avx2_xoroshiro_step();
            _mm256_store_si256((__m256i*)(output + i + j * 4), result);
        }
    }
}
</code></pre>
<h2>⚡ SIMD Optimization Techniques</h2>
<h3>3. Register Allocation Optimization</h3>
<h4>State Management for Xoroshiro128++</h4>
<pre><code class="language-cpp">struct AVX2XoroshiroState {
    __m256i s0, s1; // 4 parallel states per register
    
    [[gnu::hot]]
    __m256i next_batch() noexcept {
        // Minimize register pressure
        const __m256i result = _mm256_add_epi64(s0, s1);
        const __m256i rotated = rotl_epi64(result, 17);
        
        // Update state in-place
        s1 = _mm256_xor_si256(s0, s1);
        s0 = _mm256_xor_si256(rotl_epi64(s0, 49), s1);
        s1 = rotl_epi64(s1, 28);
        
        return rotated;
    }
};
</code></pre>
<h3>4. Memory Alignment and Prefetching</h3>
<h4>Cache-Conscious Batch Processing</h4>
<pre><code class="language-cpp">class AlignedBatchGenerator {
    static constexpr size_t CACHE_LINE = 64;
    static constexpr size_t PREFETCH_DISTANCE = 4;
    
public:
    void generate_optimized(uint64_t* output, size_t count) {
        // Ensure output is aligned
        assert(reinterpret_cast&lt;uintptr_t&gt;(output) % 32 == 0);
        
        for (size_t i = 0; i &lt; count; i += 4) {
            // Prefetch future cache lines
            if (i + PREFETCH_DISTANCE * 4 &lt; count) {
                _mm_prefetch(&amp;output[i + PREFETCH_DISTANCE * 4], _MM_HINT_T0);
            }
            
            __m256i batch = generate_avx2_batch();
            _mm256_stream_si256((__m256i*)&amp;output[i], batch); // Non-temporal store
        }
        _mm_sfence(); // Ensure all stores complete
    }
};
</code></pre>
<h2>🔧 Compiler Optimization Strategy</h2>
<h3>5. Build Configuration Enhancement</h3>
<h4>Optimal Compiler Flags</h4>
<pre><code class="language-makefile"># Performance-critical flags
PERF_FLAGS = -O3 -march=native -mtune=native
PERF_FLAGS += -funroll-loops -ffast-math -flto
PERF_FLAGS += -fno-exceptions -fno-rtti  # If not needed

# AVX2-specific optimizations
SIMD_FLAGS = -mavx2 -mfma -mbmi2
SIMD_FLAGS += -DAVX2_AVAILABLE=1

# Profile-guided optimization (advanced)
PGO_FLAGS = -fprofile-generate  # Training phase
PGO_FLAGS = -fprofile-use       # Optimized build
</code></pre>
<h4>Attribute Optimization</h4>
<pre><code class="language-cpp">// Function attributes for critical paths
[[gnu::hot]]           // Mark as frequently called
[[gnu::const]]         // No side effects, can be CSE'd
[[gnu::pure]]          // No global state modification
[[gnu::always_inline]] // Force inlining
[[gnu::target("avx2")]]// Target specific instruction set

// Example usage
[[gnu::hot, gnu::always_inline, gnu::target("avx2")]]
uint64_t fast_xoroshiro() noexcept {
    // Implementation
}
</code></pre>
<h2>📊 Bit-Width Specific Optimizations</h2>
<h3>6. 64-128 Bit Sweet Spot Exploitation</h3>
<h4>Optimal SIMD Utilization</h4>
<pre><code class="language-cpp">// 64-bit: Perfect AVX2 fit (4 values per register)
template&lt;&gt;
class OptimizedGenerator&lt;64&gt; {
    static constexpr size_t VALUES_PER_REGISTER = 4;
    
    void generate_batch(uint64_t* output, size_t count) {
        // Process in chunks of 4 for perfect register utilization
        const size_t chunks = count / VALUES_PER_REGISTER;
        
        for (size_t i = 0; i &lt; chunks; ++i) {
            __m256i result = next_avx2_chunk();
            _mm256_store_si256((__m256i*)(output + i * 4), result);
        }
    }
};

// 128-bit: Dual 64-bit approach
template&lt;&gt;
class OptimizedGenerator&lt;128&gt; {
    void generate_batch(uint64_t* output, size_t count) {
        // Generate pairs of 64-bit values for 128-bit numbers
        for (size_t i = 0; i &lt; count; i += 2) {
            __m256i low = next_avx2_chunk();
            __m256i high = next_avx2_chunk();
            
            // Interleave low and high parts
            interleave_store(output + i * 2, low, high);
        }
    }
};
</code></pre>
<h3>7. High Bit-Width Memory Optimization</h3>
<h4>512-1024 Bit Streaming</h4>
<pre><code class="language-cpp">// Large bit-width: Focus on memory bandwidth
template&lt;size_t BitWidth&gt;
requires (BitWidth &gt;= 512)
class StreamingGenerator {
    void generate_large(uint64_t* output, size_t count) {
        const size_t values_per_number = BitWidth / 64;
        
        // Use streaming stores to avoid cache pollution
        for (size_t i = 0; i &lt; count * values_per_number; i += 4) {
            __m256i chunk = next_avx2_chunk();
            _mm256_stream_si256((__m256i*)(output + i), chunk);
        }
        
        _mm_sfence(); // Ensure completion before function returns
    }
};
</code></pre>
<h2>🎛️ Advanced Optimization Techniques</h2>
<h3>8. Profile-Guided Optimization (PGO)</h3>
<h4>Training Workload Creation</h4>
<pre><code class="language-cpp">// Create representative benchmark for PGO training
void pgo_training_workload() {
    // Cover all major code paths with realistic usage patterns
    
    // Single value generation (30% of calls)
    for (int i = 0; i &lt; 1000000; ++i) {
        auto rng = create_generator&lt;64&gt;();
        volatile auto value = rng.next();
    }
    
    // Batch generation (70% of calls)
    for (int batch = 0; batch &lt; 100; ++batch) {
        std::vector&lt;uint64_t&gt; data(10000);
        auto rng = create_batch_generator&lt;64&gt;();
        rng.generate_batch(data.data(), data.size());
    }
    
    // Different bit widths (cover all variants)
    test_all_bit_widths();
}
</code></pre>
<h3>9. Branch Prediction Optimization</h3>
<h4>Likely/Unlikely Annotations</h4>
<pre><code class="language-cpp">template&lt;typename T&gt;
T generate_with_bounds(T min, T max) {
    T value = next_raw();
    
    // Most values will be in range on first try
    if ([[likely]] value &gt;= min &amp;&amp; value &lt;= max) {
        return value;
    }
    
    // Rejection sampling fallback (unlikely path)
    [[unlikely]] return rejection_sample(min, max);
}
</code></pre>
<h2>📈 Performance Validation Framework</h2>
<h3>10. Continuous Optimization Monitoring</h3>
<h4>Automated Performance Regression Detection</h4>
<pre><code class="language-cpp">class PerformanceValidator {
    struct Baseline {
        double single_mode_mops;
        double batch_mode_mops;
        double speedup_factor;
    };
    
    static constexpr Baseline EXPECTED_64BIT = {
        .single_mode_mops = 800.0,  // Target after optimization
        .batch_mode_mops = 1300.0,  // Current best
        .speedup_factor = 4.0       // Minimum acceptable
    };
    
public:
    bool validate_performance() {
        auto results = run_benchmark();
        return results.meets_baseline(EXPECTED_64BIT);
    }
};
</code></pre>
<h2>🎯 Implementation Priority Matrix</h2>

Optimization | Impact | Effort | Priority
-- | -- | -- | --
Template dispatch | High | Medium | P0
Memory copy elimination | High | Low | P0
Loop unrolling | Medium | Low | P1
Register optimization | Medium | Medium | P1
PGO implementation | High | High | P2
AVX-512 migration | High | High | P2


<h2>📚 Next Steps</h2>
<ol>
<li><strong>Implement P0 optimizations</strong> for immediate 40-60% performance gains</li>
<li><strong>Establish performance regression testing</strong> to maintain optimizations</li>
<li><strong>Profile production workloads</strong> to identify additional bottlenecks</li>
<li><strong>Plan AVX-512 architecture</strong> for next-generation performance</li>
</ol>
<hr>
<p><em>Optimization guide based on comprehensive performance analysis | Target: 2x single-mode, 1.5x batch-mode improvement</em></p></body></html><!--EndFragment-->
</body>
</html>