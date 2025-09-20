# Performance Impact Categories Explained

This guide provides a comprehensive explanation of how the Metal Performance Tracker calculates and classifies GPU workload intensity using Performance Impact Categories.

## Overview

The Performance Impact Categories are a **classification system** that automatically estimates the relative GPU workload intensity of different test configurations. This helps users quickly understand how demanding a particular baseline will be on their GPU without needing to run the test first.

## How It Works

The system uses a **weighted mathematical formula** that combines three key factors to calculate a `totalImpact` score:

```swift
totalImpact = (vertexImpact * 0.5) + (pixelImpact * 0.3) + (complexityImpact * 0.2)
```

### The Three Components

#### 1. Vertex Impact (50% weight)
- **Based on**: Triangle count
- **Formula**: `sqrt(triangleCount) / 10.0`
- **Why 50%**: Triangle processing is often the primary GPU bottleneck
- **Scaling**: Square root prevents extreme values while maintaining sensitivity

**Examples:**
- 10 triangles: `sqrt(10) / 10 = 0.32`
- 100 triangles: `sqrt(100) / 10 = 1.0`
- 1,000 triangles: `sqrt(1000) / 10 = 3.16`
- 4,000 triangles: `sqrt(4000) / 10 = 6.32`

#### 2. Pixel Impact (30% weight)
- **Based on**: Resolution (total pixel count)
- **Formula**: `pixelCount / (1920 * 1080)` (normalized to 1080p)
- **Why 30%**: Fragment/pixel processing scales with resolution
- **Scaling**: Linear relationship with pixel count

**Examples:**
- 720p (1280×720): `0.92M / 2.07M = 0.44`
- 1080p (1920×1080): `2.07M / 2.07M = 1.0`
- 1440p (2560×1440): `3.69M / 2.07M = 1.78`
- 4K (3840×2160): `8.29M / 2.07M = 4.0`
- 8K (7680×4320): `33.18M / 2.07M = 16.0`

#### 3. Complexity Impact (20% weight)
- **Based on**: Geometry complexity level (1-10)
- **Formula**: `complexity / 10.0`
- **Why 20%**: Affects triangle size and distribution patterns
- **Scaling**: Linear from 0.1 to 1.0

**Examples:**
- Complexity 1: `1 / 10 = 0.1`
- Complexity 5: `5 / 10 = 0.5`
- Complexity 8: `8 / 10 = 0.8`
- Complexity 10: `10 / 10 = 1.0`

## Category Breakdown

### 🟢 Low Impact (`totalImpact < 0.8`)

**Characteristics:**
- Minimal GPU processing
- Fast execution times (~0.05 ms)
- Perfect for mobile/low-end testing
- Ideal for CI/CD pipelines
- Low false positive rate

**Example Configurations:**
- Low Resolution baseline (10 triangles, 720p, complexity 1)

**Calculation Example:**
```
Low Resolution Baseline:
Resolution: 1280×720 (0.92M pixels)
Triangles: 10
Complexity: 1/10

pixelImpact = 0.92M / 2.07M = 0.44
vertexImpact = sqrt(10) / 10 = 0.32
complexityImpact = 1/10 = 0.1

totalImpact = (0.32 × 0.5) + (0.44 × 0.3) + (0.1 × 0.2)
           = 0.16 + 0.13 + 0.02 = 0.31

Result: 0.31 < 0.8 → "Low Impact" ✅
```

### 🟡 Medium Impact (`totalImpact < 1.6`)

**Characteristics:**
- Balanced GPU workload
- Good for daily development testing
- Represents typical desktop applications
- Execution times ~0.7 ms
- Moderate sensitivity to regressions

**Example Configurations:**
- Moderate baseline (100 triangles, 1080p, complexity 5)

