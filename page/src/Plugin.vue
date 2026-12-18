<template>
  <div>
    <h2 class="mb-4">{{ $t('plugin_pwmfancontrol.title') }}</h2>

    <v-skeleton-loader v-if="loading" :loading="true" type="card" />

    <div v-else style="margin-bottom: 80px">
      <!-- Status Card -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-fan</v-icon>
          <span>{{ $t('plugin_pwmfancontrol.status') }}</span>
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" md="3">
              <span class="text-subtitle-1 font-weight-medium">
                {{ $t('plugin_pwmfancontrol.version') }} {{ status.version || '-' }}
              </span>
            </v-col>
            <v-col cols="12" md="3">
              <v-chip size="small" variant="tonal" :color="status.running ? 'green' : 'grey'">
                <v-icon start size="small">{{ status.running ? 'mdi-play-circle' : 'mdi-stop-circle-outline' }}</v-icon>
                {{ status.running ? $t('plugin_pwmfancontrol.running') : $t('plugin_pwmfancontrol.not_running') }}
              </v-chip>
              <span v-if="status.running && status.pid" class="text-caption ml-2">PID {{ status.pid }}</span>
            </v-col>
            <v-col cols="12" md="3">
              <span class="text-subtitle-1 font-weight-medium">
                {{ $t('plugin_pwmfancontrol.config_file') }}:
                {{ status.config_exists ? $t('plugin_pwmfancontrol.config_exists') : $t('plugin_pwmfancontrol.config_missing') }}
              </span>
            </v-col>
            <v-col cols="12" md="auto" class="d-flex ga-2 flex-wrap">
              <v-btn
                v-if="!status.running"
                size="small" color="primary" variant="tonal"
                :loading="starting"
                @click="doStart"
              >
                <v-icon start>mdi-play</v-icon>
                {{ $t('plugin_pwmfancontrol.start') }}
              </v-btn>
              <v-btn
                v-if="status.running"
                size="small" color="error" variant="tonal"
                :loading="stopping"
                @click="doStop"
              >
                <v-icon start>mdi-stop</v-icon>
                {{ $t('plugin_pwmfancontrol.stop') }}
              </v-btn>
              <v-btn
                v-if="status.running"
                size="small" color="secondary" variant="tonal"
                :loading="restarting"
                @click="doRestart"
              >
                <v-icon start>mdi-sync</v-icon>
                {{ $t('plugin_pwmfancontrol.restart') }}
              </v-btn>
            </v-col>
          </v-row>
          <v-alert
            v-if="status.running && status.analysis"
            type="info"
            variant="tonal"
            density="compact"
            class="mt-3"
          >
            {{ $t('plugin_pwmfancontrol.analyzing') }}
          </v-alert>
        </v-card-text>
      </v-card>

      <!-- Settings Card -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-cog</v-icon>
          <span>{{ $t('plugin_pwmfancontrol.settings') }}</span>
        </v-card-title>
        <v-card-text>
          <v-switch
            v-model="settings.auto_start"
            :label="$t('plugin_pwmfancontrol.auto_start')"
            inset color="green" hide-details
          />
          <v-btn color="primary" class="mt-4" @click="saveSettings" :loading="saving">
            <v-icon start>mdi-content-save</v-icon>
            {{ $t('plugin_pwmfancontrol.save_settings') }}
          </v-btn>
        </v-card-text>
      </v-card>

      <!-- Live Data Card -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-speedometer</v-icon>
          <span>{{ $t('plugin_pwmfancontrol.live_data') }}</span>
          <v-spacer />
          <v-btn
            size="small" variant="text" icon="mdi-refresh"
            :loading="stateLoading"
            @click="fetchState"
          />
        </v-card-title>
        <v-card-text>
          <div v-if="stateError" class="text-subtitle-2 text-medium-emphasis">
            {{ stateError }}
          </div>
          <div v-else>
            <div v-if="fanCount === 0" class="text-center text-medium-emphasis">
              {{ $t('plugin_pwmfancontrol.no_fans') }}
            </div>
            <div v-else class="fan-grid">
              <div v-for="(fan, id) in state.fans" :key="id" class="fan-tile">
                <div class="d-flex align-center">
                  <span class="text-subtitle-2 text-truncate">{{ fan.label || id }}</span>
                  <v-spacer />
                  <span class="text-body-2 text-no-wrap">
                    {{ formatRpm(fan) }} RPM
                    <span class="text-medium-emphasis">·</span>
                    {{ formatPwm(fan) }}
                    <span class="text-medium-emphasis">·</span>
                    {{ getFanTemp(id) }}
                  </span>
                </div>
                <DualLineChart
                  :series1="history.fans[id] || []"
                  :series2="getFanSensorHistory(id)"
                  color1="#2196f3"
                  color2="#fa0"
                  :height="70"
                  :smooth="20"
                  :padding="8"
                  :line-width="2"
                  unit1="RPM"
                  unit2="°C"
                />
                <div class="text-caption text-medium-emphasis text-truncate">
                  {{ $t('plugin_pwmfancontrol.curve') }}: {{ fan.config?.curve || '-' }}
                </div>
              </div>
            </div>
          </div>
        </v-card-text>
      </v-card>

      <!-- Config Card -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-file-edit-outline</v-icon>
          <span>{{ $t('plugin_pwmfancontrol.config') }}</span>
          <v-spacer />
          <v-chip size="small" variant="tonal">{{ configPath }}</v-chip>
        </v-card-title>
        <v-card-text>
          <div class="text-subtitle-2 text-medium-emphasis mb-2">
            {{ $t('plugin_pwmfancontrol.config_hint') }}
          </div>
          <v-progress-circular v-if="loadingConfig" size="20" indeterminate color="secondary" class="mb-2" />
          <div ref="configEditor" class="config-editor"></div>
          <div class="d-flex ga-2 mt-4">
            <v-btn color="primary" @click="saveConfig" :loading="savingConfig">
              <v-icon start>mdi-content-save</v-icon>
              {{ $t('plugin_pwmfancontrol.save_config') }}
            </v-btn>
            <v-btn variant="tonal" color="secondary" @click="fetchConfig" :loading="loadingConfig">
              <v-icon start>mdi-refresh</v-icon>
              {{ $t('plugin_pwmfancontrol.reload_config') }}
            </v-btn>
          </div>
        </v-card-text>
      </v-card>

      <!-- Tools Card -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-tools</v-icon>
          <span>{{ $t('plugin_pwmfancontrol.tools') }}</span>
        </v-card-title>
        <v-card-text>
          <div class="d-flex ga-2 flex-wrap">
            <v-btn variant="tonal" color="primary" @click="openToolDialog('detect')">
              <v-icon start>mdi-magnify</v-icon>
              {{ $t('plugin_pwmfancontrol.detect_hardware') }}
            </v-btn>
            <v-btn variant="tonal" color="secondary" @click="openToolDialog('validate')">
              <v-icon start>mdi-check-circle-outline</v-icon>
              {{ $t('plugin_pwmfancontrol.validate_config') }}
            </v-btn>
          </div>
        </v-card-text>
      </v-card>
    </div>

    <!-- Tool Output Dialog -->
    <v-dialog v-model="toolDialog" max-width="900" scrollable>
      <v-card>
        <v-card-title class="d-flex align-center">
          <span>{{ toolMode === 'detect' ? $t('plugin_pwmfancontrol.detect_hardware') : $t('plugin_pwmfancontrol.validate_config') }}</span>
          <v-spacer />
          <v-btn size="small" variant="text" icon="mdi-content-copy" @click="copyToolOutput" />
          <v-btn size="small" variant="text" icon="mdi-refresh" :loading="toolLoading" @click="runTool" />
        </v-card-title>
        <v-card-text>
          <pre class="tool-output">{{ toolOutput }}</pre>
        </v-card-text>
        <v-divider />
        <v-card-actions class="justify-end">
          <v-btn color="onPrimary" @click="toolDialog = false">{{ $t('plugin_pwmfancontrol.close') }}</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Overlay -->
    <v-overlay :model-value="overlay" class="align-center justify-center">
      <v-progress-circular color="onPrimary" size="64" indeterminate />
    </v-overlay>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onUnmounted, watch, nextTick, getCurrentInstance } from 'vue';
