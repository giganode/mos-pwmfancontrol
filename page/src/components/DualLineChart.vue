<template>
  <svg :width="width" :height="height" class="dual-line-chart">
    <defs>
      <linearGradient :id="gradientId1" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" :stop-color="color1" stop-opacity="0.7" />
        <stop offset="50%" :stop-color="color1" stop-opacity="0.15" />
        <stop offset="100%" :stop-color="color1" stop-opacity="0" />
      </linearGradient>
      <linearGradient :id="gradientId2" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" :stop-color="color2" stop-opacity="0.7" />
        <stop offset="50%" :stop-color="color2" stop-opacity="0.15" />
        <stop offset="100%" :stop-color="color2" stop-opacity="0" />
      </linearGradient>
    </defs>
    <path :d="areaPath1" :fill="`url(#${gradientId1})`" />
    <path :d="linePath1" :stroke="color1" fill="none" :stroke-width="lineWidth" />
    <path :d="areaPath2" :fill="`url(#${gradientId2})`" />
    <path :d="linePath2" :stroke="color2" fill="none" :stroke-width="lineWidth" />
  </svg>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  series1: {
    type: Array,
    required: true,
  },
  series2: {
    type: Array,
    required: true,
  },
  color1: {
    type: String,
    default: '#2196f3',
  },
  color2: {
    type: String,
    default: '#fa0',
  },
  width: {
    type: Number,
    default: 300,
  },
  height: {
    type: Number,
    default: 60,
  },
  smooth: {
    type: [Boolean, String, Number],
    default: 20,
  },
  padding: {
    type: Number,
    default: 16,
  },
  lineWidth: {
    type: Number,
    default: 2,
  },
});

// Generate a unique ID for the gradient
const gradientId1 = `gradient1-${Math.random().toString(36).substr(2, 9)}`;
const gradientId2 = `gradient2-${Math.random().toString(36).substr(2, 9)}`;

// Normalize a series to its own min/max and map to SVG coordinates
const normalizeSeries = (series) => {
  if (!series || series.length === 0) return [];
  
  const min = Math.min(...series);
  const max = Math.max(...series);
  const range = max - min || 1; // Avoid division by zero
  
  const { width, height, padding } = props;
  const usableHeight = height - 2 * padding;
  const usableWidth = width - 2 * padding;
  
  return series.map((value, index) => {
    const x = padding + (index / (series.length - 1 || 1)) * usableWidth;
    const normalized = (value - min) / range;
    const y = padding + (1 - normalized) * usableHeight;
    return { x, y };
  });
};

// Generate a smooth SVG path through the points using Catmull-Rom to Bezier conversion
const smoothPath = (points) => {
  if (!points || points.length < 2) return '';
  
  const smoothValue = typeof props.smooth === 'number' ? props.smooth / 100 : 0.2;
  
  let path = `M ${points[0].x} ${points[0].y}`;
  
  for (let i = 1; i < points.length; i++) {
    const prev = points[i - 1];
    const curr = points[i];
    const next = points[i + 1] || curr;
    
    // Calculate control points for cubic bezier
    const cp1x = prev.x + (curr.x - prev.x) * smoothValue;
    const cp1y = prev.y + (curr.y - prev.y) * smoothValue;
    const cp2x = curr.x - (next.x - prev.x) * smoothValue;
    const cp2y = curr.y - (next.y - prev.y) * smoothValue;
    
    path += ` C ${cp1x} ${cp1y}, ${cp2x} ${cp2y}, ${curr.x} ${curr.y}`;
  }
  
  return path;
};

// Generate an area path (for the fill) - closes the path at the bottom
const areaPath = (points) => {
  if (!points || points.length < 2) return '';

  const linePath = smoothPath(points);
  const { height, padding } = props;

  // Close the path at the bottom
  return `${linePath} L ${points[points.length - 1].x} ${height - padding} L ${points[0].x} ${height - padding} Z`;
};

const points1 = computed(() => normalizeSeries(props.series1));
const points2 = computed(() => normalizeSeries(props.series2));

const linePath1 = computed(() => smoothPath(points1.value));
const linePath2 = computed(() => smoothPath(points2.value));

const areaPath1 = computed(() => areaPath(points1.value));
const areaPath2 = computed(() => areaPath(points2.value));
</script>

<style scoped>
.dual-line-chart {
  overflow: visible;
}
</style>