# Installation

### Option 1: Download Pre-built Binary (Recommended)
1. Go to the [Releases page](https://github.com/KelCodesStuff/Metal-Performance-Tester/releases)
2. Download the latest `Metal-Performance-Tester.zip`
3. Extract and run: `./Metal-Performance-Tester --help`

### Option 2: Build from Source
1. Clone the repository:
   ```bash
   git clone https://github.com/KelCodesStuff/Metal-Performance-Tester.git
   cd Metal-Performance-Tester
   ```
2. Open `Metal-Performance-Tester.xcodeproj` in Xcode
3. Build and run the project

# Usage

The Metal Performance Tester provides usage from both Xcode and the command-line.

### Xcode (Recommended)

The easiest way to use the tool is through Xcode's scheme selector:

1. **Open Project:** Open `Metal-Performance-Tester.xcodeproj` in Xcode
2. **Select Device:** Choose your target device
3. **Run Baseline:** Select a baseline scheme `Max-Graphics-Baseline` or `Max-Compute-Baseline` and run it to establish a baseline
4. **Run Test:** Select the corresponding test scheme `Max-Graphics-Test` or `Max-Compute-Test` and run it to see analysis results

### Command Line Interface

For CI/CD workflows, use the command-line interface:

```bash
# Show help and usage information
Metal-Performance-Tester --help

# Update graphics performance baseline (moderate configuration)
Metal-Performance-Tester --update-graphics-baseline --graphics-moderate

# Run graphics performance test against the baseline (moderate configuration)
Metal-Performance-Tester --run-graphics-test --graphics-moderate