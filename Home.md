# Metal Performance Tracker

## Welcome

Welcome to the Metal Performance Tracker documentation wiki! This wiki provides comprehensive guides for understanding, configuring, and using the Metal Performance Tracker for GPU performance testing.

## Core Concepts

### Baseline Configurations
The tool includes predefined baseline configurations for different testing scenarios:

| Baseline     | Resolution | Use Case                   | GPU Load  | Regression Sensitivity |
|--------------|------------|----------------------------|-----------|------------------------|
| **Low Res**  | 1280×720   | Mobile/low-end testing     | Medium    | Medium                 |
| **Simple**   | 1920×1080  | Basic functionality, CI/CD | Low       | Low                    |
| **Moderate** | 1920×1080  | Daily development testing  | High      | Medium                 |
| **Complex**  | 1920×1080  | Feature development        | High      | High                   |
| **Stress**   | 1920×1080  | Performance optimization   | Very High | Very High              |
| **High Res** | 3840×2160  | Display scaling testing    | Very High | High                   |

## Comprehensive Guides

### [Baseline Selection Guide](Baseline-Selection-Guide.md)
**Essential reading for choosing the right baseline configuration**

This guide helps you understand:
- When to use each baseline configuration
- GPU load characteristics of each baseline
- Regression sensitivity levels
- Strategic usage patterns for different scenarios
- Performance scaling examples
- Best practices for CI/CD integration

**Key Topics:**
- Detailed analysis of each baseline
- Development workflow recommendations
- CI/CD pipeline integration
- Device testing strategies
- Troubleshooting common issues

### [Regression Detection Thresholds](Regression-Detection-Thresholds.md)
**Understanding how different thresholds detect performance regressions**

This guide explains:
- Why different baselines use different thresholds
- How thresholds affect sensitivity and false positives
- Real-world examples of regression detection
- Practical implications for developers
- Threshold optimization strategies

**Key Topics:**
- Threshold breakdown (100x+, 10x+, 2x+, etc.)
- Workload characteristics and sensitivity
- False positive management
- Real-world regression scenarios
- CI/CD vs development vs optimization thresholds

## Advanced Topics

### Custom Configurations
- Creating custom test configurations
- Combining multiple parameters
- Performance impact estimation
- Custom baseline management

### Xcode Integration
- Setting up individual schemes
- Command-line argument configuration
- Working directory setup
- Automated testing workflows

### Performance Analysis
- Understanding GPU performance metrics
- Interpreting regression reports
- Performance scaling analysis
- Bottleneck identification

## Command Reference

### Basic Commands
```bash
# Update baseline
Metal-Performance-Tracker --update-baseline --simple

# Run performance test
Metal-Performance-Tracker --run-test --moderate

# Custom configuration
Metal-Performance-Tracker --update-baseline --triangles 5000 --resolution 2560x1440
```

### Preset Configurations
```bash
--simple          # Simple test (1 triangle, 1080p)
--moderate        # Moderate test (100 triangles, 1080p)
--complex         # Complex test (1000 triangles, 1080p)
--stress          # Stress test (10K triangles, 1080p)
--high-res        # High resolution (1K triangles, 4K)
--low-res         # Low resolution (100 triangles, 720p)
--custom          # Custom test (5K triangles, 2560x1440, complexity 10, scale 1.0x)
```

### Custom Parameters
```bash
--triangles N     # Number of triangles to render
--resolution WxH  # Render resolution (e.g., 1920x1080)
--complexity N    # Geometry complexity (1-10)
--scale N         # Resolution scale factor (0.5-4.0)
--threshold N     # Performance threshold percentage (0-100)
```

## Resources

### External Links
- [Metal Performance Shaders Framework](https://developer.apple.com/documentation/metalperformanceshaders)
- [Metal Performance Counters](https://developer.apple.com/documentation/metal/mtlcountersamplebuffer)
- [Xcode Schemes Documentation](https://developer.apple.com/documentation/xcode/managing-schemes)

### Related Projects
- [Metal Performance Shaders](https://developer.apple.com/metal/Metal-Performance-Shaders/)
- [Metal Compute Shaders](https://developer.apple.com/documentation/metal/compute_passes)

---

**Last Updated**: September 18, 2025  
**Version**: 1.0  
**Maintainer**: Kel Reid
