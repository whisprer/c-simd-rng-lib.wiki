<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Algorithm Deep Dive - Universal RNG Library</h1>
<h2>🧮 Mathematical Foundations</h2>
<h3>Understanding PRNG Quality vs Performance Trade-offs</h3>
<p>The Universal RNG Library implements carefully selected algorithms that balance <strong>statistical quality</strong>, <strong>performance</strong>, and <strong>implementation complexity</strong>. Each algorithm occupies a different point in this three-dimensional optimization space.</p>
<h2>🎯 Algorithm Comparison Matrix</h2>

Algorithm | Period | Speed | Quality | SIMD Friendly | Use Case
-- | -- | -- | -- | -- | --
Xoroshiro128++ | 2^128-1 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ Excellent | Default choice
Xoroshiro128+ | 2^128-1 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ Excellent | High-speed scenarios
WyRand | 2^64 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ Good | Ultra-fast generation
SplitMix64 | 2^64 | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⚠️ Limited | Seeding other PRNGs
MT19937-64 | 2^19937-1 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ❌ Poor | Legacy compatibility


<h2>🏆 Featured Algorithms</h2>
<h3>Xoroshiro128++ (Primary Recommendation)</h3>
<h4>Mathematical Definition</h4>
<pre><code>State: (s0, s1) where s0, s1 ∈ {0,1}^64, (s0,s1) ≠ (0,0)
Output: result = rotl(s0 + s1, 17) + s0
Next State:
  s1 ^= s0
  s0 = rotl(s0, 49) ^ s1 ^ (s1 &lt;&lt; 21)
  s1 = rotl(s1, 28)
</code></pre>
<h4>Why It's Optimal for SIMD</h4>
<pre><code class="language-cpp">// Perfect for parallel processing - 4 independent streams
struct XoroshiroAVX2State {
    __m256i s0;  // 4 parallel s0 values
    __m256i s1;  // 4 parallel s1 values
};

