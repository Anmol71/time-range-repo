# Time Range Merger

A Node.js module that merges discontinuous time ranges within a given threshold.

## Installation

```bash
npm install
```

## Usage

```javascript
const { mergeTimeRanges } = require('./index.js');

const ranges = [
  [1000, 2000],
  [2500, 4000],
  [3900, 4100],
  [8000, 9000],
  [9050, 9500]
];
const threshold = 200;

const result = mergeTimeRanges(ranges, threshold);
console.log(result);
// Output: [[1000, 2000], [2500, 4100], [8000, 9500]]
```

## API

### `mergeTimeRanges(ranges, threshold)`

Merges discontinuous time ranges within a given threshold.

#### Parameters

- `ranges` (Array<[number, number]>): Array of [start, end) ranges (unsorted, may overlap)
- `threshold` (number): Max gap (in ms) allowed between ranges to still be merged

#### Returns

- (Array<[number, number]>): Sorted, non-overlapping merged ranges

## Testing

Run the test file:

```bash
npm test
```

## Algorithm

1. Sort ranges by start time
2. Initialize result with first range
3. For each subsequent range:
   - If gap with last merged range ≤ threshold, merge them
   - Otherwise, add as new range
4. Return merged ranges

## Time Complexity

O(n log n) due to sorting, where n is the number of ranges.

## Space Complexity

O(n) for storing the merged ranges.