**Calculation Example:**
```
Moderate Baseline:
Resolution: 1920×1080 (2.07M pixels)
Triangles: 100
Complexity: 5/10

pixelImpact = 2.07M / 2.07M = 1.0
vertexImpact = sqrt(100) / 10 = 1.0
complexityImpact = 5/10 = 0.5

totalImpact = (1.0 × 0.5) + (1.0 × 0.3) + (0.5 × 0.2)
           = 0.5 + 0.3 + 0.1 = 0.9

Result: 0.9 < 1.6 → "Medium Impact" ✅
```

### 🟠 High Impact (`totalImpact < 2.5`)

**Characteristics:**
- Significant GPU processing
- Tests geometry-heavy workloads
- Good for feature development
- Execution times ~5-6 ms
- High sensitivity to vertex processing changes

**Example Configurations:**
- Complex baseline (1,000 triangles, 1440p, complexity 8)

**Calculation Example:**
```
Complex Baseline:
Resolution: 2560×1440 (3.69M pixels)
Triangles: 1000
Complexity: 8/10

pixelImpact = 3.69M / 2.07M = 1.78
vertexImpact = sqrt(1000) / 10 = 3.16
complexityImpact = 8/10 = 0.8

totalImpact = (3.16 × 0.5) + (1.78 × 0.3) + (0.8 × 0.2)
           = 1.58 + 0.53 + 0.16 = 2.27

Result: 2.27 < 2.5 → "High Impact" ✅
```

### 🔴 Very High Impact (`totalImpact < 8.1`)

**Characteristics:**
- High GPU stress
- Tests high-resolution displays
- Memory bandwidth intensive
- Execution times ~15-17 ms
- Very high sensitivity to pixel processing changes

**Example Configurations:**
- High Resolution baseline (2,000 triangles, 4K, complexity 8)

**Calculation Example:**
```
High Resolution Baseline:
Resolution: 3840×2160 (8.29M pixels)
Triangles: 2000
Complexity: 8/10

pixelImpact = 8.29M / 2.07M = 4.0
vertexImpact = sqrt(2000) / 10 = 4.47
complexityImpact = 8/10 = 0.8

totalImpact = (4.47 × 0.5) + (4.0 × 0.3) + (0.8 × 0.2)
           = 2.24 + 1.2 + 0.16 = 3.6

Result: 3.6 < 8.1 → "Very High Impact" ✅
```

### ⚫ Extreme Impact (`totalImpact ≥ 8.1`)

**Characteristics:**
- Maximum GPU stress
- Ultimate performance testing
- Future-proofing applications
- Execution times ~30-35 ms
- Maximum sensitivity to all types of changes

**Example Configurations:**
- Ultra High Resolution baseline (4,000 triangles, 8K, complexity 10)

**Calculation Example:**
```
Ultra High Resolution Baseline:
Resolution: 7680×4320 (33.18M pixels)
Triangles: 4000
Complexity: 10/10

pixelImpact = 33.18M / 2.07M = 16.0
vertexImpact = sqrt(4000) / 10 = 6.32
complexityImpact = 10/10 = 1.0

totalImpact = (6.32 × 0.5) + (16.0 × 0.3) + (1.0 × 0.2)
           = 3.16 + 4.8 + 0.2 = 8.16

Result: 8.16 ≥ 8.1 → "Extreme Impact" ✅
```

## Threshold Design Logic

The thresholds are carefully chosen based on:

### **Mathematical Separation**
- **0.8**: Clear separation between minimal and moderate workloads
- **1.6**: Distinguishes typical desktop from heavy processing
- **2.5**: Separates geometry-heavy from resolution-heavy workloads
- **8.1**: Isolates the most extreme configurations (8K resolution)

### **Real-World Performance Characteristics**
- **Low Impact**: Sub-millisecond execution times
- **Medium Impact**: 1-2 millisecond execution times
- **High Impact**: 5-10 millisecond execution times
- **Very High Impact**: 15-20 millisecond execution times
- **Extreme Impact**: 30+ millisecond execution times