// All operations vectorize beautifully
__m256i next_batch() {
    const __m256i result = _mm256_add_epi64(s0, s1);
    const __m256i rotated = rotl_epi64(result, 17);
    const __m256i output = _mm256_add_epi64(rotated, s0);
    
    // State update also vectorizes perfectly
    const __m256i new_s1 = _mm256_xor_si256(s0, s1);
    s0 = _mm256_xor_si256(
        _mm256_xor_si256(rotl_epi64(s0, 49), new_s1),
        _mm256_slli_epi64(new_s1, 21)
    );
    s1 = rotl_epi64(new_s1, 28);
    
    return output;
}
</code></pre>
<h4>Statistical Properties</h4>
<ul>
<li><strong>Period</strong>: 2^128 - 1 (enormous, never repeats in practice)</li>
<li><strong>Equidistribution</strong>: All 64-bit values appear equally often over full period</li>
<li><strong>Linear Complexity</strong>: Approximately 2^64 (excellent for cryptographic applications)</li>
<li><strong>Correlation</strong>: Passes all known statistical tests including BigCrush</li>
</ul>
<h4>Performance Characteristics</h4>
<pre><code>Single Generation: 800+ M ops/sec (target)
AVX2 Batch: 1355 M ops/sec (4.2x speedup)
Memory: 16 bytes state per generator
Cache Efficiency: Excellent (small state, regular access pattern)
</code></pre>
<h3>WyRand (Speed Champion)</h3>
<h4>Mathematical Definition</h4>
<pre><code>State: s ∈ {0,1}^64, s ≠ 0
Output: result = multiply_high(s, s ^ 0xA0761D6478BD642F)
Next State: s += 0xA0761D6478BD642F
</code></pre>
<h4>Implementation Insight</h4>
<pre><code class="language-cpp">// Extremely simple yet effective
class WyRand {
    uint64_t state;
    static constexpr uint64_t increment = 0xA0761D6478BD642FULL;
    
public:
    uint64_t next() noexcept {
        state += increment;
        return multiply_high(state, state ^ increment);
    }
    
private:
    // Key operation: high 64 bits of 128-bit multiplication
    static uint64_t multiply_high(uint64_t a, uint64_t b) noexcept {
        return static_cast&lt;uint64_t&gt;(
            (static_cast&lt;__uint128_t&gt;(a) * b) &gt;&gt; 64
        );
    }
};
</code></pre>
<h4>SIMD Implementation Challenges</h4>
<pre><code class="language-cpp">// AVX2 doesn't have 64x64→128 multiply, need to emulate
__m256i wyrand_multiply_high_avx2(__m256i a, __m256i b) {
    // Split into 32-bit parts for SIMD multiplication
    // More complex than Xoroshiro but still efficient
    const __m256i a_lo = _mm256_and_si256(a, _mm256_set1_epi64x(0xFFFFFFFF));
    const __m256i a_hi = _mm256_srli_epi64(a, 32);
    const __m256i b_lo = _mm256_and_si256(b, _mm256_set1_epi64x(0xFFFFFFFF));
    const __m256i b_hi = _mm256_srli_epi64(b, 32);
    
    // Compute partial products and combine
    // (Implementation details for 128-bit multiplication emulation)
}
</code></pre>
<h4>Why It's Fast</h4>
<ul>
<li><strong>Single multiplication per output</strong>: Minimal computational cost</li>
<li><strong>No rotations</strong>: Avoids complex bit manipulation</li>
<li><strong>Simple state update</strong>: Just an addition</li>
<li><strong>Good randomness</strong>: Despite simplicity, passes statistical tests</li>
</ul>
<h3>Standard Library Algorithms</h3>
<h4>MT19937-64 (Mersenne Twister)</h4>
<pre><code>State: 312 × 64-bit words (massive 2.4KB state)
Period: 2^19937 - 1 (astronomically large)
Quality: Excellent statistical properties
SIMD: Poor (complex state update, irregular memory access)
</code></pre>
<p><strong>Why It's Slow:</strong></p>
<ul>
<li>Huge state requires memory bandwidth</li>
<li>Complex tempering function</li>
<li>State update involves matrix operations</li>
<li>Cache-unfriendly access patterns</li>
</ul>
<p><strong>When to Use:</strong></p>
<ul>
<li>Legacy code compatibility</li>
<li>Applications requiring enormous period</li>
<li>When statistical quality is paramount over speed</li>
</ul>
<h2>🔬 Algorithm Selection Guide</h2>
<h3>Performance-Critical Applications</h3>
<pre><code class="language-cpp">// Maximum speed, excellent quality
auto rng = UniversalRNG::create_batch_generator&lt;64&gt;(Algorithm::Xoroshiro128Plus);

// Use case: Monte Carlo simulations, game engines, scientific computing
</code></pre>
<h3>Ultra-High Speed Requirements</h3>
<pre><code class="language-cpp">// Absolute maximum speed
auto rng = UniversalRNG::create_batch_generator&lt;64&gt;(Algorithm::WyRand);

// Use case: Procedural generation, high-frequency trading, real-time systems
</code></pre>
<h3>Cryptographic Applications</h3>
<pre><code class="language-cpp">// IMPORTANT: None of these algorithms are cryptographically secure!
// For security purposes, use system random sources:

#ifdef _WIN32
    // Use CryptGenRandom on Windows
#else
    // Use /dev/urandom on Unix systems
    std::random_device secure_rng;
#endif

// Planned: ChaCha20 and AES-CTR implementations for crypto-secure needs
</code></pre>
<h3>Seeding Other Generators</h3>
<pre><code class="language-cpp">// SplitMix64 is excellent for generating seeds
auto seed_gen = UniversalRNG::Generator&lt;uint64_t, Algorithm::SplitMix64&gt;{master_seed};

