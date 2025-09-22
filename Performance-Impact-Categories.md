The Performance Impact Categories are a classification system that automatically calculates the relative GPU workload intensity based on actual performance results from multi-iteration statistical analysis. This provides users with accurate, real-time assessment of how demanding a particular baseline is on their GPU after the test has been executed with statistical reliability.

## How It Works

The system uses a **weighted mathematical formula** that combines actual GPU performance metrics from multi-iteration statistical analysis to calculate an `impactScore`. The performance impact is calculated using the **average values** from multiple iterations (typically 100 for baseline creation, 20 for testing):

```swift
impactScore = (averageGpuTimeMs / 10.0) * 0.4 +           // 40% weight - average execution time
              (totalUtilization / 100.0) * 0.3 +    // 30% weight - GPU utilization  
              (memoryBandwidth / 50.0) * 0.2 +      // 20% weight - memory bandwidth
              (instructionsExecuted / 1000.0) * 0.1 // 10% weight - instruction count
```

**Multi-Iteration Benefits:**
- **Average GPU Time**: Uses mean value from multiple iterations for more reliable impact calculation
- **Statistical Reliability**: Reduces impact of measurement variability and outliers
- **Quality Assessment**: Ensures impact calculation is based on statistically reliable measurements
- **Consistent Results**: Provides more stable impact classification across different runs

### The Four Components

#### 1. GPU Time Impact (40% weight)
Execution time is the primary indicator of GPU workload intensity.

- **Based on**: Average GPU execution time in milliseconds from multiple iterations
- **Formula**: `averageGpuTimeMs / 10.0` (normalized to 10ms baseline)
- **Why 40%**: Average execution time directly reflects overall GPU workload with statistical reliability
- **Scaling**: Linear relationship with processing time, more stable with multi-iteration approach

**Examples (Average Values from Multi-Iteration Analysis):**
- 0.05 ms average: `0.05 / 10.0 = 0.005` (Low Impact baseline)
- 0.7 ms average: `0.7 / 10.0 = 0.07` (Moderate baseline)
- 5.7 ms average: `5.7 / 10.0 = 0.57` (Complex baseline)
- 16.0 ms average: `16.0 / 10.0 = 1.6` (High Res baseline)
- 35.0 ms average: `35.0 / 10.0 = 3.5` (Ultra High Res baseline)

#### 2. Utilization Impact (30% weight)
GPU utilization indicates how efficiently the GPU is being used.

- **Based on**: Total GPU utilization percentage from final iteration
- **Formula**: `totalUtilization / 100.0`
- **Why 30%**: High utilization indicates intensive GPU usage
- **Scaling**: Linear relationship with utilization percentage, stable across iterations

**Examples (From Multi-Iteration Analysis):**
- 58.7% utilization: `58.7 / 100.0 = 0.587` (Low baseline)
- 64.8% utilization: `64.8 / 100.0 = 0.648` (Moderate baseline)
- 67.8% utilization: `67.8 / 100.0 = 0.678` (Complex baseline)
- 61.1% utilization: `61.1 / 100.0 = 0.611` (Ultra High Res baseline)

#### 3. Memory Bandwidth Impact (20% weight)
Memory bandwidth indicates data transfer efficiency and memory subsystem stress.

- **Based on**: Memory bandwidth in MB/s from final iteration
- **Formula**: `memoryBandwidth / 50.0` (normalized to 50 MB/s baseline)
- **Why 20%**: Memory bandwidth affects overall performance
- **Scaling**: Linear relationship with bandwidth, consistent across iterations

**Examples (From Multi-Iteration Analysis):**
- 1.0 MB/s: `1.0 / 50.0 = 0.02` (Low baseline)
- 6.5 MB/s: `6.5 / 50.0 = 0.13` (High Res baseline)
- 50.0 MB/s: `50.0 / 50.0 = 1.0` (Complex baseline)
- 92.7 MB/s: `92.7 / 50.0 = 1.854` (Ultra High Res baseline)

#### 4. Instructions Impact (10% weight)
Instruction count provides insight into computational complexity.

- **Based on**: Number of instructions executed from final iteration
- **Formula**: `instructionsExecuted / 1000.0` (normalized to 1000 instructions baseline)
- **Why 10%**: Instruction count affects processing complexity
- **Scaling**: Linear relationship with instruction count, consistent across iterations

**Examples (From Multi-Iteration Analysis):**
- 1000 instructions: `1000 / 1000.0 = 1.0` (All baselines typically use 1000 instructions)
- 5000 instructions: `5000 / 1000.0 = 5.0` (Complex workloads)
- 10000 instructions: `10000 / 1000.0 = 10.0` (Ultra-high complexity workloads)

## Category Breakdown

### Low Impact (`impactScore < 0.5`)

