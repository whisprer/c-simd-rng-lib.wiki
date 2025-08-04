# Examples & Tutorials - Universal RNG Library

## 🎯 Quick Start Examples

### Hello World - Your First Random Numbers
```cpp
#include <universal_rng/core.hpp>
#include <iostream>

int main() {
    // Create a 64-bit generator with default algorithm (Xoroshiro128++)
    auto rng = UniversalRNG::create_generator<64>(UniversalRNG::Algorithm::Xoroshiro128Plus, 12345);
    
    // Generate some random numbers
    for (int i = 0; i < 10; ++i) {
        std::cout << "Random value " << i << ": " << rng.next() << std::endl;
    }
    
    return 0;
}
```

### High-Performance Batch Generation
```cpp
#include <universal_rng/batch.hpp>
#include <vector>
#include <iostream>
#include <chrono>

int main() {
    // Create high-performance batch generator
    auto batch_rng = UniversalRNG::create_batch_generator<64>();
    
    // Generate a million random numbers efficiently
    constexpr size_t count = 1'000'000;
    std::vector<uint64_t> random_numbers(count);
    
    auto start = std::chrono::high_resolution_clock::now();
    batch_rng.generate_batch(random_numbers.data(), count);
    auto end = std::chrono::high_resolution_clock::now();
    
    auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start);
    double rate = count / (duration.count() / 1e6) / 1e6;  // M ops/sec
    
    std::cout << "Generated " << count << " numbers in " << duration.count() 
              << " μs (" << rate << " M ops/sec)" << std::endl;
    std::cout << "SIMD implementation: " << batch_rng.simd_implementation() << std::endl;
    
    return 0;
}
```

## 🎮 Real-World Applications

### Game Development - Procedural World Generation

#### Terrain Generation
```cpp
#include <universal_rng/batch.hpp>
#include <vector>
#include <cmath>

class TerrainGenerator {
private:
    UniversalRNG::BatchGenerator<uint64_t, UniversalRNG::Algorithm::WyRand> rng_;
    
public:
    explicit TerrainGenerator(uint64_t world_seed) : rng_{world_seed} {}
    
    // Generate height map for terrain
    std::vector<float> generate_heightmap(int width, int height, float scale = 1.0f) {
        const size_t total_points = width * height;
        std::vector<uint64_t> raw_values(total_points);
        std::vector<float> heightmap(total_points);
        
        // Generate raw random values efficiently
        rng_.generate_batch(raw_values.data(), total_points);
        
        // Convert to normalized heights and apply noise
        for (size_t i = 0; i < total_points; ++i) {
            float normalized = static_cast<float>(raw_values[i]) / UINT64_MAX;
            heightmap[i] = normalized * scale;
        }
        
        return heightmap;
    }
    
    // Generate biome data
    enum class Biome { Desert, Forest, Mountain, Ocean, Plains };
    
    std::vector<Biome> generate_biomes(int width, int height) {
        const size_t total_points = width * height;
        std::vector<uint64_t> raw_values(total_points);
        std::vector<Biome> biomes(total_points);
        
        rng_.generate_batch(raw_values.data(), total_points);
        
        for (size_t i = 0; i < total_points; ++i) {
            uint32_t biome_index = raw_values[i] % 5;
            biomes[i] = static_cast<Biome>(biome_index);
        }
        
        return biomes;
    }
};

// Usage example
int main() {
    TerrainGenerator terrain{42};  // Deterministic world seed
    
    auto heightmap = terrain.generate_heightmap(512, 512, 100.0f);
    auto biomes = terrain.generate_biomes(512, 512);
    
    std::cout << "Generated 512x512 world with " << heightmap.size() 
              << " height points and biome data" << std::endl;
    
    return 0;
}
```

#### Entity Spawning System
```cpp
#include <universal_rng/core.hpp>
#include <vector>
#include <unordered_map>

struct SpawnPoint {
    float x, y, z;
    float spawn_chance;
};

struct Entity {
    enum Type { Goblin, Orc, Dragon, Treasure };
    Type type;
    float x, y, z;
    int level;
};

class EntitySpawner {
private:
    UniversalRNG::Generator<uint64_t, UniversalRNG::Algorithm::Xoroshiro128Plus> rng_;
    std::vector<SpawnPoint> spawn_points_;
    
public:
    explicit EntitySpawner(uint64_t seed) : rng_{seed} {}
    
    void add_spawn_point(float x, float y, float z, float chance) {
        spawn_points_.push_back({x, y, z, chance});
    }
    
    std::vector<Entity> spawn_entities() {
        std::vector<Entity> entities;
        
        for (const auto& point : spawn_points_) {
            // Check if something spawns at this point
            float spawn_roll = static_cast<float>(rng_.next()) / UINT64_MAX;
            if (spawn_roll > point.spawn_chance) continue;
            
            // Determine entity type
            uint32_t type_roll = rng_.next() % 100;
            Entity::Type type;
            if (type_roll < 60) type = Entity::Goblin;
            else if (type_roll < 85) type = Entity::Orc;
            else if (type_roll < 98) type = Entity::Treasure;
            else type = Entity::Dragon;
            
            // Determine level (1-20)
            int level = 1 + (rng_.next() % 20);
            
            // Add some position variance
            float offset_x = (static_cast<float>(rng_.next()) / UINT64_MAX - 0.5f) * 10.0f;
            float offset_z = (static_cast<float>(rng_.next()) / UINT64_MAX - 0.5f) * 10.0f;
            
            entities.push_back({
                type,
                point.x + offset_x,
                point.y,
                point.z + offset_z,
                level
            });
        }
        
        return entities;
    }
};
```