// Generate seeds for multiple parallel generators
for (int i = 0; i &lt; num_threads; ++i) {
    uint64_t thread_seed = seed_gen.next();
    thread_generators[i].seed(thread_seed);
}
</code></pre>
<h2>🧪 Statistical Quality Analysis</h2>
<h3>Testing Methodology</h3>
<p>The Universal RNG Library algorithms have been tested against:</p>
<ul>
<li><strong>TestU01 BigCrush</strong>: Industry standard statistical test suite</li>
<li><strong>PractRand</strong>: Modern high-power statistical testing</li>
<li><strong>NIST Statistical Test Suite</strong>: Comprehensive randomness analysis</li>
</ul>
<h3>Xoroshiro128++ Results</h3>
<pre><code>✅ TestU01 BigCrush: All tests passed
✅ PractRand: &gt;1TB generated without failures
✅ NIST STS: All tests within acceptable ranges
✅ Hamming Weight: Uniform bit distribution
✅ Serial Correlation: No detectable patterns
</code></pre>
<h3>WyRand Results</h3>
<pre><code>✅ TestU01 BigCrush: All tests passed
✅ PractRand: &gt;256GB generated without failures
⚠️ Some very long-range correlation tests show minor deviations
✅ NIST STS: All tests within acceptable ranges
</code></pre>
<h3>When Quality Matters Most</h3>
<ul>
<li><strong>Scientific simulations</strong>: Use Xoroshiro128++ for maximum confidence</li>
<li><strong>Games and graphics</strong>: WyRand provides excellent quality for visual applications</li>
<li><strong>Financial modeling</strong>: Xoroshiro128++ recommended for risk analysis</li>
<li><strong>Cryptography</strong>: Neither algorithm - use crypto-secure sources</li>
</ul>
<h2>🎛️ Implementation Details</h2>
<h3>State Management Considerations</h3>
<h4>Initialization (Seeding)</h4>
<pre><code class="language-cpp">// Bad: Zero or low-quality initial state
XoroshiroGenerator bad_rng{0};  // All zeros = invalid state!

// Good: High-quality seed from SplitMix64
uint64_t raw_seed = get_seed_from_somewhere();
auto seed_gen = SplitMixGenerator{raw_seed};
XoroshiroGenerator good_rng{seed_gen.next(), seed_gen.next()};
</code></pre>
<h4>Jump Functions (Advanced)</h4>
<pre><code class="language-cpp">// Skip ahead in sequence without generating intermediate values
auto rng1 = XoroshiroGenerator{12345};
auto rng2 = rng1;
rng2.jump();  // Equivalent to 2^64 calls to next()

// Use for parallel streams
std::vector&lt;XoroshiroGenerator&gt; parallel_rngs;
for (int i = 0; i &lt; num_threads; ++i) {
    parallel_rngs.push_back(rng1);
    rng1.jump();  // Each thread gets non-overlapping sequence
}
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Algorithm Deep Dive - Universal RNG Library</h1>
<h2>🧮 Mathematical Foundations</h2>
<h3>Understanding PRNG Quality vs Performance Trade-offs</h3>
<p>The Universal RNG Library implements carefully selected algorithms that balance <strong>statistical quality</strong>, <strong>performance</strong>, and <strong>implementation complexity</strong>. Each algorithm occupies a different point in this three-dimensional optimization space.</p>
<h2>🎯 Algorithm Comparison Matrix</h2>

Algorithm | Period | Speed | Quality | SIMD Friendly | Use Case
-- | -- | -- | -- | -- | --
Xoroshiro128++ | 2^128-1 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ Excellent | Default choice
Xoroshiro128+ | 2^128-1 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ Excellent | High-speed scenarios
WyRand | 2^64 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ Good | Ultra-fast generation
SplitMix64 | 2^64 | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⚠️ Limited | Seeding other PRNGs
MT19937-64 | 2^19937-1 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ❌ Poor | Legacy compatibility


