This guide explains the output format when running baseline updates and performance tests in the Metal Performance Tracker tool. The tool uses a multi-iteration statistical approach for more accurate and reliable performance measurements.

## Baseline Configuration

```
Updating performance baseline...

Test Configuration: Ultra High Baseline
Parameters:
- Resolution: 7680x4320
- Triangle count: 4000
- Geometry complexity: 10/10
- Resolution scale: 1.0x

Running 100 iterations for statistical analysis...
Progress: 100% (100/100)
```

### **Explanation:**
**Updating performance baseline:** The operation being executed

**Test Configuration:** The name of the baseline being used

**Parameters:**
  - **Resolution:** The render target dimensions (width × height) 
  - **Triangle count:** Number of triangles being rendered
  - **Geometry complexity:** Complexity level from 1/10 to 10/10
  - **Resolution scale:** Scaling factor applied to the base resolution

## Baseline Results
```
============================================================
PERFORMANCE BASELINE COMPLETE
============================================================
Measurement Summary:
- Iterations: 100
- Device: AMD Radeon Pro 5300M
- Configuration: Ultra High Baseline

Statistical Analysis:
- Average: 33.058 ms
- Standard Deviation: 0.086 ms
- Range: 32.879 - 33.554 ms
- Median: 33.053 ms
- Coefficient of Variation: 0.3%
- Quality: Excellent
- Sample Count: 100

Stage Utilization:
- Average Vertex Utilization: 59.0% (SD: 31.4%)
- Average Fragment Utilization: 69.3% (SD: 31.7%)
- Average Total Utilization: 61.1% (SD: 26.6%)

Performance Impact: Very High Impact

============================================================
Baseline saved to: /path/to/project/Data/performance_baseline.json
Baseline updated successfully!
Program ended with exit code: 0
```

### **Explanation:**
**Measurement Summary:** 
  - **Iterations:** The
  - **Device:** The
  - **Configuration:** The

**Statistical Analysis**: 
  - **Average**: Average GPU execution time across all iterations
  - **Standard Deviation**: Measure of variability in the measurements
  - **Range**: Minimum and maximum values observed
  - **Median**: Middle value when all measurements are sorted
  - **Coefficient of Variation**: Quality indicator (<5% = Excellent, <10% = Good, <20% = Fair, ≥20% = Poor)
  - **Quality**: Categorical assessment based on coefficient of variation
  - **Sample Count**: Total number of measurements used

**Stage Utilization**: Statistical analysis of GPU utilization metrics
  - **Average Vertex Utilization**: Mean vertex shader utilization with standard deviation
  - **Average Fragment Utilization**: Mean fragment shader utilization with standard deviation
  - **Average Total Utilization**: Mean total GPU utilization with standard deviation

**Performance Impact:** The result of the baseline run

## Baseline Saving

```
==================================================
Baseline saved to: /path/to/project/Data/performance_baseline.json
Baseline updated successfully!
Program ended with exit code: 0
```

### **Explanation:**
- **Baseline saved to**: Full path where the baseline data was saved
- **Baseline updated successfully!**: Confirmation of successful save
- **Program ended with exit code**: Completion status

**Understanding the Save Process:**
- All baseline configurations use the same JSON file (`performance_baseline.json`)
- Each `--update-baseline` command overwrites the existing baseline file
- The file is saved to the project's `Data/` folder
- Exit code 0 indicates successful completion
- Non-zero exit codes indicate errors

## Logic
**Statistical Analysis:**
- **Measurement Summary**: Overview of the test run and device information
- **Statistical Analysis**: Detailed performance statistics with quality assessment
- **Performance Impact**: Calculated GPU workload classification based on actual results

**Performance Impact Categories:**
- **Low Impact**: Minimal GPU processing (impact score < 0.5)
- **Medium Impact**: Moderate GPU workload (impact score < 1.0)
- **High Impact**: Significant GPU processing (impact score < 2.0)
- **Very High Impact**: High GPU stress (impact score ≥ 2.0)

> **For a detailed explanation of how these categories are calculated, see the [Performance Impact Categories](Performance-Impact-Categories).**

## Key Metrics to Monitor

### For Performance Analysis:
1. **GPU Time**: Primary performance metric
2. **Total Utilization**: Overall GPU efficiency
3. **Memory Bandwidth**: Data transfer efficiency
4. **Cache Hit Rate**: Memory access efficiency

### For Regression Detection:
1. **GPU Time**: Used for baseline comparison
2. **Performance Impact**: Indicates expected workload level
3. **Stage Utilization**: Helps identify bottleneck types

### For Optimization:
1. **Vertex vs Fragment Utilization**: Identifies processing bottlenecks
2. **Cache Performance**: Indicates memory optimization opportunities
3. **Instructions Executed**: Shows computational complexity

## Performance Trends to Expect

### Resolution Scaling:
- GPU time increases roughly quadratically with pixel count
- Fragment shader utilization increases with higher resolutions
- Memory bandwidth requirements scale with resolution

### Triangle Count Scaling:
- GPU time increases with triangle count
- Vertex shader utilization increases with more geometry
- Cache performance may degrade with complex geometry

### Complexity Scaling:
- Higher complexity affects both vertex and fragment processing
- Smaller triangles (higher complexity) stress fragment shaders more
- Memory access patterns change with complexity levels

**The main [README](https://github.com/KelCodesStuff/Metal-Performance-Tracker/blob/main/README.md)**

**The documentation for [Apple Metal](https://github.com/KelCodesStuff/Metal-Performance-Tracker/blob/main/README.md)**
https://developer.apple.com/documentation/metal
