<template>
  <div class="dual-line-chart">
    <div
      class="axis-y axis-y-left"
      :style="{ paddingTop: padding + 'px', paddingBottom: padding + 'px' }"
    >
      <span class="tick" :style="{ color: color1 }">{{ formatValue(max1) }}</span>
      <span class="tick" :style="{ color: color1 }">{{ formatValue(min1) }}</span>
    </div>
    <div class="plot" @mousemove="onPlotMove" @mouseleave="onPlotLeave">
      <svg
        class="chart-svg"
        :viewBox="`0 0 ${viewWidth} ${height}`"
        :style="{ height: height + 'px' }"
        preserveAspectRatio="none"
      >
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
        <path :d="linePath1" :stroke="color1" fill="none" :stroke-width="lineWidth" vector-effect="non-scaling-stroke" />
        <path :d="areaPath2" :fill="`url(#${gradientId2})`" />
        <path :d="linePath2" :stroke="color2" fill="none" :stroke-width="lineWidth" vector-effect="non-scaling-stroke" />
      </svg>
      <template v-if="hover">
        <div class="crosshair" :style="{ left: hover.xPct + '%' }"></div>
        <div
          v-for="(row, i) in hover.rows"
          :key="i"
          class="hover-dot"
          :style="{ left: row.xPct + '%', top: row.yPct + '%', background: row.color }"
        ></div>
        <div class="hover-tooltip" :style="tooltipStyle">
          <div class="tooltip-time">{{ hover.time }}</div>
          <div
            v-for="(row, i) in hover.rows"
            :key="i"
            class="tooltip-row"
            :style="{ color: row.color }"
          >{{ row.text }}</div>
        </div>
      </template>
    </div>
    <div
      class="axis-y axis-y-right"
      :style="{ paddingTop: padding + 'px', paddingBottom: padding + 'px' }"
    >
      <span class="tick" :style="{ color: color2 }">{{ formatValue(max2) }}</span>
      <span class="tick" :style="{ color: color2 }">{{ formatValue(min2) }}</span>
    </div>
    <div class="axis-x">
      <span>{{ xLabels[0] }}</span>
      <span>{{ xLabels[1] }}</span>
      <span>{{ xLabels[2] }}</span>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue';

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
  height: {
    type: Number,
    default: 80,
  },
  smooth: {
    type: [Boolean, String, Number],
    default: 20,
  },
  padding: {
    type: Number,
    default: 8,
  },
  lineWidth: {
    type: Number,
    default: 2,
  },
  // seconds per sample, used for the time mapping (e.g. "-60s … 0s")
  sampleInterval: {
    type: Number,
    default: 2,
  },
  // total width of the time axis in seconds. The axis always represents the
  // full window (default 60s = 30 samples × 2s polling), independent of how
  // much data is currently buffered; a partially filled buffer simply leaves
  // the left part of the axis without data.
  windowSeconds: {
    type: Number,
    default: 60,
  },
  // unit appended to the hover tooltip values (e.g. "RPM", "°C")
  unit1: {
    type: String,
    default: '',
  },
  unit2: {
    type: String,
    default: '',
  },
});

// Internal coordinate system for the SVG. The chart scales to fill the
// container width (viewBox + width="100%"), so this only defines the
// aspect ratio of the drawing surface.
const viewWidth = 600;

// Generate a unique ID for the gradient (per component instance)
const gradientId1 = `dlc1-${Math.random().toString(36).slice(2, 11)}`;
const gradientId2 = `dlc2-${Math.random().toString(36).slice(2, 11)}`;

// Normalize a series to its own min/max and map to SVG coordinates.
// A constant series (min === max) is drawn in the middle, not at the
// bottom, so a flat line is recognizable as "no variation".
const normalizeSeries = (series) => {
  if (!series || series.length === 0) return [];

  const min = Math.min(...series);
  const max = Math.max(...series);
  const range = max - min;

  const { height, padding, windowSeconds, sampleInterval } = props;
  const usableHeight = height - 2 * padding;
  const usableWidth = viewWidth - 2 * padding;
  const interval = sampleInterval || 2;
  const window = windowSeconds || 60;
  const n = series.length;

  return series.map((value, index) => {
    // Map samples onto the fixed time axis: the newest sample sits at the
    // right edge ("0s" = now), older ones step left by the polling interval.
    // A partially filled buffer simply leaves the left part without data.
    const age = (n - 1 - index) * interval;
    const x = padding + ((window - age) / window) * usableWidth;
    const normalized = range === 0 ? 0.5 : (value - min) / range;
    const y = padding + (1 - normalized) * usableHeight;
    return { x, y };
  });
};