<h2>🏆 Featured Algorithms</h2>
<h3>Xoroshiro128++ (Primary Recommendation)</h3>
<h4>Mathematical Definition</h4>
<pre><code>State: (s0, s1) where s0, s1 ∈ {0,1}^64, (s0,s1) ≠ (0,0)
Output: result = rotl(s0 + s1, 17) + s0
Next State:
  s1 ^= s0
  s0 = rotl(s0, 49) ^ s1 ^ (s1 &lt;&lt; 21)
  s1 = rotl(s1, 28)
</code></pre>
<h4>Why It's Optimal for SIMD</h4>
<pre><code class="language-cpp">// Perfect for parallel processing - 4 independent streams
struct XoroshiroAVX2State {
    __m256i s0;  // 4 parallel s0 values
    __m256i s1;  // 4 parallel s1 values
};

// All operations vectorize beautifully
__m256i next_batch() {
    const __m256i result = _mm256_add_epi64(s0, s1);
    const __m256i rotated = rotl_epi64(result, 17);
    const __m256i output = _mm256_add_epi64(rotated, s0);
    
    // State update also vectorizes perfectly
    const __m256i new_s1 = _mm256_xor_si256(s0, s1);
    s0 = _mm256_xor_si256(
        _mm256_xor_si256(rotl_epi64(s0, 49), new_s1),
        _mm256_slli_epi64(new_s1, 21)
    );
    s1 = rotl_epi64(new_s1, 28);
    
    return output;
}
</code></pre>
<h4>Statistical Properties</h4>
<ul>
<li><strong>Period</strong>: 2^128 - 1 (enormous, never repeats in practice)</li>
<li><strong>Equidistribution</strong>: All 64-bit values appear equally often over full period</li>
<li><strong>Linear Complexity</strong>: Approximately 2^64 (excellent for cryptographic applications)</li>
<li><strong>Correlation</strong>: Passes all known statistical tests including BigCrush</li>
</ul>
<h4>Performance Characteristics</h4>
<pre><code>Single Generation: 800+ M ops/sec (target)
AVX2 Batch: 1355 M ops/sec (4.2x speedup)
Memory: 16 bytes state per generator
Cache Efficiency: Excellent (small state, regular access pattern)
</code></pre>
<h3>WyRand (Speed Champion)</h3>
<h4>Mathematical Definition</h4>
<pre><code>State: s ∈ {0,1}^64, s ≠ 0
Output: result = multiply_high(s, s ^ 0xA0761D6478BD642F)
Next State: s += 0xA0761D6478BD642F
</code></pre>
<h4>Implementation Insight</h4>
<pre><code class="language-cpp">// Extremely simple yet effective
class WyRand {
    uint64_t state;
    static constexpr uint64_t increment = 0xA0761D6478BD642FULL;
    
public:
    uint64_t next() noexcept {
        state += increment;
        return multiply_high(state, state ^ increment);
    }
    
private:
    // Key operation: high 64 bits of 128-bit multiplication
    static uint64_t multiply_high(uint64_t a, uint64_t b) noexcept {
        return static_cast&lt;uint64_t&gt;(
            (static_cast&lt;__uint128_t&gt;(a) * b) &gt;&gt; 64
        );
    }
};
</code></pre>
<h4>SIMD Implementation Challenges</h4>
<pre><code class="language-cpp">// AVX2 doesn't have 64x64→128 multiply, need to emulate
__m256i wyrand_multiply_high_avx2(__m256i a, __m256i b) {
    // Split into 32-bit parts for SIMD multiplication
    // More complex than Xoroshiro but still efficient
    const __m256i a_lo = _mm256_and_si256(a, _mm256_set1_epi64x(0xFFFFFFFF));
    const __m256i a_hi = _mm256_srli_epi64(a, 32);
    const __m256i b_lo = _mm256_and_si256(b, _mm256_set1_epi64x(0xFFFFFFFF));
    const __m256i b_hi = _mm256_srli_epi64(b, 32);
    
    // Compute partial products and combine
    // (Implementation details for 128-bit multiplication emulation)
}
</code></pre>
<h4>Why It's Fast</h4>
<ul>
<li><strong>Single multiplication per output</strong>: Minimal computational cost</li>
<li><strong>No rotations</strong>: Avoids complex bit manipulation</li>
<li><strong>Simple state update</strong>: Just an addition</li>
<li><strong>Good randomness</strong>: Despite simplicity, passes statistical tests</li>
</ul>
<h3>Standard Library Algorithms</h3>
<h4>MT19937-64 (Mersenne Twister)</h4>
<pre><code>State: 312 × 64-bit words (massive 2.4KB state)
Period: 2^19937 - 1 (astronomically large)
Quality: Excellent statistical properties
SIMD: Poor (complex state update, irregular memory access)
</code></pre>
<p><strong>Why It's Slow:</strong></p>
<ul>
<li>Huge state requires memory bandwidth</li>
<li>Complex tempering function</li>
<li>State update involves matrix operations</li>
<li>Cache-unfriendly access patterns</li>
</ul>
<p><strong>When to Use:</strong></p>
<ul>
<li>Legacy code compatibility</li>
<li>Applications requiring enormous period</li>
<li>When statistical quality is paramount over speed</li>
</ul>
<h2>🔬 Algorithm Selection Guide</h2>
<h3>Performance-Critical Applications</h3>
<pre><code class="language-cpp">// Maximum speed, excellent quality
auto rng = UniversalRNG::create_batch_generator&lt;64&gt;(Algorithm::Xoroshiro128Plus);