### Scientific Computing - Monte Carlo Simulation

#### π Estimation (Parallel)
```cpp
#include <universal_rng/batch.hpp>
#include <thread>
#include <atomic>
#include <vector>
#include <iostream>
#include <cmath>

class PiEstimator {
private:
    struct ThreadData {
        UniversalRNG::BatchGenerator<uint64_t, UniversalRNG::Algorithm::Xoroshiro128Plus> rng;
        size_t samples_per_thread;
        std::atomic<size_t>* points_in_circle;
        
        ThreadData(uint64_t seed, size_t samples, std::atomic<size_t>* counter)
            : rng{seed}, samples_per_thread{samples}, points_in_circle{counter} {}
    };
    
public:
    static double estimate_pi(size_t total_samples, size_t num_threads = std::thread::hardware_concurrency()) {
        std::atomic<size_t> points_in_circle{0};
        std::vector<std::thread> threads;
        std::vector<std::unique_ptr<ThreadData>> thread_data;
        
        size_t samples_per_thread = total_samples / num_threads;
        
        // Create worker threads
        for (size_t i = 0; i < num_threads; ++i) {
            uint64_t thread_seed = std::random_device{}() + i;
            thread_data.emplace_back(std::make_unique<ThreadData>(
                thread_seed, samples_per_thread, &points_in_circle));
            
            threads.emplace_back([data = thread_data.back().get()]() {
                worker_function(*data);
            });
        }
        
        // Wait for completion
        for (auto& t : threads) {
            t.join();
        }
        
        // Calculate π estimate
        return 4.0 * points_in_circle.load() / total_samples;
    }
    
private:
    static void worker_function(ThreadData& data) {
        constexpr size_t batch_size = 1000;
        std::vector<uint64_t> x_values(batch_size);
        std::vector<uint64_t> y_values(batch_size);
        
        size_t remaining = data.samples_per_thread;
        size_t local_count = 0;
        
        while (remaining > 0) {
            size_t current_batch = std::min(batch_size, remaining);
            
            // Generate batch of x and y coordinates
            data.rng.generate_batch(x_values.data(), current_batch);
            data.rng.generate_batch(y_values.data(), current_batch);
            
            // Check which points fall inside unit circle
            for (size_t i = 0; i < current_batch; ++i) {
                double x = static_cast<double>(x_values[i]) / UINT64_MAX;
                double y = static_cast<double>(y_values[i]) / UINT64_MAX;
                
                if (x*x + y*y <= 1.0) {
                    local_count++;
                }
            }
            
            remaining -= current_batch;
        }
        
        data.points_in_circle->fetch_add(local_count);
    }
};

// Usage
int main() {
    constexpr size_t samples = 100'000'000;  // 100 million samples
    
    auto start = std::chrono::high_resolution_clock::now();
    double pi_estimate = PiEstimator::estimate_pi(samples);
    auto end = std::chrono::high_resolution_clock::now();
    
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);
    double error = std::abs(pi_estimate - M_PI);
    
    std::cout << "π estimate: " << pi_estimate << std::endl;
    std::cout << "Actual π:   " << M_PI << std::endl;
    std::cout << "Error:      " << error << std::endl;
    std::cout << "Time:       " << duration.count() << " ms" << std::endl;
    std::cout << "Rate:       " << samples / (duration.count() / 1000.0) / 1e6 << " M samples/sec" << std::endl;
    
    return 0;
}
```

### Financial Modeling - Risk Analysis

#### Portfolio Risk Simulation
```cpp
#include <universal_rng/batch.hpp>
#include <vector>
#include <cmath>
#include <algorithm>
#include <numeric>

class PortfolioRiskAnalyzer {
private:
    struct Asset {
        std::string name;
        double weight;           // Portfolio weight
        double expected_return;  // Annual expected return
        double volatility;       // Annual volatility
    };
    
    std::vector<Asset> assets_;
    UniversalRNG::BatchGenerator<uint64_t, UniversalRNG::Algorithm::Xoroshiro128Plus> rng_;
    
public:
    explicit PortfolioRiskAnalyzer(uint64_t seed) : rng_{seed} {}
    
    void add_asset(const std::string& name, double weight, double expected_return, double volatility) {
        assets_.push_back({name, weight, expected_return, volatility});
    }
    
    struct RiskMetrics {
        double value_at_risk_95;    // 95% VaR
        double value_at_risk_99;    // 99% VaR





