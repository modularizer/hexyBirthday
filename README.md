# 🎂 Hexy Birthday Paradox Calculator

An interactive web calculator for exploring the birthday paradox with hex identifiers. Calculate collision probabilities, determine required hex lengths, or find the number of samples needed for a given collision probability.

## Features

- **Interactive Calculator**: Enter any 2 of 3 values (hex length, number of samples, collision percentage) and automatically calculate the third
- **2D Graph Visualization**: When only one value is entered, see a beautiful chart showing the relationship between the other two variables
- **Interactive Charts**: 
  - Zoom with mouse wheel or pinch
  - Pan by clicking and dragging (hold Shift for pan mode)
  - Box select to zoom into specific regions
  - Double-click or use Reset button to restore original view
- **Smart Input Handling**:
  - All inputs are always editable
  - Computed values shown in gray/italic
  - User-entered values shown in black
  - Number of samples automatically formatted with commas
- **URL Sharing**: Share your calculations via URL parameters (only user-entered values are included)
- **Conservative Rounding**: All computed values are rounded up to ensure safety margins

## How to Use

1. **Open** `index.html` in your web browser
2. **Enter values** in any two of the three input fields:
   - **Hex Length**: Number of hex characters (e.g., 8)
   - **Number of Samples**: Number of hashes/values generated (e.g., 77,163)
   - **Collision Percentage**: Probability of at least one collision (e.g., 50%)
3. The third value will be **automatically calculated** and displayed
4. If you enter only one value, a **2D graph** will show the relationship between the other two
5. If you enter all three values, the **oldest input** will be recalculated based on the two most recent

## The Birthday Paradox Formula

The calculator uses the birthday paradox formula:

```
P ≈ 1 - e^(-n²/(2×N))
```

Where:
- **P** = Collision probability
- **n** = Number of samples (hashes/values generated)
- **N** = Total possible values = 16^L (where L is hex length)

For hex strings, the total number of possible values is 16 raised to the power of the hex length.

## Acceptable Collision Percentages

Different applications have different tolerance levels:

- **< 0.0001%** (1 in 1M) - Cryptographic/security applications (hash functions, password hashing, digital signatures)
- **< 0.01%** (1 in 10K) - Data integrity/checksums (file verification, data deduplication)
- **< 1%** - General-purpose hashing (hash tables, caching, load balancing)
- **< 10%** - Non-critical applications (analytics, sampling, approximate matching)

**Note**: 50% is the theoretical threshold where collisions become likely (birthday paradox). For most production systems, aim for < 1%.

## Default Behavior

When all input fields are cleared, the collision percentage automatically defaults to **0.0001%** (suitable for cryptographic/security applications).

## Technical Details

- Pure HTML/CSS/JavaScript - no build process required
- Uses [Chart.js](https://www.chartjs.org/) for graph visualization
- Uses [chartjs-plugin-zoom](https://github.com/chartjs/chartjs-plugin-zoom) for interactive chart features
- Responsive design that works on desktop and mobile

## License

Free to use and modify.