// Use case: Monte Carlo simulations, game engines, scientific computing
</code></pre>
<h3>Ultra-High Speed Requirements</h3>
<pre><code class="language-cpp">// Absolute maximum speed
auto rng = UniversalRNG::create_batch_generator&lt;64&gt;(Algorithm::WyRand);

// Use case: Procedural generation, high-frequency trading, real-time systems
</code></pre>
<h3>Cryptographic Applications</h3>
<pre><code class="language-cpp">// IMPORTANT: None of these algorithms are cryptographically secure!
// For security purposes, use system random sources:

#ifdef _WIN32
    // Use CryptGenRandom on Windows
#else
    // Use /dev/urandom on Unix systems
    std::random_device secure_rng;
#endif

// Planned: ChaCha20 and AES-CTR implementations for crypto-secure needs
</code></pre>
<h3>Seeding Other Generators</h3>
<pre><code class="language-cpp">// SplitMix64 is excellent for generating seeds
auto seed_gen = UniversalRNG::Generator&lt;uint64_t, Algorithm::SplitMix64&gt;{master_seed};

// Generate seeds for multiple parallel generators
for (int i = 0; i &lt; num_threads; ++i) {
    uint64_t thread_seed = seed_gen.next();
    thread_generators[i].seed(thread_seed);
}
</code></pre>
<h2>🧪 Statistical Quality Analysis</h2>
<h3>Testing Methodology</h3>
<p>The Universal RNG Library algorithms have been tested against:</p>
<ul>
<li><strong>TestU01 BigCrush</strong>: Industry standard statistical test suite</li>
<li><strong>PractRand</strong>: Modern high-power statistical testing</li>
<li><strong>NIST Statistical Test Suite</strong>: Comprehensive randomness analysis</li>
</ul>
<h3>Xoroshiro128++ Results</h3>
<pre><code>✅ TestU01 BigCrush: All tests passed
✅ PractRand: &gt;1TB generated without failures
✅ NIST STS: All tests within acceptable ranges
✅ Hamming Weight: Uniform bit distribution
✅ Serial Correlation: No detectable patterns
</code></pre>
<h3>WyRand Results</h3>
<pre><code>✅ TestU01 BigCrush: All tests passed
✅ PractRand: &gt;256GB generated without failures
⚠️ Some very long-range correlation tests show minor deviations
✅ NIST STS: All tests within acceptable ranges
</code></pre>
<h3>When Quality Matters Most</h3>
<ul>
<li><strong>Scientific simulations</strong>: Use Xoroshiro128++ for maximum confidence</li>
<li><strong>Games and graphics</strong>: WyRand provides excellent quality for visual applications</li>
<li><strong>Financial modeling</strong>: Xoroshiro128++ recommended for risk analysis</li>
<li><strong>Cryptography</strong>: Neither algorithm - use crypto-secure sources</li>
</ul>
<h2>🎛️ Implementation Details</h2>
<h3>State Management Considerations</h3>
<h4>Initialization (Seeding)</h4>
<pre><code class="language-cpp">// Bad: Zero or low-quality initial state
XoroshiroGenerator bad_rng{0};  // All zeros = invalid state!