import { useTheme } from 'vuetify';
import { EditorView, basicSetup } from 'codemirror';
import { EditorState } from '@codemirror/state';
import { yaml } from '@codemirror/lang-yaml';
import { oneDark } from '@codemirror/theme-one-dark';
import DualLineChart from './components/DualLineChart.vue';

const PLUGIN_NAME = 'pwmfancontrol';
// Persistent plugin dir on the USB stick (MOS runs from RAM; /etc is volatile)
const CONFIG_PATH = '/boot/optional/plugins/pwmfancontrol/fan2go.yaml';

const instance = getCurrentInstance();
const t = (key) => instance?.appContext?.config?.globalProperties?.$t(key) ?? key;

const loading = ref(true);
const saving = ref(false);
const savingConfig = ref(false);
const starting = ref(false);
const stopping = ref(false);
const restarting = ref(false);
const overlay = ref(false);
const loadingConfig = ref(false);
const stateLoading = ref(false);
const toolDialog = ref(false);
const toolLoading = ref(false);
const toolMode = ref('detect');
const toolOutput = ref('');

const status = reactive({
  running: false,
  pid: null,
  version: '',
  config_exists: false,
  analysis: false,
});

const settings = reactive({
  auto_start: false,
});

const state = reactive({
  fans: {},
  sensors: {},
  curves: {},
});

