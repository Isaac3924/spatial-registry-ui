<script setup lang="ts">
import { computed, nextTick, onMounted, reactive, ref, watch } from 'vue'
import type { ComponentPublicInstance } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

interface SpatialAsset {
  id?: number
  assetId: string
  sensorType: string
  latitude: number
  longitude: number
  cloudCoverPercentage?: number | null
  capturedAt: string
  imageUrl?: string
}

interface AssetFormState {
  assetId: string
  sensorType: string
  latitude: number | null
  longitude: number | null
  cloudCoverPercentage: number | null
  imageUrl: string
}

type SidebarMode = 'explore' | 'create'

const SENSOR_OPTIONS = ['OPTICAL', 'SAR', 'INFRARED'] as const

type SensorFilter = 'ALL' | typeof SENSOR_OPTIONS[number]
const FILTER_OPTIONS: readonly SensorFilter[] = ['ALL', ...SENSOR_OPTIONS]

const SENSOR_COLORS: Record<string, string> = {
  OPTICAL: '#2563eb',
  SAR: '#d97706',
  INFRARED: '#dc2626',
}

const API_URL = `${import.meta.env.VITE_API_BASE_URL}/api/v1/assets`
const US_CENTER: L.LatLngTuple = [39.0, -98.0]
const DEFAULT_ZOOM = 4

function getSensorColor(sensorType: string): string {
  return SENSOR_COLORS[sensorType.toUpperCase()] ?? '#64748b'
}

function createEmptyForm(): AssetFormState {
  return {
    assetId: '',
    sensorType: 'OPTICAL',
    latitude: null,
    longitude: null,
    cloudCoverPercentage: null,
    imageUrl: '',
  }
}