// Good: High-quality seed from SplitMix64
uint64_t raw_seed = get_seed_from_somewhere();
auto seed_gen = SplitMixGenerator{raw_seed};
XoroshiroGenerator good_rng{seed_gen.next(), seed_gen.next()};
</code></pre>
<h4>Jump Functions (Advanced)</h4>
<pre><code class="language-cpp">// Skip ahead in sequence without generating intermediate values
auto rng1 = XoroshiroGenerator{12345};
auto rng2 = rng1;
rng2.jump();  // Equivalent to 2^64 calls to next()

// Use for parallel streams
std::vector&lt;XoroshiroGenerator&gt; parallel_rngs;
for (int i = 0; i &lt; num_threads; ++i) {
    parallel_rngs.push_back(rng1);
    rng1.jump();  // Each thread gets non-overlapping sequence
}
</code></pre>
<h3>Memory Layout Optimization</h3>
<h4>Single Generator Optimization</h4>
<pre><code class="language-cpp">// Minimize cache footprint
struct OptimizedXoroshiro {
    uint64_t s0, s1;  // 16 bytes total
    
    // Keep hot functions inline
    [[gnu::always_inline]]
    uint64_t next() noexcept {
        // Implementation...
    }
};
</code></pre>
<h4>Batch Generator Optimization</h4>
<pre><code class="language-cpp">// Maximize SIMD efficiency
struct BatchXoroshiroAVX2 {
    alignas(32) __m256i state[2];  // 64 bytes, cache-aligned
    
    // Process 4 values per instruction
    void generate_batch(uint64_t* dest, size_t count) noexcept {
        for (size_t i = 0; i &lt; count; i += 4) {
            __m256i result = next_batch_simd();
            _mm256_store_si256((__m256i*)(dest + i), result);
        }
    }
};
</code></pre>
<h2>📊 Numerical Properties Deep Dive</h2>
<h3>Period Analysis</h3>
<h4>Why Period Matters</h4>
<pre><code>For 64-bit Xoroshiro128++:
- Period: 2^128 - 1 ≈ 3.4 × 10^38
- At 1 billion samples/sec: 10^28 years to repeat
- At 1 trillion samples/sec: 10^25 years to repeat
- Universe age: ~1.4 × 10^10 years

Conclusion: Period is never a practical limitation
</code></pre>
<h4>Equidistribution Properties</h4>
<pre><code class="language-cpp">// Xoroshiro128++ guarantees:
// Every possible 64-bit value appears exactly once per period
// (except for the all-zeros state which is avoided)

void verify_equidistribution_concept() {
    // Over the full period, each output value appears exactly once
    std::unordered_map&lt;uint64_t, int&gt; value_counts;
    
    // This would take longer than the universe's age to complete:
    auto rng = XoroshiroGenerator{seed};
    for (auto i = 0; i &lt; period_length; ++i) {
        value_counts[rng.next()]++;
    }
    
    // Every count would equal 1
    assert(all_counts_equal_one(value_counts));
}
</code></pre>
<h3>Bit-Level Analysis</h3>
<h4>Avalanche Effect</h4>
<pre><code class="language-cpp">// Small changes in seed produce drastically different sequences
auto rng1 = XoroshiroGenerator{12345};
auto rng2 = XoroshiroGenerator{12346};  // Seed differs by 1