### **Regression Detection Sensitivity**
- **Lower Impact**: Less sensitive to small changes
- **Higher Impact**: More sensitive to performance variations
- **Extreme Impact**: Maximum sensitivity for catching all regressions

## Why This Classification Matters

### **For Developers**
- **Quick Assessment**: Instantly understand GPU workload intensity
- **Resource Planning**: Know what to expect from each test configuration
- **Tool Selection**: Choose appropriate baselines for different scenarios
- **Performance Expectations**: Set realistic execution time expectations

### **For Performance Testing**
- **Regression Detection**: Higher impact configurations are more sensitive to changes
- **Optimization Focus**: Identify which components (vertex/pixel) are being stressed
- **Scaling Analysis**: Understand how parameter changes affect overall impact
- **Bottleneck Identification**: Correlate impact categories with performance bottlenecks

### **For CI/CD Integration**
- **Fast Tests**: Use Low/Medium Impact for quick feedback loops
- **Comprehensive Tests**: Use High/Very High Impact for thorough validation
- **Stress Tests**: Use Extreme Impact for maximum coverage
- **Resource Management**: Balance test thoroughness with execution time

### **For Different Use Cases**
- **Mobile Development**: Focus on Low/Medium Impact configurations
- **Desktop Development**: Use Medium/High Impact for typical workloads
- **High-Resolution Testing**: Use Very High/Extreme Impact configurations
- **Future-Proofing**: Use Extreme Impact for next-generation hardware testing

## Weighting Rationale

### **Why Triangles Get 50% Weight**
- **Primary Bottleneck**: Vertex processing is often the limiting factor
- **Scalability**: Triangle count affects both vertex and fragment processing
- **Real-World Relevance**: Most performance issues stem from geometry complexity
- **Sensitivity**: Square root scaling provides good sensitivity across the range

### **Why Pixels Get 30% Weight**
- **Important but Secondary**: Fragment processing is significant but less often the bottleneck
- **Resolution Scaling**: Linear relationship with display resolution
- **Memory Bandwidth**: Higher resolution tests memory subsystem performance
- **Future Relevance**: Increasing importance with higher resolution displays

### **Why Complexity Gets 20% Weight**
- **Modifier Effect**: Complexity affects triangle distribution and size
- **Secondary Factor**: Less direct impact than triangle count or resolution
- **Fine-Tuning**: Provides granular control within each baseline
- **Realistic Scaling**: Linear relationship matches expected behavior

## Custom Configuration Impact

When using custom parameters, the impact calculation works the same way:

```bash
# Custom configuration example
--triangles 5000 --resolution 2560x1440 --complexity 10 --scale 0.5

# This would calculate:
pixelImpact = (2560 × 1440 × 0.5) / (1920 × 1080) = 0.89
vertexImpact = sqrt(5000) / 10 = 7.07
complexityImpact = 10 / 10 = 1.0

totalImpact = (7.07 × 0.5) + (0.89 × 0.3) + (1.0 × 0.2)
           = 3.54 + 0.27 + 0.2 = 4.01

Result: 4.01 ≥ 8.1 → "Very High Impact"
```

## Troubleshooting Impact Calculations

### **If Impact Seems Too Low**
- Check triangle count (should be ≥ 10 for meaningful impact)
- Verify resolution is not extremely low
- Ensure complexity is set appropriately (1-10)

### **If Impact Seems Too High**
- Consider reducing triangle count
- Lower resolution if appropriate
- Reduce complexity level
- Check for scaling factors that might amplify impact

### **Understanding Edge Cases**
- **Very Low Triangle Count**: Even with high resolution, impact may be low
- **Very High Resolution**: Even with low triangles, pixel impact dominates
- **Maximum Complexity**: Adds 20% to total impact regardless of other factors

This classification system provides a reliable, mathematically-based approach to understanding GPU workload intensity, making it easier to choose the right baseline configuration for your specific testing needs.