**Characteristics:**
- Minimal GPU processing with excellent statistical reliability
- Fast average execution times (~0.05 ms across 100 iterations)
- Perfect for mobile/low-end testing with consistent measurements
- Ideal for CI/CD pipelines with excellent quality rating (<5% CV)
- Low false positive rate due to statistical reliability

**Example Results:**
- Low Resolution baseline with excellent quality rating and consistent measurements

**Calculation Example (Multi-Iteration Analysis):**
```
Low Resolution Baseline Results (100 iterations):
Average GPU Time: 0.049 ms (Excellent quality, <5% CV)
Total Utilization: 58.7%
Memory Bandwidth: 1.0 MB/s
Instructions Executed: 1000

gpuTimeImpact = 0.049 / 10.0 = 0.0049
utilizationImpact = 58.7 / 100.0 = 0.587
bandwidthImpact = 1.0 / 50.0 = 0.02
instructionImpact = 1000 / 1000.0 = 1.0

impactScore = (0.0049 × 0.4) + (0.587 × 0.3) + (0.02 × 0.2) + (1.0 × 0.1)
           = 0.002 + 0.176 + 0.004 + 0.1 = 0.282

Result: 0.282 < 0.5 → "Low Impact"
```

### Medium Impact (`impactScore < 1.0`)

**Characteristics:**
- Balanced GPU workload with good statistical reliability
- Good for daily development testing with reliable baseline
- Represents typical desktop applications with consistent measurements
- Average execution times ~0.7-1.0 ms across 100 iterations
- Moderate sensitivity to regressions with statistical comparison

**Example Results:**
- Moderate baseline with good quality rating and reliable statistical baseline

**Calculation Example (Multi-Iteration Analysis):**
```
Moderate Baseline Results (100 iterations):
Average GPU Time: 0.985 ms (Good quality, <10% CV)
Total Utilization: 64.8%
Memory Bandwidth: 1.0 MB/s
Instructions Executed: 1000

gpuTimeImpact = 0.985 / 10.0 = 0.0985
utilizationImpact = 64.8 / 100.0 = 0.648
bandwidthImpact = 1.0 / 50.0 = 0.02
instructionImpact = 1000 / 1000.0 = 1.0

impactScore = (0.0985 × 0.4) + (0.648 × 0.3) + (0.02 × 0.2) + (1.0 × 0.1)
           = 0.039 + 0.194 + 0.004 + 0.1 = 0.337

Result: 0.337 < 1.0 → "Medium Impact"
```

### High Impact (`impactScore < 2.0`)

**Characteristics:**
- Significant GPU processing with comprehensive statistical analysis
- Tests geometry-heavy workloads with robust baseline
- Good for feature development with quality assessment
- Average execution times ~5-20 ms across 100 iterations
- High sensitivity to performance changes with statistical comparison

**Example Results:**
- Complex/High Res baseline with good quality rating and comprehensive statistical analysis

**Calculation Example (Multi-Iteration Analysis):**
```
High Resolution Baseline Results (100 iterations):
Average GPU Time: 16.706 ms (Good-Fair quality, <15% CV)
Total Utilization: 67.8%
Memory Bandwidth: 6.5 MB/s
Instructions Executed: 1000

gpuTimeImpact = 16.706 / 10.0 = 1.6706
utilizationImpact = 67.8 / 100.0 = 0.678
bandwidthImpact = 6.5 / 50.0 = 0.13
instructionImpact = 1000 / 1000.0 = 1.0

impactScore = (1.6706 × 0.4) + (0.678 × 0.3) + (0.13 × 0.2) + (1.0 × 0.1)
           = 0.668 + 0.203 + 0.026 + 0.1 = 0.997

Result: 0.997 < 2.0 → "High Impact"
```

### Very High Impact (`impactScore ≥ 2.0`)

**Characteristics:**
- High GPU stress with comprehensive statistical analysis
- Tests ultra-high resolution displays with robust baseline
- Memory bandwidth intensive with quality assessment
- Average execution times ~30-35 ms across 100 iterations
- Very high sensitivity to all types of changes with statistical comparison

**Example Results:**
- Ultra High Resolution baseline with excellent quality rating and comprehensive statistical analysis

**Calculation Example (Multi-Iteration Analysis):**
```
Ultra High Resolution Baseline Results (100 iterations):
Average GPU Time: 33.157 ms (Excellent quality, <0.2% CV)
Total Utilization: 61.1%
Memory Bandwidth: 92.7 MB/s
Instructions Executed: 1000

gpuTimeImpact = 33.157 / 10.0 = 3.3157
utilizationImpact = 61.1 / 100.0 = 0.611
bandwidthImpact = 92.7 / 50.0 = 1.854
instructionImpact = 1000 / 1000.0 = 1.0

impactScore = (3.3157 × 0.4) + (0.611 × 0.3) + (1.854 × 0.2) + (1.0 × 0.1)
           = 1.326 + 0.183 + 0.371 + 0.1 = 1.980

Result: 1.980 < 2.0 → "High Impact" (Note: This may vary based on actual utilization values)
```