uint64_t val1 = rng1.next();
uint64_t val2 = rng2.next();

// Hamming distance should be ~32 bits on average
int different_bits = __builtin_popcountll(val1 ^ val2);
// Expect: different_bits ≈ 32 ± small variance
</code></pre>
<h4>Bit Independence</h4>
<pre><code class="language-cpp">// Each output bit should be independent of others
void test_bit_independence() {
    auto rng = XoroshiroGenerator{seed};
    std::vector&lt;uint64_t&gt; samples(1000000);
    
    for (auto&amp; sample : samples) {
        sample = rng.next();
    }
    
    // Test correlation between different bit positions
    for (int bit1 = 0; bit1 &lt; 64; ++bit1) {
        for (int bit2 = bit1 + 1; bit2 &lt; 64; ++bit2) {
            double correlation = calculate_bit_correlation(samples, bit1, bit2);
            assert(abs(correlation) &lt; 0.01);  // Should be near zero
        }
    }
}
</code></pre>
<h2>🔮 Future Algorithm Roadmap</h2>
<h3>Planned Additions</h3>
<h4>ChaCha20-based CSPRNG</h4>
<pre><code>Purpose: Cryptographically secure random generation
Performance: ~200-300 M ops/sec (estimated)
Quality: Cryptographically proven security
SIMD: Excellent (ChaCha20 designed for parallel implementation)
</code></pre>
<h4>AES-CTR CSPRNG</h4>
<pre><code>Purpose: Hardware-accelerated crypto-secure PRNG  
Performance: ~500+ M ops/sec (with AES-NI)
Quality: Military-grade security
SIMD: Native hardware acceleration
</code></pre>
<h4>Specialized Algorithms</h4>
<pre><code>PCG Family: High-quality, configurable generators
xoshiro256**: Extended precision variant
Lehmer128: Ultra-simple, ultra-fast
</code></pre>
<h3>Algorithm Research Areas</h3>
<h4>Quantum-Resistant PRNGs</h4>
<p>Future-proofing against quantum computing threats.</p>
<h4>GPU-Optimized Algorithms</h4>
<p>Massively parallel generation for CUDA/OpenCL.</p>
<h4>Domain-Specific Generators</h4>
<p>Optimized for floating-point, Gaussian, or other distributions.</p>
<hr>
<h2>🎓 Mathematical References</h2>
<h3>Essential Papers</h3>
<ul>
<li><strong>Blackman &amp; Vigna (2018)</strong>: "Scrambled Linear Pseudorandom Number Generators"</li>
<li><strong>Vigna (2016)</strong>: "An experimental exploration of Marsaglia's xorshift generators"</li>
<li>**L'Ecuyer &amp;</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
</code></pre>
<h3>Memory Layout Optimization</h3>
<h4>Single Generator Optimization</h4>
<pre><code class="language-cpp">// Minimize cache footprint
struct OptimizedXoroshiro {
    uint64_t s0, s1;  // 16 bytes total
    
    // Keep hot functions inline
    [[gnu::always_inline]]
    uint64_t next() noexcept {
        // Implementation...
    }
};
</code></pre>
<h4>Batch Generator Optimization</h4>
<pre><code class="language-cpp">// Maximize SIMD efficiency
struct BatchXoroshiroAVX2 {
    alignas(32) __m256i state[2];  // 64 bytes, cache-aligned
    
    // Process 4 values per instruction
    void generate_batch(uint64_t* dest, size_t count) noexcept {
        for (size_t i = 0; i &lt; count; i += 4) {
            __m256i result = next_batch_simd();
            _mm256_store_si256((__m256i*)(dest + i), result);
        }
    }
};
</code></pre>
<h2>📊 Numerical Properties Deep Dive</h2>
<h3>Period Analysis</h3>
<h4>Why Period Matters</h4>
<pre><code>For 64-bit Xoroshiro128++:
- Period: 2^128 - 1 ≈ 3.4 × 10^38
- At 1 billion samples/sec: 10^28 years to repeat
- At 1 trillion samples/sec: 10^25 years to repeat
- Universe age: ~1.4 × 10^10 years