// Rolling history buffer for the live charts (ephemeral, client-side only).
// Each fan/sensor gets an array of the last N samples.
const HISTORY_LENGTH = 30; // 30 samples x 2 s = 60 s
const history = reactive({
  fans: {},   // { [id]: number[] } - RPM history
  sensors: {}, // { [id]: number[] } - temperature history (in °C)
});

const stateError = ref('');
const configContent = ref('');
const configPath = CONFIG_PATH;
const configEditor = ref(null);

const theme = useTheme();
let configEditorView = null;

let statusInterval = null;
let stateInterval = null;

const fanCount = computed(() => Object.keys(state.fans).length);

const getAuthHeaders = () => ({
  Authorization: 'Bearer ' + localStorage.getItem('authToken'),
});

const query = async (args, timeout = 10, parseJson = false) => {
  const res = await fetch('/api/v1/mos/plugins/query', {
    method: 'POST',
    headers: {
      ...getAuthHeaders(),
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      command: 'fan2go_ctl',
      args,
      timeout,
      parse_json: parseJson,
    }),
  });
  if (!res.ok) {
    throw new Error('Query failed with status ' + res.status);
  }
  return res.json();
};

const formatRpm = (fan) => {
  if (fan.rpm !== undefined && fan.rpm !== null) return fan.rpm;
  if (fan.rpmMovingAvg !== undefined && fan.rpmMovingAvg !== null) return Math.round(fan.rpmMovingAvg);
  return '-';
};

const formatPwm = (fan) => {
  if (fan.pwm === undefined || fan.pwm === null) return '-';
  return Math.round((fan.pwm / 255) * 100) + ' %';
};

const formatTemp = (sensor) => {
  const value = sensor.movingAvg ?? sensor.value;
  if (value === undefined || value === null) return '-';
  return (value / 1000).toFixed(1) + ' °C';
};

// Get the sensor ID that drives a fan (via its curve)
const getFanSensor = (fanId) => {
  const fan = state.fans[fanId];
  if (!fan || !fan.config || !fan.config.curve) return null;

  const curveId = fan.config.curve;
  const curve = state.curves[curveId];
  if (!curve || !curve.config) return null;

  // The curve config has a type-specific key (linear, staircase, pid, function)
  const types = ['linear', 'staircase', 'pid', 'function'];
  for (const type of types) {
    if (curve.config[type] && curve.config[type].sensor) {
      return curve.config[type].sensor;
    }
  }
  return null;
};

// Get the current temperature of the sensor that drives a fan
const getFanTemp = (fanId) => {
  const sensorId = getFanSensor(fanId);
  if (!sensorId) return '-';

  const sensor = state.sensors[sensorId];
  if (!sensor) return '-';

  return formatTemp(sensor);
};

// Get the temperature history for the sensor that drives a fan
const getFanSensorHistory = (fanId) => {
  const sensorId = getFanSensor(fanId);
  if (!sensorId) return [];
  return history.sensors[sensorId] || [];
};