function formatTimestamp(isoString: string): string {
  const date = new Date(isoString)
  if (Number.isNaN(date.getTime())) return isoString
  return date.toLocaleString(undefined, {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}

function formatCoord(value: number, posLabel: string, negLabel: string): string {
  const suffix = value >= 0 ? posLabel : negLabel
  return `${Math.abs(value).toFixed(4)}°${suffix}`
}

const mapContainer = ref<HTMLDivElement | null>(null)
const isLoading = ref(true)
const error = ref<string | null>(null)

const assets = ref<SpatialAsset[]>([])
const selectedAssetId = ref<string | null>(null)
const selectedSensor = ref<SensorFilter>('ALL')
const maxCloudCover = ref(100)

const isBboxActive = ref(false)
const isSearchingArea = ref(false)
const toastMessage = ref<string | null>(null)
let toastTimer: number | null = null
let bboxRect: L.Rectangle | null = null

const filteredAssets = computed(() => {
  return assets.value.filter(asset => {
    const matchSensor =
      selectedSensor.value === 'ALL' || 
      asset.sensorType.toUpperCase() === selectedSensor.value
    
    const matchesCloud = 
      maxCloudCover.value >= 100 || 
      (typeof asset.cloudCoverPercentage === 'number' && 
      asset.cloudCoverPercentage <= maxCloudCover.value)

    return matchSensor && matchesCloud
  })
})

const isFiltered = computed(
  () => selectedSensor.value !== 'ALL' || maxCloudCover.value < 100
)

const kpiStats = computed(() => {
  const list = filteredAssets.value
  const cloudValues = list
    .map((a) => a.cloudCoverPercentage)
    .filter((v): v is number => typeof v === 'number')

  const avgCloud = 
    cloudValues.length > 0 
    ? cloudValues.reduce((sum, v) => sum + v, 0) / cloudValues.length 
    : null

  const counts: Record<(typeof SENSOR_OPTIONS)[number], number> = {
    OPTICAL: 0,
    SAR: 0,
    INFRARED: 0,
  }

  list.forEach((a) => {
    const key = a.sensorType.toUpperCase()
    if (key === 'OPTICAL' || key === 'SAR' || key === 'INFRARED') {
      counts[key]++
    }
  })

  return {
    total: list.length,
    avgCloud,
    counts,
  }
})

function resetFilters() {
  selectedSensor.value = 'ALL'
  maxCloudCover.value = 100
}

function showToast(message: string) {
  toastMessage.value = message
  if (toastTimer !== null) {
    window.clearTimeout(toastTimer)
  }
  toastTimer = window.setTimeout(() => {
    toastMessage.value = null
    toastTimer = null
  }, 3500)
}

function clearBboxRect() {
  if (bboxRect && map) {
    map.removeLayer(bboxRect)
    bboxRect = null
  }
}

async function fetchAssetsInBounds(
  minLat: number,
  maxLat: number,
  minLon: number,
  maxLon: number
): Promise<SpatialAsset[]> {
  const params = new URLSearchParams({
    minLat: minLat.toFixed(6),
    maxLat: maxLat.toFixed(6),
    minLon: minLon.toFixed(6),
    maxLon: maxLon.toFixed(6)
  })
  const response = await fetch(`${API_URL}/bbox?${params.toString()}`)
  if (!response.ok) {
    throw new Error(`Spatial query failed: ${response.status} ${response.statusText}`)
  }
  return response.json()
}

async function searchVisibleArea() {
  if (!map) return
  
  isSearchingArea.value = true
  error.value = null

  //Exclude the open sidebar width so the query matches the unobstructed map viewport
  const leftOffset = isPanelOpen.value ? 360 : 0
  const size = map.getSize()
  const northWest = map.containerPointToLatLng(L.point(leftOffset, 0))
  const southEast = map.containerPointToLatLng(L.point(size.x, size.y))

  const minLat = Math.max(-90, southEast.lat)
  const maxLat = Math.min(90, northWest.lat)
  const minLon = Math.max(-180, northWest.lng)
  const maxLon = Math.min(180, southEast.lng)

  try {
    const areaAssets = await fetchAssetsInBounds(minLat, maxLat, minLon, maxLon)
    assets.value = areaAssets
    isBboxActive.value = true

    clearBboxRect()
    bboxRect = L.rectangle(
      [
        [minLat, minLon], 
        [maxLat, maxLon]
      ], 
      {
        color: '#2563eb',
        weight: 2,
        dashArray: '6 4',
        fillColor: '#2563eb',
        fillOpacity: 0.05,
        interactive: false,
      },
    ).addTo(map)

    showToast(
      `Found ${areaAssets.length} ${areaAssets.length === 1 ? 'asset' : 'assets'} in selected area`
    )
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Unknown error searching area'
  } finally {
    isSearchingArea.value = false
  }
}

async function resetViewAndFilters() {
  resetFilters()
  clearSelection()
  clearBboxRect()

  if (isBboxActive.value) {
    isBboxActive.value = false
    isLoading.value = true
    error.value = null
    try {
      assets.value = await fetchAssets()
    } catch (err) {
      error.value = err instanceof Error ? err.message : 'Unknown error fetching assets'
    } finally {
      isLoading.value = false
    }
  }

  if (map) {
    map.flyTo(US_CENTER, DEFAULT_ZOOM, { duration: 0.6 })
  }
}

const isPanelOpen = ref(true)
const sidebarMode = ref<SidebarMode>('explore')
const form = reactive<AssetFormState>(createEmptyForm())
const isSubmitting = ref(false)
const submitError = ref<string | null>(null)
const submitSuccess = ref(false)


const selectedAsset = computed(
  () => assets.value.find((a) => a.assetId === selectedAssetId.value) ?? null,
)

let map: L.Map | null = null
let markerLayer: L.LayerGroup | null = null
let draftMarker: L.CircleMarker | null = null
const markerMap = new Map<string, L.CircleMarker>()
const assetItemRefs = new Map<string, HTMLElement>()

function setAssetItemRef(assetId: string, el: Element | ComponentPublicInstance | null) {
  if (el instanceof HTMLElement) {
    assetItemRefs.set(assetId, el)
  } else {
    assetItemRefs.delete(assetId)
  }
}

function togglePanel() {
  isPanelOpen.value = !isPanelOpen.value;
}

function setMode(mode: SidebarMode) {
  sidebarMode.value = mode
  submitError.value = null
  submitSuccess.value = false
  if (mode === 'explore') {
    clearDraftMarker()
  }
}

function clearDraftMarker() {
  if (draftMarker && map) {
    map.removeLayer(draftMarker)
    draftMarker = null
  }
}

function updateDraftMarker(lat: number, lng: number) {
  if (!map) return
  clearDraftMarker()
  draftMarker = L.circleMarker([lat, lng], {
    radius: 9,
    color: '#0f172a',
    weight: 2,
    dashArray: '4 3',
    fillColor: '#10b981',
    fillOpacity: 0.35,
  }).addTo(map)
}

async function selectAsset(asset: SpatialAsset, panToAsset = false) {
  selectedAssetId.value = asset.assetId
  sidebarMode.value = 'explore'
  isPanelOpen.value = true
  clearDraftMarker()
  updateMarkerStyles()

  if (panToAsset && map) {
    map.flyTo([asset.latitude, asset.longitude], Math.max(map.getZoom(), 6), {
      duration: 0.6,
    })
  }

  await nextTick()
  const itemEl = assetItemRefs.get(asset.assetId)
  itemEl?.scrollIntoView({ behavior: 'smooth', block: 'center' })
}

function clearSelection() {
  selectedAssetId.value = null
  updateMarkerStyles()
}

function updateMarkerStyles() {
  markerMap.forEach((marker, assetId) => {
    const asset = assets.value.find((a) => a.assetId === assetId)
    if (!asset) return
    const isSelected = assetId === selectedAssetId.value
    const fill = getSensorColor(asset.sensorType)

    marker.setStyle({
      radius: isSelected ? 10 : 7,
      color: isSelected ? '#0f172a' : '#ffffff',
      weight: isSelected ? 3 : 2,
      fillColor: fill,
      fillOpacity: isSelected ? 1 : 0.88,
    })

    if (isSelected) {
      marker.bringToFront()
    }
  })
}

function renderMarkers() {
  if (!markerLayer) return
  markerLayer.clearLayers()
  markerMap.clear()

  filteredAssets.value.forEach((asset) => {
    const isSelected = asset.assetId === selectedAssetId.value
    const marker = L.circleMarker([asset.latitude, asset.longitude], {
      radius: isSelected ? 10 : 7,
      color: isSelected ? '#0f172a' : '#ffffff',
      weight: isSelected ? 3 : 2,
      fillColor: getSensorColor(asset.sensorType),
      fillOpacity: isSelected ? 1 : 0.88,
    })

    marker.bindTooltip(`${asset.assetId} (${asset.sensorType})`, {
      direction: 'top',
      offset: [0, -8],
    })

    marker.on('click', (e: L.LeafletMouseEvent) => {
      L.DomEvent.stopPropagation(e)
      selectAsset(asset, false)
    })

    marker.addTo(markerLayer!)
    markerMap.set(asset.assetId, marker)
  })
}

async function fetchAssets(): Promise<SpatialAsset[]> {
  const response = await fetch(API_URL)
  if (!response.ok) {
    throw new Error(`Failed to fetch assets: ${response.status} ${response.statusText}`)
  }
  return response.json()
}

async function createAsset(asset: SpatialAsset): Promise<SpatialAsset> {
  const response = await fetch(API_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(asset),
  })
  if (!response.ok) {
    throw new Error(`Failed to create asset: ${response.status} ${response.statusText}`)
  }
  return response.json()
}

async function handleSubmit() {
  if (form.latitude === null || form.longitude === null) {
    submitError.value = 'Click the map to set a latitude and longitude first.'
    return
  }

  isSubmitting.value = true
  submitError.value = null
  submitSuccess.value = false

  const payload: SpatialAsset = {
    assetId: form.assetId.trim(),
    sensorType: form.sensorType,
    latitude: form.latitude,
    longitude: form.longitude,
    cloudCoverPercentage: form.cloudCoverPercentage ?? undefined,
    imageUrl: form.imageUrl.trim() || undefined,
    capturedAt: new Date().toISOString(),
  }

  try {
    const created = await createAsset(payload)
    assets.value = [created, ...assets.value]
    Object.assign(form, createEmptyForm())
    clearDraftMarker()
    submitSuccess.value = true
    resetFilters()
    selectAsset(created, true)
    showToast(`Registered ${created.assetId}`)
  } catch (err) {
    submitError.value = err instanceof Error ? err.message : 'Unknown error creating asset'
  } finally {
    isSubmitting.value = false
  }
}

watch(filteredAssets, (visible) => {
  if (selectedAssetId.value && !visible.some((a) => a.assetId === selectedAssetId.value)) {
    selectedAssetId.value = null
  }
  renderMarkers()
})

onMounted(async () => {
  if (!mapContainer.value) return

  map = L.map(mapContainer.value, { zoomControl: false }).setView(US_CENTER, DEFAULT_ZOOM)
  L.control.zoom({ position: 'topright' }).addTo(map)

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: 
      '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
  }).addTo(map)

  markerLayer = L.layerGroup().addTo(map)

  map.on('click', (event: L.LeafletMouseEvent) => {
    if (sidebarMode.value === 'create') {
      const lat = Number(event.latlng.lat.toFixed(6))
      const lng = Number(event.latlng.lng.toFixed(6))
      form.latitude = lat
      form.longitude = lng
      submitSuccess.value = false
      updateDraftMarker(lat, lng)
    }
  })

  try {
    assets.value = await fetchAssets()
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Unknown error fetching assets'
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <main class="app-container">
    <aside class="sidebar" :class="{ 'collapsed': !isPanelOpen }">
      <button 
        type="button" 
        class="panel-toggle"
        :aria-label="isPanelOpen ? 'Collapse sidebar' : 'Expand sidebar'"
        @click="togglePanel"
      >
        {{ isPanelOpen ? '<' : '>' }}
      </button>

      <header class="sidebar-header">
        <div class="brand">
          <h1>Spatial Asset Registry</h1>
          <span class="subtitle">Geospatial Imagery &amp; Sensor Monitor</span>
        </div>

        <nav class="mode-tabs" aria-label="Sidebar views">
          <button 
            type="button" 
            class="mode-tab"
            :class="{ 'active': sidebarMode === 'explore' }"
            @click="setMode('explore')"
          >
            Explore ({{ filteredAssets.length }})
          </button>
          <button 
            type="button" 
            class="mode-tab"
            :class="{ 'active': sidebarMode === 'create' }"
            @click="setMode('create')"
          >
            + Register Asset
          </button>
        </nav>
      </header>

      <div class="sidebar-body">
        <!-- EXPLORE MODE -->
        <div v-if="sidebarMode === 'explore'" class="explore-layout">
          <section class="filter-bar" aria-label="Asset filters">
            <div class="filter-chips">
              <button 
                v-for="option in FILTER_OPTIONS"
                :key="option"
                type="button" 
                class="filter-chip"
                :class="{ 'active': selectedSensor === option }"
                @click="selectedSensor = option"
              >
                <span
                  v-if="option !== 'ALL'"
                  class="chip-dot"
                  :style="{backgroundColor: getSensorColor(option) }"
                ></span>
                {{ option }}
              </button>
            </div>

            <label class="cloud-slider">
              <div class="slider-header">
                <span>Max Cloud Cover</span>
                <span class="mono">{{ maxCloudCover }}%</span>
              </div>
              <input 
                v-model.number="maxCloudCover"
                type="range" 
                min="0" 
                max="100" 
                step="5"
              />
            </label>
          </section>

          <section v-if="selectedAsset" class="detail-card">
            <div class="detail-header">
              <div>
                <span
                  class="sensor-badge"
                  :style="{backgroundColor: getSensorColor(selectedAsset.sensorType)}"
                >
                  {{ selectedAsset.sensorType }}
                </span>
                <h2 class="detail-title">{{ selectedAsset.assetId }}</h2>
              </div>
              <button
                type="button"
                class="close-detail"
                title="Back to list"
                @click="clearSelection"
              >
                X
              </button>
            </div>

            

            <div class="detail-grid">
              <div class="detail-row">
                <span class="detail-label">Coordinates</span>
                <span class="detail-value mono">
                  {{ formatCoord(selectedAsset.latitude, 'N', 'S') }}, 
                  {{ formatCoord(selectedAsset.longitude, 'E', 'W') }}
                </span>
              </div>

              <div class="detail-row">
                <span class="detail-label">Captured At</span>
                <span class="detail-value">{{ formatTimestamp(selectedAsset.capturedAt) }}</span>
              </div>

              <div v-if="typeof selectedAsset.cloudCoverPercentage === 'number'" class="detail-row">
                <div class="cloud-header">
                  <span class="detail-label">Cloud Cover</span>
                  <span class="detail-value mono">
                    {{ selectedAsset.cloudCoverPercentage.toFixed(1) }}%
                  </span>
                </div>
                <div class="progress-track">
                  <div
                    class="progress-fill"
                    :style="{ width: `${Math.min(100, Math.max(0, selectedAsset.cloudCoverPercentage))}%` }"
                  ></div>
                </div>
              </div>

              <div v-if="selectedAsset.imageUrl" class="detail-row">
                <span class="detail-label">Scene Source</span>
                <a
                  :href="selectedAsset.imageUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="scene-link"
                >
                  Open Scene Record ↗
                </a>
              </div>
            </div>
          </section>

          <section class="asset-list-section">
            <p class = "section-caption">
              <template v-if="isBboxActive">
                Area query: {{ filteredAssets.length }} of {{ assets.length }} in bounds
              </template>
              <template v-else-if="isFiltered">
                Showing {{ filteredAssets.length }} of {{ assets.length }} assets
              </template>
              <template v-else>
                {{ selectedAsset ? 'All Registered Assets' : 'Select a marker or asset below to inspect' }}
              </template>
            </p>

            <div v-if="filteredAssets.length === 0" class="empty-state">
              <p>
                {{
                  isBboxActive 
                    ? 'No assets found in this map area with the current filters.' 
                    : 'No assets match your current filters.'
                }}
              </p>
              <button type="button" class="reset-inline-btn" @click="resetViewAndFilters">
                {{ isBboxActive ? 'Reset View and Filters' : 'Reset Filters' }}
              </button>
            </div>

            <ul v-else class="asset-list">
              <li
                v-for="asset in filteredAssets"
                :key="asset.assetId"
                :ref="(el) => setAssetItemRef(asset.assetId, el)"
                class = "asset-item"
                :class="{ selected: asset.assetId === selectedAssetId }"
                @click="selectAsset(asset, true)"
              >
                <span 
                  class="status-dot"
                  :style="{ backgroundColor: getSensorColor(asset.sensorType) }"
                ></span>
                <div class="asset-item-info">
                  <span class="asset-item-id">{{ asset.assetId }}</span>
                  <span class="asset-item-meta">
                    {{ asset.sensorType }}
                    <template v-if="typeof asset.cloudCoverPercentage === 'number'">
                      &middot; {{ asset.cloudCoverPercentage.toFixed(0) }}% cloud
                    </template>
                  </span>
                </div>
              </li>
            </ul>
          </section>
        </div>

        <!-- CREATE MODE -->
        <div v-else class="create-layout">
          <p class="panel-hint">
            Click anywhere on the map to populate coordinates, then complete the asset details.
          </p>

          <form class="panel-form" @submit.prevent="handleSubmit">
            <label>
              Asset ID
              <input 
                v-model="form.assetId" 
                type="text" 
                placeholder="e.g., LANDSAT-09-STL-22"
                required 
              />
            </label>

            <label>
              Sensor Type
              <select v-model="form.sensorType" required>
                <option v-for="option in SENSOR_OPTIONS" :key="option" :value="option">
                  {{ option }}
                </option>
              </select>
            </label>

            <div class="coord-inputs">
              <label>
                Latitude
                <input 
                  v-model.number="form.latitude" 
                  type="number" 
                  step="any" 
                  min = "-90"
                  max = "90"
                  placeholder="38.5452"
                  required 
                />
              </label>

              <label>
                Longitude
                <input 
                  v-model.number="form.longitude" 
                  type="number" 
                  step="any" 
                  min = "-180"
                  max = "180"
                  placeholder="-89.8503"
                  required 
                />
              </label>
            </div>

            <label>
              Cloud Cover %
              <input 
                v-model.number="form.cloudCoverPercentage" 
                type="number" 
                step="0.1" 
                min="0" 
                max="100" 
                placeholder="0 - 100"
              />
            </label>

            <label>
              Image URL (optional)
              <input 
                v-model="form.imageUrl" 
                type="url" 
                placeholder="https://earthexplorer.usgs.gov/..."
              />
            </label>

            <button type="submit" class="submit-btn" :disabled="isSubmitting">
              {{ isSubmitting ? 'Saving…' : 'Register Spatial Asset' }}
            </button>

            <p v-if="submitError" class="form-message form-message--error">{{ submitError }}</p>
            <p v-if="submitSuccess" class="form-message form-message--success">
              Asset Registered!
            </p>
          </form>
        </div>
      </div>
    </aside>

    <section class="map-area">
      <div v-if="isLoading" class="status status--loading">Loading assets&hellip;</div>
      <div v-if="error" class="status status--error">{{ error }}</div>

      <div class="map-hud" :class="{ 'map-hud--shifted': isPanelOpen }">
        <div class="kpi-bar" aria-label="Visible asset metrics">
          <div class="kpi-card">
            <span class="kpi-label">Visible</span>
            <span class="kpi-value mono">{{ kpiStats.total }}</span>
          </div>

          <div class="kpi-divider"></div>

          <div class="kpi-card">
            <span class="kpi-label">Avg Cloud</span>
            <span class="kpi-value mono">
              {{ kpiStats.avgCloud !== null ? `${kpiStats.avgCloud.toFixed(1)}%` : '-' }}
            </span>
          </div>

          <div class="kpi-divider"></div>

          <div class="kpi-breakdown">
            <span v-for="sensor in SENSOR_OPTIONS" :key="sensor" class="kpi-sensor">
              <span class="legend-dot" :style="{ backgroundColor: getSensorColor(sensor) }"></span>
              <span class="kpi-sensor-name">{{ sensor.slice(0, 3) }}</span>
              <span class="mono">{{ kpiStats.counts[sensor] }}</span>
            </span>
          </div>
        </div>

        <div class="map-actions" aria-label="Spatial query controls">
          <button 
            type="button" 
            class="hud-btn hud-btn--primary"
            :class="{ 'hud-btn--active': isBboxActive }"
            :disabled="isSearchingArea || isLoading"
            @click="searchVisibleArea"
          >
            {{ isSearchingArea ? 'Searching…' : isBboxActive ? 'Update Area' : 'Search This Area' }}
          </button>

          <button 
            type="button" 
            class="hud-btn"
            :disabled="isLoading || isSearchingArea"
            @click="resetViewAndFilters"
          >
            Reset View
          </button>
        </div>
      </div>

      <div ref="mapContainer" class="map"></div>

      <div class="map-legend" aria-label="Sensor type legend">
        <span class="legend-title">Sensors</span>
        <div v-for="sensor in SENSOR_OPTIONS" :key="sensor" class="legend-item">
          <span
            class="legend-dot"
            :style="{ backgroundColor: getSensorColor(sensor) }"
          ></span>
          <span>{{ sensor }}</span>
        </div>
      </div>

      <div v-if="toastMessage" class="toast" role="status" aria-live="polite">
        {{ toastMessage }}
      </div>
    </section>
  </main>
</template>

<style scoped>
.app-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background-color: #f8fafc;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.sidebar {
  position: absolute;
  top: 0;
  left: 0;
  width: 360px;
  height: 100vh;
  background-color: #ffffff;
  box-shadow: 2px 0 18px rgba(15, 23, 42, 0.16);
  display: flex;
  flex-direction: column;
  z-index: 1000;
  transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.sidebar.collapsed {
  transform: translateX(-100%);
}

.panel-toggle {
  position: absolute;
  top: 50%;
  right: -28px;
  transform: translateY(-50%);
  width: 28px;
  height: 72px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-left: none;
  border-radius: 0 10px 10px 0;
  box-shadow: 4px 0 6px rgba(0, 0, 0, 0.1);
  color: #1d4ed8;
  font-weight: 900;
  letter-spacing: -1px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1001;
}

.panel-toggle:hover {
  background: #f1f5f9;
}

.sidebar-header {
  padding: 1.1rem 1.25rem 0.9rem;
  background-color: #0f172a;
  color: #f8fafc;
  flex-shrink: 0;
}

.brand h1 {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 700;
  letter-spacing: -0.01rem;
}

.subtitle {
  display: block;
  margin-top: 0.15rem;
  font-size: 0.78rem;
  color: #94a3b8;
}

.mode-tabs {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.5rem;
  margin-top: 0.9rem;
}

.mode-tab {
  padding: 0.45rem 0.6rem;
  border: 1px solid #334155;
  border-radius: 6px;
  background: #1e293b;
  color: #cbd5e1;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
}

.mode-tab:hover {
  background: #334155;
  color: #ffffff;
}

.mode-tab.active {
  background: #2563eb;
  border-color: #3b82f6;
  color: #ffffff;
}

.sidebar-body {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  color: #0f172a;
}

.explore-layout {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.asset-list-section {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 1rem 1.25rem 1.5rem;
}

.create-layout {
  flex: 1;
  overflow-y: auto;
  padding: 1rem 1.25rem 1.5rem;
}

/* Detail Card */
.detail-card {
  flex-shrink: 0;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 1rem;
  margin: 1rem 1.25rem 0;
}

.detail-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.5rem;
  margin-bottom: 0.85rem;
}

.sensor-badge {
  display: inline-block;
  padding: 0.18rem 0.5rem;
  border-radius: 999px;
  color: #ffffff;
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.04rem;
  margin-bottom: 0.35rem;
}

.detail-title {
  margin: 0;
  font-size: 1rem;
  font-weight: 700;
  color: #0f172a;
  word-break: break-word;
}

.close-detail {
  background: transparent;
  border: none;
  color: #64748b;
  font-size: 0.95rem;
  cursor: pointer;
  padding: 0.2rem 0.35rem;
  border-radius: 4px;
}

.close-detail:hover {
  background: #e2e8f0;
  color: #0f172a;
}

.detail-grid {
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
}

.detail-row {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.cloud-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.detail-label {
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: #64748b;
}

.detail-value {
  font-size: 0.86rem;
  color: #1e293b;
}

.mono {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
}

.progress-track {
  width: 100%;
  height: 7px;
  background: #e2e8f0;
  border-radius: 999px;
  overflow: hidden;
  margin-top: 0.15rem;
}

.progress-fill {
  height: 100%;
  background: #0ea5e9;
  border-radius: 999px;
}

.scene-link {
  display: inline-block;
  font-size: 0.84rem;
  font-weight: 600;
  color: #2563eb;
  text-decoration: none;
}

.scene-link:hover {
  text-decoration: underline;
}

/* Asset List */
.section-caption {
  margin: 0 0 0.6rem;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: #64748b;
}

.asset-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.asset-item {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  padding: 0.6rem 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: #ffffff;
  cursor: pointer;
  transition: border-color 0.15s ease, background-color 0.15s ease;
}

.asset-item:hover {
  border-color: #94a3b8;
  background-color: #f8fafc;
}

.asset-item.selected {
  border-color: #2563eb;
  background-color: #eff6ff;
}

.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}

.asset-item-info {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.asset-item-id {
  font-size: 0.86rem;
  font-weight: 600;
  color: #0f172a;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.asset-item-meta {
  font-size: 0.75rem;
  color: #64748b;
}

/* Create Form*/
.panel-hint {
  margin: 0 0 1rem;
  color: #475569;
  font-size: 0.83rem;
  line-height: 1.4;
}

.panel-form {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.coord-inputs {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.6rem;
}

.panel-form label {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  font-size: 0.82rem;
  font-weight: 600;
  color: #334155;
}

.panel-form input,
.panel-form select {
  padding: 0.5rem 0.6rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 0.88rem;
  background-color: #ffffff;
  color: #0f172a
}

.panel-form input:focus,
.panel-form select:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.15);
}

.submit-btn {
  margin-top: 0.35rem;
  padding: 0.65rem;
  border: none;
  border-radius: 6px;
  background: #16a34a;
  color: #ffffff;
  font-size: 0.88rem;
  font-weight: 600;
  cursor: pointer;
}

.submit-btn:hover:not(:disabled) {
  background: #15803d;
}

.submit-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.form-message {
  margin: 0;
  font-size: 0.83rem;
  font-weight: 500;
}

.form-message--error {
  color: #dc2626;
}

.form-message--success {
  color: #16a34a;
}

/* Map & Overlays */
.map-area {
  position: absolute;
  inset: 0;
  z-index: 1;
}

.map {
  width: 100%;
  height: 100%;
}

.status {
  position: absolute;
  top: 5.25rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 1000;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  background: #ffffff;
  color: #0f172a;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.2);
  font-size: 0.86rem;
  font-weight: 500;
}

.status--error {
  color: #dc2626;
}

.map-legend {
  position: absolute;
  bottom: 2rem;
  right: 1rem;
  z-index: 900;
  background: rgba(255, 255, 255, 0.95);
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.65rem 0.85rem;
  box-shadow: 0 2px 10px rgba(15, 23, 42, 0.14);
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  color: #1e293b;
  font-size: 0.78rem;
  font-weight: 600;
}

.legend-title {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
  margin-bottom: 0.1rem;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.legend-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  border: 1.5px solid #ffffff;
  box-shadow: 0 0 0 1px rgba(15, 23, 42, 0.18);
}

.filter-bar {
  flex-shrink: 0;
  padding: 0.85rem 1.25rem;
  border-bottom: 1px solid #e2e8f0;
  background: #f8fafc;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.filter-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}

.filter-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.3rem 0.55rem;
  border: 1px solid #cbd5e1;
  border-radius: 999px;
  background: #ffffff;
  color: #334155;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.02em;
  cursor: pointer;
  transition: all 0.15s ease;
}

.filter-chip:hover {
  border-color: #94a3b8;
  background: #f1f5f9;
}

.filter-chip.active {
  background: #0f172a;
  border-color: #0f172a;
  color: #ffffff;
}

.chip-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
}

.cloud-slider {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.slider-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.75rem;
  font-weight: 600;
  color: #475569;
}

.cloud-slider input[type='range'] {
  width: 100%;
  accent-color: #2563eb;
  cursor: pointer;
}

/* Empty State */
.empty-state {
  padding: 1.5rem 1rem;
  text-align: center;
  background: #f8fafc;
  border: 1px dashed #cbd5e1;
  border-radius: 8px;
  color: #475569;
  font-size: 0.84rem;
}

.empty-state p {
  margin: 0 0 0.75rem;
}

.reset-inline-btn {
  padding: 0.4rem 0.85rem;
  border: none;
  border-radius: 6px;
  background: #2563eb;
  color: #ffffff;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
}

.reset-inline-btn:hover {
  background: #1d4ed8;
}

/* Floating Map HUD (KPI Bar + Spatial Actions) */
.map-hud {
  position: absolute;
  top: 1rem;
  left: 1rem;
  z-index: 900;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.65rem;
  max-width: calc(100vw - 5.5rem);
  transition: left 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.map-hud--shifted {
  left: 376px;
  max-width: calc(100vw - 376px - 4.5rem);
}

.kpi-bar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.85rem;
  padding: 0.55rem 0.95rem;
  background: rgba(255, 255, 255, 0.95);
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  box-shadow: 0 2px 12px rgba(15, 23, 42, 0.14);
  color: #0f172a;
}

.map-actions {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.hud-btn {
  padding: 0.55rem 0.85rem;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.96);
  color: #1e293b;
  font-size: 0.78rem;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 2px 10px rgba(15, 23, 42, 0.12);
  transition: all 0.15s ease;
}
.hud-btn:hover:not(:disabled) {
  background: #f1f5f9;
  border-color: #94a3b8;
}

.hud-btn--primary {
  background: #0f172a;
  border-color: #0f172a;
  color: #ffffff;
}

.hud-btn--primary:hover:not(:disabled) {
  background: #1d4ed8;
  border-color: #1d4ed8;
}

.hud-btn--active {
  background: #2563eb;
  border-color: #2563eb;
}

.hud-btn--active:hover:not(:disabled) {
  background: #1d4ed8;
  border-color: #1d4ed8;
}

.hud-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Toast Feeback */
.toast {
  position: absolute;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 1000;
  padding: 0.55rem 1.05rem;
  border-radius: 999px;
  background: #0f172a;
  color: #f8fafc;
  font-size: 0.82rem;
  font-weight: 600;
  box-shadow: 0 4px 14px rgba(15, 23, 42, 0.25);
  pointer-events: none;
}

.kpi-card {
  display: flex;
  flex-direction: column;
  line-height: 1.2;
}

.kpi-label {
  font-size: 0.66rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
}

.kpi-value {
  font-size: 1rem;
  font-weight: 700;
  color: #0f172a;
}

.kpi-divider {
  width: 1px;
  height: 26px;
  background: #e2e8f0;
}

.kpi-breakdown {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.78rem;
  font-weight: 600;
}

.kpi-sensor {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
}

.kpi-sensor-name {
  color: #475569;
  font-size: 0.72rem;
}
</style>