// Generate a smooth SVG path through the points (cubic bezier through
// the sampled points, control points derived from neighbour direction).
const smoothPath = (points) => {
  if (!points || points.length < 2) return '';

  const smoothValue = typeof props.smooth === 'number' ? props.smooth / 100 : 0.2;

  let path = `M ${points[0].x} ${points[0].y}`;

  for (let i = 1; i < points.length; i++) {
    const prev = points[i - 1];
    const curr = points[i];
    const next = points[i + 1] || curr;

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

// Min/max of each series (for the value labels at the edges).
const min1 = computed(() => (props.series1 && props.series1.length ? Math.min(...props.series1) : null));
const max1 = computed(() => (props.series1 && props.series1.length ? Math.max(...props.series1) : null));
const min2 = computed(() => (props.series2 && props.series2.length ? Math.min(...props.series2) : null));
const max2 = computed(() => (props.series2 && props.series2.length ? Math.max(...props.series2) : null));

// Format a value for the axis labels: integers stay integers, otherwise
// one decimal place (e.g. RPM "720", temperature "27.5").
const formatValue = (v) => {
  if (v === null || v === undefined) return '–';
  return Number.isInteger(v) ? String(v) : v.toFixed(1);
};

// Time-axis labels: relative seconds across the fixed window. The axis always
// spans the full buffer window (default 60s), independent of how many samples
// are currently buffered, so the labels stay stable round numbers
// ("-60s … -30s … 0s") and never jump while the buffer fills.
const xLabels = computed(() => {
  const w = props.windowSeconds || 60;
  return [`-${w}s`, `-${w / 2}s`, '0s'];
});

// Hover interaction: map the cursor position back onto the time axis, snap to
// the nearest sample and show a crosshair, value dots and a tooltip with the
// exact readings at that point in time.
const hoverAge = ref(null); // seconds since "now" under the cursor; null = not hovering

const clamp = (v, lo, hi) => Math.min(hi, Math.max(lo, v));

const onPlotMove = (e) => {
  const rect = e.currentTarget.getBoundingClientRect();
  if (!rect.width) return;

  const { padding, windowSeconds } = props;
  const svgX = ((e.clientX - rect.left) / rect.width) * viewWidth;
  const usableWidth = viewWidth - 2 * padding;
  const frac = clamp((svgX - padding) / usableWidth, 0, 1);

  hoverAge.value = (1 - frac) * (windowSeconds || 60);
};

const onPlotLeave = () => {
  hoverAge.value = null;
};

const hover = computed(() => {
  if (hoverAge.value === null) return null;

  const { height, padding, windowSeconds, sampleInterval } = props;
  const usableHeight = height - 2 * padding;
  const usableWidth = viewWidth - 2 * padding;
  const window = windowSeconds || 60;
  const interval = sampleInterval || 2;

  const build = (series, color, unit) => {
    const n = series ? series.length : 0;
    if (!n) return null;

    const idx = clamp(Math.round(n - 1 - hoverAge.value / interval), 0, n - 1);
    const min = Math.min(...series);
    const max = Math.max(...series);
    const range = max - min;
    const normalized = range === 0 ? 0.5 : (series[idx] - min) / range;
    const age = (n - 1 - idx) * interval;

    return {
      color,
      text: `${formatValue(series[idx])}${unit ? ` ${unit}` : ''}`,
      xPct: ((padding + ((window - age) / window) * usableWidth) / viewWidth) * 100,
      yPct: ((padding + (1 - normalized) * usableHeight) / height) * 100,
      age,
    };
  };

  const rows = [build(props.series1, props.color1, props.unit1), build(props.series2, props.color2, props.unit2)].filter(Boolean);
  if (!rows.length) return null;

  const anchor = rows[0];
  return {
    rows,
    xPct: anchor.xPct,
    time: anchor.age === 0 ? '0s' : `-${anchor.age}s`,
  };
});

// The tooltip anchors at the crosshair and flips to the other side near the
// right edge so it never leaves the tile.
const tooltipStyle = computed(() => {
  if (!hover.value) return {};

  const x = hover.value.xPct;
  return {
    left: `${x}%`,
    transform: x > 55 ? 'translateX(calc(-100% + 6px))' : 'translateX(-6px)',
  };
});
</script>

<style scoped>
.dual-line-chart {
  display: grid;
  grid-template-columns: auto 1fr auto;
  grid-template-rows: auto auto;
  gap: 2px 6px;
  width: 100%;
}

.axis-y {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  font-size: 10px;
  line-height: 1.2;
  white-space: nowrap;
}

.axis-y-left {
  grid-column: 1;
  grid-row: 1;
  text-align: right;
}

.axis-y-right {
  grid-column: 3;
  grid-row: 1;
  text-align: left;
}

.plot {
  grid-column: 2;
  grid-row: 1;
  position: relative;
}

.chart-svg {
  display: block;
  width: 100%;
}

.crosshair {
  position: absolute;
  top: 0;
  bottom: 0;
  border-left: 1px solid currentColor;
  opacity: 0.35;
  pointer-events: none;
}

.hover-dot {
  position: absolute;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  box-shadow: 0 0 0 1.5px rgba(0, 0, 0, 0.35);
  pointer-events: none;
}

.hover-tooltip {
  position: absolute;
  top: 2px;
  z-index: 1;
  padding: 4px 8px;
  border-radius: 6px;
  background: rgba(18, 18, 18, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
  color: rgba(255, 255, 255, 0.92);
  font-size: 10px;
  line-height: 1.4;
  white-space: nowrap;
  pointer-events: none;
}

.tooltip-time {
  color: rgba(255, 255, 255, 0.6);
}

.axis-x {
  grid-column: 2;
  grid-row: 2;
  display: flex;
  justify-content: space-between;
  font-size: 10px;
  line-height: 1.2;
  opacity: 0.7;
}
</style>