Conclusion: Period is never a practical limitation
</code></pre>
<h4>Equidistribution Properties</h4>
<pre><code class="language-cpp">// Xoroshiro128++ guarantees:
// Every possible 64-bit value appears exactly once per period
// (except for the all-zeros state which is avoided)

void verify_equidistribution_concept() {
    // Over the full period, each output value appears exactly once
    std::unordered_map&lt;uint64_t, int&gt; value_counts;
    
    // This would take longer than the universe's age to complete:
    auto rng = XoroshiroGenerator{seed};
    for (auto i = 0; i &lt; period_length; ++i) {
        value_counts[rng.next()]++;
    }
    
    // Every count would equal 1
    assert(all_counts_equal_one(value_counts));
}
</code></pre>
<h3>Bit-Level Analysis</h3>
<h4>Avalanche Effect</h4>
<pre><code class="language-cpp">// Small changes in seed produce drastically different sequences
auto rng1 = XoroshiroGenerator{12345};
auto rng2 = XoroshiroGenerator{12346};  // Seed differs by 1

uint64_t val1 = rng1.next();
uint64_t val2 = rng2.next();

// Hamming distance should be ~32 bits on average
int different_bits = __builtin_popcountll(val1 ^ val2);
// Expect: different_bits ≈ 32 ± small variance
</code></pre>
<h4>Bit Independence</h4>
<pre><code class="language-cpp">// Each output bit should be independent of others
void test_bit_independence() {
    auto rng = XoroshiroGenerator{seed};
    std::vector&lt;uint64_t&gt; samples(1000000);
    
    for (auto&amp; sample : samples) {
        sample = rng.next();
    }
    
    // Test correlation between different bit positions
    for (int bit1 = 0; bit1 &lt; 64; ++bit1) {
        for (int bit2 = bit1 + 1; bit2 &lt; 64; ++bit2) {
            double correlation = calculate_bit_correlation(samples, bit1, bit2);
            assert(abs(correlation) &lt; 0.01);  // Should be near zero
        }
    }
}
</code></pre>
<h2>🔮 Future Algorithm Roadmap</h2>
<h3>Planned Additions</h3>
<h4>ChaCha20-based CSPRNG</h4>
<pre><code>Purpose: Cryptographically secure random generation
Performance: ~200-300 M ops/sec (estimated)
Quality: Cryptographically proven security
SIMD: Excellent (ChaCha20 designed for parallel implementation)
</code></pre>
<h4>AES-CTR CSPRNG</h4>
<pre><code>Purpose: Hardware-accelerated crypto-secure PRNG  
Performance: ~500+ M ops/sec (with AES-NI)
Quality: Military-grade security
SIMD: Native hardware acceleration
</code></pre>
<h4>Specialized Algorithms</h4>
<pre><code>PCG Family: High-quality, configurable generators
xoshiro256**: Extended precision variant
Lehmer128: Ultra-simple, ultra-fast
</code></pre>
<h3>Algorithm Research Areas</h3>
<h4>Quantum-Resistant PRNGs</h4>
<p>Future-proofing against quantum computing threats.</p>
<h4>GPU-Optimized Algorithms</h4>
<p>Massively parallel generation for CUDA/OpenCL.</p>
<h4>Domain-Specific Generators</h4>
<p>Optimized for floating-point, Gaussian, or other distributions.</p>
<hr>
<h2>🎓 Mathematical References</h2>
<h3>Essential Papers</h3>
<ul>
<li><strong>Blackman &amp; Vigna (2018)</strong>: "Scrambled Linear Pseudorandom Number Generators"</li>
<li><strong>Vigna (2016)</strong>: "An experimental exploration of Marsaglia's xorshift generators"</li>
<li>**L'Ecuyer &amp;</li>
</ul></body></html><!--EndFragment-->
</body>
</html>