const fetchStatus = async () => {
  try {
    const data = await query(['status'], 10, true);
    if (data.success && data.output && typeof data.output === 'object') {
      status.running = data.output.running === true;
      status.pid = data.output.pid ?? null;
      status.version = data.output.version || '';
      status.config_exists = data.output.config_exists === true;
      status.analysis = data.output.analysis === true;
    }
  } catch (e) {
    console.error('Failed to fetch status:', e);
  }
};

const fetchState = async () => {
  stateLoading.value = true;
  try {
    const data = await query(['state'], 10, true);
    if (data.success && data.output && typeof data.output === 'object' && !data.output.error) {
      stateError.value = '';
      state.fans = data.output.fans || {};
      state.sensors = data.output.sensors || {};
      state.curves = data.output.curves || {};
      pushHistory();
    } else {
      stateError.value = t('plugin_pwmfancontrol.api_unreachable');
      state.fans = {};
      state.sensors = {};
      state.curves = {};
    }
  } catch (e) {
    stateError.value = t('plugin_pwmfancontrol.api_unreachable');
  } finally {
    stateLoading.value = false;
  }
};

// Push current values into the rolling history buffer.
// For fans: RPM (or rpmMovingAvg as fallback).
// For sensors: temperature in °C (movingAvg or value, divided by 1000).
const pushHistory = () => {
  for (const [id, fan] of Object.entries(state.fans)) {
    if (!history.fans[id]) history.fans[id] = [];
    const rpm = fan.rpm ?? fan.rpmMovingAvg ?? 0;
    history.fans[id].push(rpm);
    if (history.fans[id].length > HISTORY_LENGTH) {
      history.fans[id].shift();
    }
  }
  for (const [id, sensor] of Object.entries(state.sensors)) {
    if (!history.sensors[id]) history.sensors[id] = [];
    const temp = (sensor.movingAvg ?? sensor.value ?? 0) / 1000;
    history.sensors[id].push(temp);
    if (history.sensors[id].length > HISTORY_LENGTH) {
      history.sensors[id].shift();
    }
  }
};

const refreshAll = async () => {
  await fetchStatus();
  await fetchState();
};

const doStart = async () => {
  starting.value = true;
  try {
    const data = await query(['start'], 30, false);
    if (!data.success && data.output) {
      // Output contains the last log lines of fan2go
      alert(String(data.output));
    }
  } catch (e) {
    console.error('Failed to start:', e);
  } finally {
    await refreshAll();
    starting.value = false;
  }
};

const doStop = async () => {
  stopping.value = true;
  try {
    await query(['stop'], 30, false);
  } catch (e) {
    console.error('Failed to stop:', e);
  } finally {
    await refreshAll();
    stopping.value = false;
  }
};

const doRestart = async () => {
  restarting.value = true;
  try {
    await query(['restart'], 60, false);
  } catch (e) {
    console.error('Failed to restart:', e);
  } finally {
    await refreshAll();
    restarting.value = false;
  }
};

const fetchSettings = async () => {
  try {
    const res = await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, {
      headers: getAuthHeaders(),
    });
    if (res.ok) {
      const data = await res.json();
      if (data.auto_start !== undefined) {
        settings.auto_start = data.auto_start === true;
      }
    }
  } catch (e) {
    console.error('Failed to fetch settings:', e);
  }
};

const saveSettings = async () => {
  saving.value = true;
  try {
    await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, {
      method: 'POST',
      headers: {
        ...getAuthHeaders(),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        auto_start: settings.auto_start,
      }),
    });
  } catch (e) {
    console.error('Failed to save settings:', e);
  } finally {
    saving.value = false;
  }
};

const createConfigEditor = () => {
  if (!configEditor.value || configEditorView) return;
  const extensions = [
    basicSetup,
    yaml(),
    EditorView.lineWrapping,
    EditorView.updateListener.of((update) => {
      if (update.docChanged) {
        configContent.value = update.state.doc.toString();
      }
    }),
  ];
  if (theme.global.current.value.dark) {
    extensions.push(oneDark);
  }
  configEditorView = new EditorView({
    state: EditorState.create({ doc: configContent.value || '', extensions }),
    parent: configEditor.value,
  });
};

const destroyConfigEditor = () => {
  if (configEditorView) {
    configEditorView.destroy();
    configEditorView = null;
  }
};