## Threshold Design Logic

The thresholds are carefully chosen based on:

### **Mathematical Separation**
- **0.5**: Clear separation between minimal and moderate workloads
- **1.0**: Distinguishes typical desktop from heavy processing
- **2.0**: Separates heavy processing from very high stress workloads

### **Real-World Performance Characteristics (Multi-Iteration Averages)**
- **Low Impact**: Sub-millisecond average execution times with excellent quality rating
- **Medium Impact**: 1-2 millisecond average execution times with good quality rating
- **High Impact**: 5-20 millisecond average execution times with good-fair quality rating
- **Very High Impact**: 30+ millisecond average execution times with fair quality rating

### **Regression Detection Sensitivity**
- **Lower Impact**: Less sensitive to small changes, but with excellent statistical reliability
- **Higher Impact**: More sensitive to performance variations with comprehensive statistical analysis
- **Very High Impact**: Maximum sensitivity for catching all regressions with robust statistical baseline

### **Statistical Reliability Integration**
- **Quality Rating**: Each impact category includes quality assessment based on coefficient of variation
- **Multi-Iteration Approach**: All thresholds based on average values from 100 iterations
- **Statistical Comparison**: Impact classification supports robust regression detection methods

## Weighting Rationale

### **Why GPU Time Gets 40% Weight**
- **Primary Indicator**: Average execution time directly reflects overall GPU workload with statistical reliability
- **Real Performance**: Based on actual measured performance from multi-iteration analysis, not theoretical estimates
- **Scalability**: Linear relationship with processing complexity, more stable with statistical averaging
- **Sensitivity**: Provides good sensitivity across the full range of workloads with quality assessment

### **Why Utilization Gets 30% Weight**
- **Efficiency Indicator**: Shows how efficiently the GPU is being used consistently across iterations
- **Resource Usage**: High utilization indicates intensive GPU usage with statistical reliability
- **Performance Insight**: Helps identify GPU bottleneck situations with quality assessment
- **Real-Time Feedback**: Reflects actual GPU state during execution with multi-iteration stability

### **Why Memory Bandwidth Gets 20% Weight**
- **Memory Subsystem**: Tests memory transfer efficiency and bandwidth stress with statistical analysis
- **Performance Factor**: Memory bandwidth affects overall performance with consistent measurements
- **Bottleneck Detection**: Helps identify memory-related performance issues with quality assessment
- **Scalability**: Linear relationship with data transfer requirements, stable across iterations

### **Why Instructions Get 10% Weight**
- **Computational Complexity**: Provides insight into processing complexity with consistent measurement
- **Instruction Count**: Reflects the amount of work being performed with statistical reliability
- **Fine-Grained Analysis**: Helps understand computational intensity with quality assessment
- **Secondary Factor**: Less critical than time and utilization metrics, but provides additional insight

## Key Benefits of Multi-Iteration Result-Based Calculation

### **Accuracy**
- **Real Performance**: Based on actual GPU execution results from multiple iterations
- **Statistical Reliability**: Uses average values from 100 iterations for baseline creation
- **Dynamic Assessment**: Reflects current system state and conditions with quality assessment
- **No Assumptions**: No theoretical estimates or configuration-based predictions

### **Reliability**
- **Consistent Metrics**: Uses standardized performance measurements with statistical analysis
- **Quality Assessment**: Coefficient of variation indicates measurement reliability
- **System-Aware**: Accounts for actual hardware capabilities and current load with statistical baseline
- **Reproducible**: Same calculation method across different systems with quality rating

### **Usefulness**
- **Immediate Feedback**: Users see actual performance impact after multi-iteration statistical analysis
- **System-Specific**: Results reflect the specific GPU and system being tested with quality assessment
- **Performance Insight**: Helps understand real workload characteristics with statistical reliability
- **Regression Detection**: Statistical comparison methods provide robust baseline for regression detection

### **Statistical Benefits**
- **Reduced Variability**: Multiple iterations reduce impact of measurement noise and outliers
- **Quality Rating**: Coefficient of variation provides assessment of measurement reliability
- **Robust Baselines**: Statistical analysis creates more reliable baselines for regression detection
- **Confidence Assessment**: Quality ratings help users understand measurement reliability

This multi-iteration result-based classification system provides accurate, statistically reliable assessment of GPU workload intensity, making it easier to understand the actual performance impact of different test configurations on your specific hardware with confidence in measurement quality.