// Sync external changes (e.g. "reload config") into the editor.
// Guarded against loops: the updateListener keeps configContent identical
// to the document, so no dispatch happens for user edits.
watch(configContent, (value) => {
  if (!configEditorView) return;
  const current = configEditorView.state.doc.toString();
  if (value !== current) {
    configEditorView.dispatch({
      changes: { from: 0, to: current.length, insert: value },
    });
  }
});

// Recreate the editor when the MOS theme switches between light and dark.
watch(() => theme.global.current.value.dark, () => {
  destroyConfigEditor();
  createConfigEditor();
});

const fetchConfig = async () => {
  loadingConfig.value = true;
  try {
    const url = new URL('/api/v1/mos/readfile', window.location.origin);
    url.searchParams.set('path', CONFIG_PATH);

    const res = await fetch(url.toString(), {
      headers: getAuthHeaders(),
    });
    if (res.ok) {
      const data = await res.json();
      configContent.value = data.content || '';
    } else {
      configContent.value = '';
    }
  } catch (e) {
    console.error('Failed to fetch config:', e);
  } finally {
    loadingConfig.value = false;
  }
};

const saveConfig = async () => {
  savingConfig.value = true;
  try {
    const res = await fetch('/api/v1/mos/editfile', {
      method: 'POST',
      headers: {
        ...getAuthHeaders(),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        path: CONFIG_PATH,
        content: configContent.value,
        create_backup: false,
      }),
    });

    if (!res.ok && res.status === 404) {
      await fetch('/api/v1/mos/createfile', {
        method: 'POST',
        headers: {
          ...getAuthHeaders(),
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          path: CONFIG_PATH,
          content: configContent.value,
        }),
      });
    }

    // The running daemon reloads its config on SIGHUP
    if (status.running) {
      await query(['reload'], 10, false);
    }
  } catch (e) {
    console.error('Failed to save config:', e);
  } finally {
    savingConfig.value = false;
  }
};

const runTool = async () => {
  toolLoading.value = true;
  try {
    const data = await query([toolMode.value], 30, false);
    toolOutput.value = typeof data.output === 'string' ? data.output : JSON.stringify(data.output, null, 2);
  } catch (e) {
    toolOutput.value = String(e);
  } finally {
    toolLoading.value = false;
  }
};

const openToolDialog = async (mode) => {
  toolMode.value = mode;
  toolOutput.value = '';
  toolDialog.value = true;
  await runTool();
};

const copyToolOutput = async () => {
  try {
    await navigator.clipboard.writeText(toolOutput.value);
  } catch (e) {
    // Clipboard not available, ignore
  }
};

onMounted(async () => {
  try {
    await fetchSettings();
    await fetchConfig();
    await refreshAll();
  } catch (e) {
    console.error('Failed to initialize:', e);
  } finally {
    loading.value = false;
  }

  // The config card lives behind the loading skeleton (v-else), so the
  // editor container only exists once loading is false and the DOM updated.
  await nextTick();
  createConfigEditor();

  statusInterval = setInterval(fetchStatus, 2000);
  stateInterval = setInterval(fetchState, 2000);
});

onUnmounted(() => {
  if (statusInterval) clearInterval(statusInterval);
  if (stateInterval) clearInterval(stateInterval);
  destroyConfigEditor();
});
</script>

<style scoped>
.config-editor {
  border: 1px solid rgba(var(--v-theme-on-surface), 0.38);
  border-radius: 4px;
  overflow: hidden;
  background: rgb(var(--v-theme-surface));
}

.config-editor :deep(.cm-editor) {
  height: 480px;
  font-family: Consolas, Monaco, 'Courier New', monospace;
  font-size: 13px;
}

.config-editor :deep(.cm-scroller) {
  font-family: inherit;
}

.tool-output {
  margin: 0;
  padding: 12px;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 4px;
  font-family: Consolas, Monaco, 'Courier New', monospace;
  font-size: 13px;
  line-height: 1.5;
  white-space: pre-wrap;
  word-break: break-word;
  max-height: 60vh;
  overflow-y: auto;
}

.fan-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 12px;
}

.fan-tile {
  border: 1px solid rgba(var(--v-theme-on-surface), 0.24);
  border-radius: 8px;
  padding: 12px;
}

.fan-tile .dual-line-chart {
  margin-top: 4px;
}
</style>