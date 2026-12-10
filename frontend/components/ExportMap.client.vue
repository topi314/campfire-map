<template>
  <div
    class="app"
    :class="{
      'export-mode': exportMode,
      'campsite-edit': campsiteEdit,
      'sheet-tab-explore': sheetTab === 'explore',
      'sheet-tab-export': sheetTab === 'export',
    }"
  >
    <SettingsModal
      :open="settingsOpen"
      :wayfarer-enabled="wayfarerEnabled"
      :wayfarer-session="wayfarerSession"
      :wayfarer-xsrf="wayfarerXsrf"
      @close="closeSettings"
      @save-wayfarer="onWayfarerSave"
      @clear-wayfarer="onWayfarerClear"
    />
    <TutorialModal :open="tutorialOpen" @close="closeTutorial" />
    <div class="map-wrap">
      <div class="map-search-bar">
        <MapSearch @go="goToPlace" />
      </div>
      <div ref="mapEl" class="map" />
    </div>
    <BottomSheet @snap="onSheetSnap">
      <div class="sheet-tabs" role="tablist">
        <button
          type="button"
          role="tab"
          class="sheet-tab"
          :class="{ active: sheetTab === 'explore' }"
          :aria-selected="sheetTab === 'explore'"
          @click="sheetTab = 'explore'"
        >Explore</button>
        <button
          type="button"
          role="tab"
          class="sheet-tab"
          :class="{ active: sheetTab === 'export' }"
          :aria-selected="sheetTab === 'export'"
          @click="openExportSheet"
        >
          Export
          <span class="counts">({{ selected.size + campsitePois.length }})</span>
        </button>
      </div>
      <aside class="sidebar panel-explore">
        <Sidebar
          v-model:enabled="enabled"
          v-model:base-layer-id="baseLayerId"
          v-model:show-cells="showCells"
          v-model:show-l14="showL14"
          v-model:show-l17="showL17"
          v-model:empty-cells="emptyCells"
          v-model:export-mode="exportMode"
          v-model:show-all-routes="showAllRoutes"
          v-model:show-inactive-powerspots="showInactivePowerspots"
          v-model:group-by-layer="groupByLayer"
          v-model:radius-overlays="radiusOverlays"
          :l14-count="l14Count"
          :l17-count="l17Count"
          :pois="displayPois"
          :selected="selected"
          :loading="loading"
          :error="error"
          @toggle="onSidebarPoiClick"
          @request-powerspot-auth="onRequestPowerspotAuth"
        />
      </aside>
      <aside v-show="exportMode" class="sidebar export-sidebar panel-export">
        <ExportSidebar
          v-model:export-mode="exportMode"
          v-model:group-by-layer="groupByLayer"
          :enabled="enabled"
          :pois="displayPois"
          :export-pois="exportPois"
          :campsite-pois="campsitePois"
          :selected="selected"
          :campsite-edit="campsiteEdit"
          :place-tool="placeTool"
          :areas="areas"
          :editing-area-id="editingAreaId"
          :selected-area-id="selectedAreaId"
          :routes="routes"
          :editing-route-id="editingRouteId"
          :proximity-warning="proximityWarning"
          :min-spacing-meters="minSpacingMeters"
          :spacing-peers-on="spacingPeersOn"
          :campsite-note="campsiteNote"
          @toggle="togglePoi"
          @enter-campsite="enterCampsiteEdit"
          @exit-campsite="exitCampsiteEdit"
          @set-place-tool="setPlaceTool"
          @edit-area="editArea"
          @finish-area-edit="finishAreaEdit"
          @rename-area="renameArea"
          @set-area-color="setAreaColor"
          @delete-area="deleteArea"
          @focus-area="focusArea"
          @select-pois-in-area="selectPoisInArea"
          @edit-route="editRoute"
          @finish-route-edit="finishRouteEdit"
          @rename-route="renameRoute"
          @set-route-color="setRouteColor"
          @delete-route="deleteRoute"
          @focus-route="focusRoute"
          @clear-selection="clearSelection"
          @exclude-campsite-pois="excludeCampsiteLabeledPois"
          @convert-campsite-pois="convertCampsiteLabeledToPlanned"
          @remove-campsite-poi="removeCampsitePoi"
          @focus-poi="focusPoi"
          @import-plan="importPlan"
        />
      </aside>
    </BottomSheet>
  </div>
</template>

<script setup lang="ts">
import { initialMapView, writeStoredMapView } from "~/composables/useMapView";
import { readStoredUiSettings, writeStoredUiSettings } from "~/composables/useUiSettings";
import {
  CAMPSITE_CA_SOFT_LIMIT,
  DEFAULT_MAP_ZOOM,
  RADIUS_OVERLAYS,
  activeMinSpacingMeters,
  anyRadiusOverlayEnabled,
  radiusOverlayApplies,
  type RadiusOverlayDef,
  type RadiusOverlayState,
} from "~/constants/map";
import { getBaseMap, HYBRID_BASE_LAYERS, isHybridBaseMap, withCartoApiKey } from "~/constants/baseMaps";
import type { PlaceResult } from "~/composables/usePlaceSearch";
import {
  normalizeAreaColor,
  nextPaletteColor,
  type CampfirePlan,
  type MapArea,
  type MapRoute,
} from "~/types/plan";
import {
  DEFAULT_EXPORT_SETTINGS,
  normalizeExportLayers,
  type ExportSettings,
  type PlaceTool,
} from "~/types/export";
import type {
  Map as LeafletMap,
  Marker,
  MarkerClusterGroup,
  FeatureGroup,
  LayerGroup,
  Layer,
  LatLngBounds,
  LeafletMouseEvent,
  Polygon,
  Polyline,
  CircleMarker,
} from "leaflet";
import {
  ALL_TYPES,
  CAMPSITE_MARKER,
  INACTIVE_POWERSPOT,
  ROUTE_COLORS,
  TYPE_META,
  isCampsiteLabeledPoi,
  isInactivePowerspot,
  normalizePoi,
  poiDisplayType,
  poiLayerVisible,
  type MapCell,
  type Poi,
  type PoiType,
} from "~/types/poi";
import { POI_POPUP_OPTS, areaPopupHtml, poiPopupHtml } from "~/utils/poiPopup";
import { attachExportGestures, attachLongPress, eventHasShift } from "~/utils/exportGesture";
import { findNearbyPoi, pointInPolygon } from "~/utils/proximity";
import { gymProgress, occupiesS2Cell, ringCentroid, s2Occupancy } from "~/utils/s2Cells";

const config = useRuntimeConfig();
const { settingsOpen, openSettings, closeSettings } = useSettings();
const {
  enabled: wayfarerEnabled,
  session: wayfarerSession,
  xsrfToken: wayfarerXsrf,
  ready: wayfarerReady,
  save: saveWayfarer,
  clear: clearWayfarer,
  invalidate: invalidateWayfarer,
  wayfarerHeaders,
} = useWayfarerCredentials();
const { apiKey: cartoApiKey } = useCartoApiKey();
const { tutorialOpen, closeTutorial, maybeShowTutorial } = useTutorial();
const mapEl = ref<HTMLElement | null>(null);
const pois = ref<Poi[]>([]);
const selected = ref<Set<string>>(new Set());
const exportPoisById = ref<Map<string, Poi>>(new Map());

const storedUi = readStoredUiSettings();
// Always start on Explore; export mode is not restored between visits.
const exportMode = ref(false);
const showAllRoutes = ref(storedUi.showAllRoutes);
const showInactivePowerspots = ref(storedUi.showInactivePowerspots);
const groupByLayer = ref(storedUi.groupByLayer);
const sheetTab = ref<"explore" | "export">("explore");
const campsiteEdit = ref(false);
const campsitePois = ref<Poi[]>([]);
const areas = ref<MapArea[]>([]);
const routes = ref<MapRoute[]>([]);
const placeTool = ref<PlaceTool>(null);
const proximityWarning = ref("");
const campsiteNote = ref("");
const radiusOverlays = ref<RadiusOverlayState>({ ...storedUi.radiusOverlays });
const minSpacingMeters = computed(() => activeMinSpacingMeters(radiusOverlays.value));
const spacingPeersOn = computed(() =>
  RADIUS_OVERLAYS.some((d) => d.spacing && radiusOverlays.value[d.id]),
);
const areaDraft = ref<[number, number][]>([]);
/** When set, draft edits that area; null means drawing a new area. */
const editingAreaId = ref<string | null>(null);
/** Highlighted on the map and in the list. Distinct from shape editing. */
const selectedAreaId = ref<string | null>(null);
const routeDraft = ref<[number, number][]>([]);
/** When set, draft edits that route; null means drawing a new route. */
const editingRouteId = ref<string | null>(null);
const campsiteConflicts = ref<Set<string>>(new Set());
let campsiteNoteTimer: ReturnType<typeof setTimeout> | null = null;

const exportPois = computed(() => {
  const out: Poi[] = [];
  for (const id of selected.value) {
    const p = exportPoisById.value.get(id);
    if (p) out.push(p);
  }
  return out;
});

const displayPois = computed(() => {
  if (!campsiteEdit.value || spacingPeersOn.value) return pois.value;
  return [...exportPois.value, ...campsitePois.value];
});

const enabled = ref<Record<PoiType, boolean>>({ ...storedUi.enabled });
const loading = ref(false);
const error = ref("");
const baseLayerId = ref(storedUi.baseLayerId);
const showCells = ref(storedUi.showCells);
const showL14 = ref(storedUi.showL14);
const showL17 = ref(storedUi.showL17);
const emptyCells = ref(storedUi.emptyCells);
const cells = ref<MapCell[]>([]);
const l14Count = computed(() => cells.value.filter((c) => c.level === 14).length);
const l17Count = computed(() => cells.value.filter((c) => c.level === 17).length);
const expandedRoutes = ref<Set<string>>(new Set());
const focusedRouteId = ref<string | null>(null);

function isLayerEnabled(p: Poi) {
  return poiLayerVisible(p, enabled.value, {
    showInactivePowerspots: showInactivePowerspots.value,
  });
}

function displayType(p: Poi) {
  return poiDisplayType(p, enabled.value.super_mega_gym);
}

function canLoadPowerspots() {
  return wayfarerReady.value;
}

function persistUiSettings() {
  writeStoredUiSettings({
    enabled: { ...enabled.value },
    baseLayerId: baseLayerId.value,
    showCells: showCells.value,
    showL14: showL14.value,
    showL17: showL17.value,
    emptyCells: emptyCells.value,
    showAllRoutes: showAllRoutes.value,
    showInactivePowerspots: showInactivePowerspots.value,
    groupByLayer: groupByLayer.value,
    radiusOverlays: { ...radiusOverlays.value },
  });
}

let map: LeafletMap | null = null;
let baseTileLayer: Layer | null = null;
let cluster: MarkerClusterGroup | null = null;
let campsiteLayer: LayerGroup | null = null;
let routesLayer: LayerGroup | null = null;
let cellsLayer: LayerGroup | null = null;
let outlineLayer: FeatureGroup | null = null;
let drawnRoutesLayer: FeatureGroup | null = null;
let proximityRadiiLayer: LayerGroup | null = null;
let outlineShape: Polyline | Polygon | null = null;
let outlineFill: Polygon | null = null;
let outlineDragging = false;
/** Polygon whose area popup is open, so a map click can close it without touching POI popups. */
let areaPopupLayer: Polygon | null = null;
let suppressAreaPopupClose = false;
let routeShape: Polyline | null = null;
let routeDragging = false;
let stopPlaceSession: (() => void) | null = null;
const markers = new Map<string, Marker>();
const routeOverlays = new Map<string, Layer[]>();
const poiCache = new Map<string, Poi>();
let loadTimer: ReturnType<typeof setTimeout> | null = null;
let openPopupId: string | null = null;
let loadSeq = 0;
let suppressPopupClose = false;
let pendingPowerspotEnable = false;
let warnCircle: CircleMarker | null = null;
let draggingCampsiteId: string | null = null;
/** Geometry before area edits; restored if the draft is cancelled. */
let areaGeometrySnapshot: { id: string | null; ring: [number, number][] } | null = null;
/** Geometry before route edits; restored if the draft is cancelled. */
let routeGeometrySnapshot: { id: string | null; path: [number, number][] } | null = null;

onMounted(async () => {
  const leaflet = await import("leaflet");
  const L = leaflet.default;
  (window as unknown as { L: typeof L }).L = L;
  (globalThis as unknown as { L: typeof L }).L = L;
  await import("leaflet.markercluster");

  if (!mapEl.value) return;
  const start = initialMapView();
  map = L.map(mapEl.value, { zoomControl: true, maxZoom: 20 }).setView([start.lat, start.lng], start.zoom);
  map.getContainer().setAttribute("tabindex", "0");
  applyBaseLayer(baseLayerId.value);

  cluster = L.markerClusterGroup({
    maxClusterRadius: 40,
    disableClusteringAtZoom: 14,
    animate: false,
    chunkedLoading: false,
    spiderfyOnMaxZoom: true,
    zoomToBoundsOnClick: true,
  });
  routesLayer = L.layerGroup();
  cellsLayer = L.layerGroup();
  campsiteLayer = L.layerGroup();
  outlineLayer = L.featureGroup();
  drawnRoutesLayer = L.featureGroup();
  proximityRadiiLayer = L.layerGroup();
  map.addLayer(cellsLayer);
  map.addLayer(proximityRadiiLayer);
  map.addLayer(cluster);
  map.addLayer(campsiteLayer);
  map.addLayer(routesLayer);
  map.addLayer(outlineLayer);
  map.addLayer(drawnRoutesLayer);

  map.on("moveend", () => {
    persistMapView();
    showCachedViewport();
    if (!campsiteEdit.value) scheduleLoad();
  });
  map.on("click", () => {
    if (areaPopupLayer) {
      areaPopupLayer.closePopup();
      return;
    }
    if (!selectedAreaId.value) return;
    selectedAreaId.value = null;
    if (placeTool.value !== "outline") applyAreaHighlight();
  });
  document.addEventListener("pointerdown", onPointerDownOutsidePopup);

  if (enabled.value.powerspot && !canLoadPowerspots()) {
    enabled.value = { ...enabled.value, powerspot: false };
  }

  await loadPois();
  maybeShowTutorial();
});

function onPointerDownOutsidePopup(ev: PointerEvent) {
  const t = ev.target;
  if (!(t instanceof Element)) return;
  if (t.closest(".leaflet-popup, .leaflet-marker-icon")) return;
  for (const btn of document.querySelectorAll<HTMLElement>(".leaflet-popup-close-button")) {
    btn.click();
  }
}

onBeforeUnmount(() => {
  document.removeEventListener("pointerdown", onPointerDownOutsidePopup);
  stopPlaceTool();
  if (campsiteNoteTimer) clearTimeout(campsiteNoteTimer);
  map?.remove();
});

watch(
  [
    enabled,
    baseLayerId,
    showCells,
    showL14,
    showL17,
    emptyCells,
    exportMode,
    showAllRoutes,
    showInactivePowerspots,
    groupByLayer,
    radiusOverlays,
  ],
  () => persistUiSettings(),
  { deep: true },
);
watch(campsitePois, () => {
  syncMarkers();
  renderCells();
}, { deep: true });
watch(areas, () => {
  if (placeTool.value === "outline") return;
  renderOutline();
}, { deep: true });
watch(routes, () => {
  if (placeTool.value === "draw_route") return;
  renderDrawnRoutes();
}, { deep: true });
watch(enabled, () => {
  syncMarkers();
  syncRouteOverlays();
}, { deep: true });
watch(showInactivePowerspots, () => {
  syncMarkers();
});
watch(radiusOverlays, () => {
  refreshCampsiteConflicts();
  syncMarkers();
}, { deep: true });
watch(selected, () => {
  syncMarkers();
  refreshMarkerSelection();
});
watch(baseLayerId, (id) => applyBaseLayer(id));
watch(cartoApiKey, () => applyBaseLayer(baseLayerId.value));
watch([showCells, showL14, showL17, emptyCells, pois], () => renderCells());
watch(showAllRoutes, (on) => {
  if (!on && focusedRouteId.value) {
    for (const id of [...expandedRoutes.value]) {
      if (id !== focusedRouteId.value) hideRouteOverlay(id);
    }
    expandedRoutes.value = new Set([focusedRouteId.value]);
  }
  syncRouteOverlays();
});
watch(exportMode, (on) => {
  if (on) {
    if (sheetTab.value === "explore") sheetTab.value = "export";
  } else {
    exitCampsiteEdit();
    sheetTab.value = "explore";
  }
  nextTick(() => {
    map?.invalidateSize();
  });
});
watch(settingsOpen, (open) => {
  if (!open && !canLoadPowerspots()) {
    pendingPowerspotEnable = false;
  }
});

function onSheetSnap() {
  nextTick(() => map?.invalidateSize());
}

function openExportSheet() {
  exportMode.value = true;
  sheetTab.value = "export";
}

function enterCampsiteEdit() {
  // Finish in-progress area drawing (commits polygon + selects POIs inside).
  if (placeTool.value) setPlaceTool(null);
  exportMode.value = true;
  campsiteEdit.value = true;
  sheetTab.value = "export";
  // Keep selected POIs in cache; while locked only those (+ planned) are shown.
  for (const p of exportPois.value) {
    poiCache.set(p.id, p);
  }
  refreshCampsiteConflicts();
  syncMarkers();
  refreshMarkerSelection();
  nextTick(() => map?.invalidateSize());
}

function exitCampsiteEdit() {
  const was = campsiteEdit.value;
  campsiteEdit.value = false;
  setPlaceTool(null);
  proximityWarning.value = "";
  clearWarnCircle();
  if (exportMode.value) sheetTab.value = "export";
  else sheetTab.value = "explore";
  syncMarkers();
  if (was) scheduleLoad();
}

function snapshotAreaGeometry() {
  areaGeometrySnapshot = {
    id: editingAreaId.value,
    ring: areaDraft.value.map((p) => [p[0], p[1]] as [number, number]),
  };
}

function restoreAreaGeometrySnapshot() {
  if (!areaGeometrySnapshot) return;
  const { id, ring } = areaGeometrySnapshot;
  areaGeometrySnapshot = null;
  if (id) {
    areas.value = areas.value.map((a) =>
      a.id === id ? { ...a, ring: ring.map((p) => [p[0], p[1]] as [number, number]) } : a,
    );
  }
}

function newAreaId() {
  return `area-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 7)}`;
}

function nextAreaName() {
  const used = new Set(areas.value.map((a) => a.name));
  if (!used.has("Play Area")) return "Play Area";
  let n = 2;
  while (used.has(`Area ${n}`)) n++;
  return `Area ${n}`;
}

function draftAreaColor(): string {
  if (editingAreaId.value) {
    const area = areas.value.find((a) => a.id === editingAreaId.value);
    if (area) return normalizeAreaColor(area.color);
  }
  return nextPaletteColor([
    ...areas.value.map((a) => a.color),
    ...routes.value.map((r) => r.color),
  ]);
}

/** Commits draft area if it has ≥3 points. Returns whether an area was saved. */
function commitOutlineDraft() {
  if (areaDraft.value.length >= 3) {
    const ring = areaDraft.value.map((p) => [p[0], p[1]] as [number, number]);
    const id = editingAreaId.value;
    if (id) {
      areas.value = areas.value.map((a) => (a.id === id ? { ...a, ring } : a));
    } else {
      areas.value = [
        ...areas.value,
        {
          id: newAreaId(),
          name: nextAreaName(),
          color: draftAreaColor(),
          ring,
        },
      ];
    }
    areaDraft.value = [];
    editingAreaId.value = null;
    areaGeometrySnapshot = null;
    return true;
  }
  areaDraft.value = [];
  restoreAreaGeometrySnapshot();
  editingAreaId.value = null;
  return false;
}

/** POIs currently rendered on the map and allowed by layer toggles. */
function currentlyShownPois(): Poi[] {
  const byId = new Map<string, Poi>();
  for (const p of pois.value) {
    if (!isLayerEnabled(p)) continue;
    byId.set(p.id, p);
  }
  for (const id of markers.keys()) {
    if (byId.has(id)) continue;
    const p = poiById(id);
    if (!p || p.source === "campsite") continue;
    if (!isLayerEnabled(p)) continue;
    byId.set(id, p);
  }
  return [...byId.values()];
}

/** True if the POI start (or any route path point) lies inside the ring. */
function poiInsideOutline(p: Poi, ring: [number, number][]) {
  if (pointInPolygon(p.lat, p.lng, ring)) return true;
  if (p.type !== "route" || !p.path) return false;
  for (const [lat, lng] of p.path) {
    if (pointInPolygon(lat, lng, ring)) return true;
  }
  return false;
}

/**
 * Toggle shown POIs inside a ring: if all are already selected, remove only those;
 * otherwise add them. Other areas’ selections are left alone.
 */
function togglePoisInsideOutline(ring: [number, number][]) {
  if (ring.length < 3) return;
  if (!exportMode.value) exportMode.value = true;
  const inside = currentlyShownPois().filter((p) => poiInsideOutline(p, ring));
  if (!inside.length) return;
  const allSelected = inside.every((p) => selected.value.has(p.id));
  const next = new Set(selected.value);
  const byId = new Map(exportPoisById.value);
  if (allSelected) {
    for (const p of inside) {
      next.delete(p.id);
      byId.delete(p.id);
    }
  } else {
    for (const p of inside) {
      next.add(p.id);
      byId.set(p.id, p);
    }
  }
  exportPoisById.value = byId;
  selected.value = next;
  refreshMarkerSelection();
  syncMarkers();
}

function selectPoisInArea(id: string) {
  const area = areas.value.find((a) => a.id === id);
  if (!area || area.ring.length < 3) return;
  togglePoisInsideOutline(area.ring);
}

/** Deselect POIs named like "… Campsite - …". */
function excludeCampsiteLabeledPois() {
  const next = new Set(selected.value);
  const byId = new Map(exportPoisById.value);
  for (const id of [...next]) {
    const p = byId.get(id) ?? poiCache.get(id);
    if (!p || !isCampsiteLabeledPoi(p)) continue;
    next.delete(id);
    byId.delete(id);
  }
  exportPoisById.value = byId;
  selected.value = next;
}

/**
 * Convert selected “… Campsite - …” POIs into planned pins (draggable / deletable).
 * Drops them from the existing selection so they no longer count as neighbors.
 */
function convertCampsiteLabeledToPlanned() {
  const nextSelected = new Set(selected.value);
  const byId = new Map(exportPoisById.value);
  const added: Poi[] = [];
  const have = new Set(campsitePois.value.map((p) => p.id));
  for (const id of [...nextSelected]) {
    const p = byId.get(id) ?? poiCache.get(id);
    if (!p || !isCampsiteLabeledPoi(p)) continue;
    nextSelected.delete(id);
    byId.delete(id);
    if (have.has(p.id)) continue;
    added.push(
      normalizePoi({
        ...p,
        source: "campsite",
        name: p.name,
      }),
    );
    have.add(p.id);
  }
  if (!added.length && nextSelected.size === selected.value.size) return;
  exportPoisById.value = byId;
  selected.value = nextSelected;
  // Drop old (non-draggable) markers so syncMarkers recreates them as planned pins.
  for (const p of added) {
    const m = markers.get(p.id);
    if (!m) continue;
    removeMarkerFromHost(m);
    markers.delete(p.id);
  }
  // Lock first so recreated markers are born draggable.
  if (!campsiteEdit.value) {
    exportMode.value = true;
    campsiteEdit.value = true;
    sheetTab.value = "export";
    for (const p of exportPois.value) poiCache.set(p.id, p);
  }
  if (added.length) {
    campsitePois.value = [...campsitePois.value, ...added];
    refreshCampsiteConflicts();
  }
  syncMarkers();
  refreshMarkerSelection();
  nextTick(() => map?.invalidateSize());
}

/** PokéStop / Gym / Powerspot drop mode — map clicks must not edit areas or routes. */
function placingPoi(): boolean {
  const tool = placeTool.value;
  return tool === "pokestop" || tool === "gym" || tool === "powerspot";
}

function setPlaceTool(tool: PlaceTool) {
  if (tool === "outline") {
    startNewAreaDraw();
    return;
  }
  if (tool === "draw_route") {
    startNewRouteDraw();
    return;
  }
  if (placeTool.value === "outline") {
    commitOutlineDraft();
  }
  if (placeTool.value === "draw_route") {
    commitRouteDraft();
  }
  stopPlaceTool();
  editingAreaId.value = null;
  editingRouteId.value = null;
  placeTool.value = tool;
  proximityWarning.value = "";
  clearWarnCircle();
  if (!tool || !map) {
    renderOutline();
    renderDrawnRoutes();
    return;
  }
  renderOutline();
  renderDrawnRoutes();
  startPlacePoi(tool);
}

/** Toolbar “Add area”: always start a new polygon (does not edit an existing one). */
function startNewAreaDraw() {
  if (placeTool.value === "outline") {
    commitOutlineDraft();
  }
  if (placeTool.value === "draw_route") {
    commitRouteDraft();
  }
  stopPlaceTool();
  editingAreaId.value = null;
  editingRouteId.value = null;
  areaDraft.value = [];
  placeTool.value = "outline";
  proximityWarning.value = "";
  clearWarnCircle();
  startOutlineDraw();
}

function selectArea(id: string) {
  selectedAreaId.value = id;
  applyAreaHighlight();
}

function applyAreaHighlight() {
  if (!outlineLayer) return;
  const selected = selectedAreaId.value;
  outlineLayer.eachLayer((layer) => {
    const id = (layer as Polygon & { areaId?: string }).areaId;
    if (!id || typeof (layer as Polygon).setStyle !== "function") return;
    const area = areas.value.find((a) => a.id === id);
    const color = normalizeAreaColor(area?.color);
    const highlighted = id === selected;
    (layer as Polygon).setStyle({
      color,
      weight: highlighted ? 3 : 2,
      fillColor: color,
      fillOpacity: highlighted ? 0.28 : 0.12,
    });
  });
}

function areaPopupContent(id: string) {
  const area = areas.value.find((a) => a.id === id);
  if (!area) return "";
  const inside = currentlyShownPois().filter((p) => poiInsideOutline(p, area.ring));
  const allInsideSelected = inside.length > 0 && inside.every((p) => selected.value.has(p.id));
  return areaPopupHtml(area, inside.length, allInsideSelected);
}

function syncAreaPopupContent(layer: Polygon, id: string) {
  const popup = layer.getPopup();
  if (!popup?.isOpen()) return;
  suppressAreaPopupClose = true;
  try {
    popup.setContent(areaPopupContent(id));
  } finally {
    suppressAreaPopupClose = false;
  }
}

function ensureAreaPopupActions(layer: Polygon, id: string) {
  const root = layer.getPopup()?.getElement();
  if (!root || root.dataset.areaPopupActions === "1") return;
  root.dataset.areaPopupActions = "1";
  root.addEventListener("click", (ev) => {
    const t = ev.target as HTMLElement | null;
    if (!t) return;
    if (t.closest("[data-area-edit]")) {
      ev.preventDefault();
      ev.stopPropagation();
      layer.closePopup();
      editArea(id);
      return;
    }
    if (t.closest("[data-area-select-pois]")) {
      ev.preventDefault();
      ev.stopPropagation();
      if ((t.closest("[data-area-select-pois]") as HTMLButtonElement).disabled) return;
      selectPoisInArea(id);
      syncAreaPopupContent(layer, id);
      return;
    }
    if (t.closest("[data-area-delete]")) {
      ev.preventDefault();
      ev.stopPropagation();
      layer.closePopup();
      deleteArea(id);
    }
  });
}

function attachAreaPopup(layer: Polygon, id: string) {
  layer.bindPopup(() => areaPopupContent(id), POI_POPUP_OPTS);
  layer.on("popupopen", () => {
    areaPopupLayer = layer;
    ensureAreaPopupActions(layer, id);
    nextTick(() => {
      if (layer.getPopup()?.isOpen()) syncAreaPopupContent(layer, id);
    });
  });
  layer.on("popupclose", () => {
    if (areaPopupLayer === layer) areaPopupLayer = null;
    if (suppressAreaPopupClose) return;
    if (selectedAreaId.value === id && editingAreaId.value !== id) {
      selectedAreaId.value = null;
      applyAreaHighlight();
    }
  });
}

function editArea(id: string) {
  const area = areas.value.find((a) => a.id === id);
  if (!area) return;
  selectedAreaId.value = id;
  if (placeTool.value === "outline") {
    commitOutlineDraft();
  }
  if (placeTool.value === "draw_route") {
    commitRouteDraft();
  }
  stopPlaceTool();
  editingRouteId.value = null;
  editingAreaId.value = id;
  placeTool.value = "outline";
  proximityWarning.value = "";
  clearWarnCircle();
  startOutlineDraw();
}

/** Commit the in-progress area draft and leave edit/draw mode. */
function finishAreaEdit() {
  if (placeTool.value !== "outline") return;
  commitOutlineDraft();
  placeTool.value = null;
  stopPlaceTool();
  editingAreaId.value = null;
  renderOutline();
  renderDrawnRoutes();
}

/** Toolbar “Add route”: always start a new polyline (does not edit an existing one). */
function startNewRouteDraw() {
  if (placeTool.value === "outline") {
    commitOutlineDraft();
  }
  if (placeTool.value === "draw_route") {
    commitRouteDraft();
  }
  stopPlaceTool();
  editingAreaId.value = null;
  editingRouteId.value = null;
  routeDraft.value = [];
  placeTool.value = "draw_route";
  proximityWarning.value = "";
  clearWarnCircle();
  startRouteDraw();
}

function editRoute(id: string) {
  const route = routes.value.find((r) => r.id === id);
  if (!route) return;
  if (placeTool.value === "outline") {
    commitOutlineDraft();
  }
  if (placeTool.value === "draw_route") {
    commitRouteDraft();
  }
  stopPlaceTool();
  editingAreaId.value = null;
  editingRouteId.value = id;
  placeTool.value = "draw_route";
  proximityWarning.value = "";
  clearWarnCircle();
  startRouteDraw();
}

/** Commit the in-progress route draft and leave edit/draw mode. */
function finishRouteEdit() {
  if (placeTool.value !== "draw_route") return;
  commitRouteDraft();
  placeTool.value = null;
  stopPlaceTool();
  editingRouteId.value = null;
  renderDrawnRoutes();
  renderOutline();
}

function renameRoute(id: string, name: string) {
  const trimmed = name.trim() || "Route";
  routes.value = routes.value.map((r) => (r.id === id ? { ...r, name: trimmed } : r));
  renderDrawnRoutes();
}

function setRouteColor(id: string, color: string) {
  const next = normalizeAreaColor(color);
  routes.value = routes.value.map((r) => (r.id === id ? { ...r, color: next } : r));
  renderDrawnRoutes();
}

function deleteRoute(id: string) {
  if (editingRouteId.value === id) {
    routeDraft.value = [];
    editingRouteId.value = null;
    routeGeometrySnapshot = null;
    if (placeTool.value === "draw_route") {
      placeTool.value = null;
      stopPlaceTool();
    }
  }
  routes.value = routes.value.filter((r) => r.id !== id);
  renderDrawnRoutes();
}

function focusRoute(id: string) {
  const route = routes.value.find((r) => r.id === id);
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!route || !map || !L || route.path.length < 2) return;
  map.fitBounds(L.latLngBounds(route.path.map(([lat, lng]) => L.latLng(lat, lng))), {
    padding: [48, 48],
    maxZoom: 18,
  });
}

function renameArea(id: string, name: string) {
  const trimmed = name.trim() || "Area";
  areas.value = areas.value.map((a) => (a.id === id ? { ...a, name: trimmed } : a));
  renderOutline();
}

function setAreaColor(id: string, color: string) {
  const next = normalizeAreaColor(color);
  areas.value = areas.value.map((a) => (a.id === id ? { ...a, color: next } : a));
  renderOutline();
}

function deleteArea(id: string) {
  if (selectedAreaId.value === id) selectedAreaId.value = null;
  if (editingAreaId.value === id) {
    areaDraft.value = [];
    editingAreaId.value = null;
    areaGeometrySnapshot = null;
    if (placeTool.value === "outline") {
      placeTool.value = null;
      stopPlaceTool();
    }
  }
  areas.value = areas.value.filter((a) => a.id !== id);
  renderOutline();
}

function focusArea(id: string) {
  const area = areas.value.find((a) => a.id === id);
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!area || !map || !L || area.ring.length < 2) return;
  map.fitBounds(L.latLngBounds(area.ring.map(([lat, lng]) => L.latLng(lat, lng))), {
    padding: [48, 48],
    maxZoom: 18,
  });
}

function stopPlaceTool() {
  stopPlaceSession?.();
  stopPlaceSession = null;
  if (map) map.getContainer().style.cursor = "";
}

function newCampsiteId() {
  return `camp-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 7)}`;
}

/** Enabled min-spacing rules. Campsite spacing stays on as the default when neither ring is enabled. */
function spacingRules(): RadiusOverlayDef[] {
  const active = RADIUS_OVERLAYS.filter((d) => d.spacing && radiusOverlays.value[d.id]);
  if (active.length) return active;
  return RADIUS_OVERLAYS.filter((d) => d.spacing && d.id === "wayfarer");
}

function spacingConflict(lat: number, lng: number, excludeId?: string) {
  let best: { poi: Poi; meters: number; limit: number } | null = null;
  for (const def of spacingRules()) {
    const peers = [...radiusSourceFor(def).values()].filter((p) => p.id !== excludeId);
    const near = findNearbyPoi(lat, lng, peers, excludeId, def.meters);
    if (!near) continue;
    if (!best || near.meters < best.meters) best = { ...near, limit: def.meters };
  }
  return best;
}

function spacingWarning(near: { poi: Poi; meters: number; limit: number }) {
  return `Within ${near.limit}m of “${near.poi.name}” (${Math.round(near.meters)}m)`;
}

function refreshCampsiteConflicts() {
  const next = new Set<string>();
  let warn = "";
  for (const p of campsitePois.value) {
    const near = spacingConflict(p.lat, p.lng, p.id);
    if (!near) continue;
    next.add(p.id);
    if (!warn) warn = spacingWarning(near);
  }
  campsiteConflicts.value = next;
  proximityWarning.value = warn;
  if (!next.size) clearWarnCircle();
}

function flashCampsiteNote(msg: string) {
  campsiteNote.value = msg;
  if (campsiteNoteTimer) clearTimeout(campsiteNoteTimer);
  campsiteNoteTimer = setTimeout(() => {
    campsiteNote.value = "";
    campsiteNoteTimer = null;
  }, 7000);
}

function startPlacePoi(type: "pokestop" | "gym" | "powerspot") {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!map || !L) return;
  map.getContainer().style.cursor = "crosshair";

  const onClick = (e: LeafletMouseEvent) => {
    L.DomEvent.stopPropagation(e);
    const labels = { pokestop: "Planned PokéStop", gym: "Planned Gym", powerspot: "Planned Powerspot" };
    const p: Poi = {
      id: newCampsiteId(),
      type,
      name: labels[type],
      icon: "",
      lat: e.latlng.lat,
      lng: e.latlng.lng,
      source: "campsite",
    };
    campsitePois.value = [...campsitePois.value, p];
    if (campsitePois.value.length === CAMPSITE_CA_SOFT_LIMIT) {
      flashCampsiteNote(
        `Community Ambassadors can usually submit up to ${CAMPSITE_CA_SOFT_LIMIT} POIs. You can keep placing for planning.`,
      );
    }
    refreshCampsiteConflicts();
    if (campsiteConflicts.value.has(p.id)) {
      showWarnCircle(p.lat, p.lng);
    } else {
      clearWarnCircle();
    }
  };

  map.on("click", onClick);
  stopPlaceSession = () => {
    map?.off("click", onClick);
  };
}

function startOutlineDraw() {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!map || !L) return;
  map.getContainer().style.cursor = "crosshair";
  if (editingAreaId.value) {
    const area = areas.value.find((a) => a.id === editingAreaId.value);
    areaDraft.value = area
      ? area.ring.map((p) => [p[0], p[1]] as [number, number])
      : [];
  }
  snapshotAreaGeometry();
  renderOutline();
  renderDrawnRoutes();

  const finish = () => {
    commitOutlineDraft();
    placeTool.value = null;
    stopPlaceTool();
    renderOutline();
    renderDrawnRoutes();
  };

  const cancel = () => {
    areaDraft.value = [];
    placeTool.value = null;
    stopPlaceTool();
    restoreAreaGeometrySnapshot();
    editingAreaId.value = null;
    renderOutline();
    renderDrawnRoutes();
  };

  const onClick = (e: LeafletMouseEvent) => {
    const t = e.originalEvent.target as HTMLElement | null;
    if (t?.closest?.(OUTLINE_HANDLE_SEL)) return;
    L.DomEvent.stopPropagation(e);
    const pts = areaDraft.value;
    if (pts.length >= 3) {
      const first = L.latLng(pts[0][0], pts[0][1]);
      if (first.distanceTo(e.latlng) < 20) {
        finish();
        return;
      }
    }
    areaDraft.value = [...pts, [e.latlng.lat, e.latlng.lng]];
    renderOutline();
  };

  const onDblClick = (e: LeafletMouseEvent) => {
    const t = e.originalEvent.target as HTMLElement | null;
    if (t?.closest?.(OUTLINE_HANDLE_SEL)) return;
    L.DomEvent.stopPropagation(e);
    L.DomEvent.preventDefault(e.originalEvent);
    finish();
  };

  const onKeyDown = (ev: KeyboardEvent) => {
    if (ev.key === "Escape") {
      cancel();
    } else if ((ev.key === "Backspace" || ev.key === "Delete") && areaDraft.value.length) {
      ev.preventDefault();
      areaDraft.value = areaDraft.value.slice(0, -1);
      renderOutline();
    }
  };

  map.on("click", onClick);
  map.on("dblclick", onDblClick);
  document.addEventListener("keydown", onKeyDown);
  const wasDbl = map.doubleClickZoom.enabled();
  if (wasDbl) map.doubleClickZoom.disable();

  stopPlaceSession = () => {
    map?.off("click", onClick);
    map?.off("dblclick", onDblClick);
    document.removeEventListener("keydown", onKeyDown);
    if (wasDbl) map?.doubleClickZoom.enable();
    if (map) map.getContainer().style.cursor = "";
  };
}

function syncOutlineShape(pts: [number, number][]) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!L || !outlineShape) return;
  const latlngs = pts.map(([lat, lng]) => L.latLng(lat, lng));
  const editing = placeTool.value === "outline";
  if (editing && pts.length >= 3) {
    outlineShape.setLatLngs([...latlngs, latlngs[0]]);
  } else {
    outlineShape.setLatLngs(latlngs);
  }
  if (outlineFill) outlineFill.setLatLngs(latlngs);
}

function addCommittedAreaPolygon(
  L: typeof import("leaflet").default,
  area: MapArea,
  interactive: boolean,
) {
  if (!outlineLayer || area.ring.length < 3) return;
  const color = normalizeAreaColor(area.color);
  const latlngs = area.ring.map(([lat, lng]) => L.latLng(lat, lng));
  const highlighted = selectedAreaId.value === area.id;
  const poly = L.polygon(latlngs, {
    color,
    weight: highlighted ? 3 : 2,
    fillColor: color,
    fillOpacity: highlighted ? 0.28 : 0.12,
    interactive,
  });
  (poly as Polygon & { areaId?: string }).areaId = area.id;
  if (interactive) {
    // mousedown would focus the SVG path and the browser draws a rectangle
    // around its bounding box. Highlight stays on the polygon itself.
    poly.on("mousedown", (ev) => {
      L.DomEvent.preventDefault(ev);
    });
    attachAreaPopup(poly, area.id);
    poly.on("click", (ev) => {
      L.DomEvent.stopPropagation(ev);
      selectArea(area.id);
      poly.openPopup(ev.latlng);
    });
  }
  outlineLayer.addLayer(poly);
  for (const ll of latlngs) {
    outlineLayer.addLayer(
      L.circleMarker(ll, {
        radius: 4,
        color,
        fillColor: "#fff",
        fillOpacity: 1,
        weight: 2,
        interactive: false,
      }),
    );
  }
}

function renderOutline() {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!outlineLayer || !L || outlineDragging) return;
  suppressAreaPopupClose = true;
  outlineLayer.clearLayers();
  suppressAreaPopupClose = false;
  outlineShape = null;
  outlineFill = null;
  const editing = placeTool.value === "outline";
  const color = draftAreaColor();

  const areasClickable = !editing && placeTool.value !== "draw_route" && !placingPoi();
  for (const area of areas.value) {
    if (editing && editingAreaId.value === area.id) continue;
    addCommittedAreaPolygon(L, area, areasClickable);
  }

  if (!editing) return;

  const pts = areaDraft.value;
  if (!pts.length) return;
  const latlngs = pts.map(([lat, lng]) => L.latLng(lat, lng));

  if (pts.length >= 2) {
    const ring = pts.length >= 3 ? [...latlngs, latlngs[0]] : latlngs;
    outlineShape = L.polyline(ring, {
      color,
      weight: 3,
      dashArray: "6 4",
    });
    outlineLayer.addLayer(outlineShape);
    if (pts.length >= 3) {
      outlineFill = L.polygon(latlngs, {
        color,
        weight: 0,
        fillColor: color,
        fillOpacity: 0.1,
        interactive: false,
      });
      outlineLayer.addLayer(outlineFill);
    }
  }

  latlngs.forEach((ll, index) => {
    const vertex = L.marker(ll, {
      draggable: true,
      autoPan: true,
      zIndexOffset: 1200,
      icon: L.divIcon({
        className: "outline-vertex-wrap",
        html: `<div class="outline-vertex${index === 0 ? " outline-vertex-first" : ""}" style="border-color:${index === 0 ? "#f0a202" : color}" title="Drag to move · double-click to remove"></div>`,
        iconSize: [16, 16],
        iconAnchor: [8, 8],
      }),
    });
    vertex.on("click", (ev) => L.DomEvent.stopPropagation(ev));
    vertex.on("dblclick", (ev) => {
      L.DomEvent.stopPropagation(ev);
      L.DomEvent.preventDefault(ev.originalEvent);
      areaDraft.value = areaDraft.value.filter((_, i) => i !== index);
      renderOutline();
    });
    vertex.on("dragstart", () => {
      outlineDragging = true;
    });
    vertex.on("drag", (ev) => {
      const pos = (ev.target as Marker).getLatLng();
      const next = areaDraft.value.map((p, i) =>
        i === index ? ([pos.lat, pos.lng] as [number, number]) : p,
      );
      areaDraft.value = next;
      syncOutlineShape(next);
    });
    vertex.on("dragend", () => {
      outlineDragging = false;
      renderOutline();
    });
    outlineLayer!.addLayer(vertex);
  });

  if (pts.length >= 2) {
    addOutlineMidpointHandles(L, latlngs, color);
  }
}

const OUTLINE_HANDLE_SEL = ".outline-vertex, .outline-vertex-wrap, .outline-midpoint, .outline-midpoint-wrap";

/** Mid-edge handles: drag to insert a vertex and split that segment. */
function addOutlineMidpointHandles(
  L: typeof import("leaflet").default,
  latlngs: import("leaflet").LatLng[],
  color: string,
) {
  if (!outlineLayer) return;
  const n = latlngs.length;
  const edges: { a: number; b: number; insertAt: number }[] = [];
  for (let i = 0; i < n - 1; i++) {
    edges.push({ a: i, b: i + 1, insertAt: i + 1 });
  }
  // Closing edge when the ring is shown (≥3 points).
  if (n >= 3) {
    edges.push({ a: n - 1, b: 0, insertAt: n });
  }

  for (const edge of edges) {
    const a = latlngs[edge.a];
    const b = latlngs[edge.b];
    const mid = L.latLng((a.lat + b.lat) / 2, (a.lng + b.lng) / 2);
    let liveIndex: number | null = null;
    let suppressClick = false;

    const marker = L.marker(mid, {
      draggable: true,
      autoPan: true,
      zIndexOffset: 1100,
      icon: L.divIcon({
        className: "outline-midpoint-wrap",
        html: `<div class="outline-midpoint" style="border-color:${color};background:${color}59" title="Drag or click to split edge"></div>`,
        iconSize: [12, 12],
        iconAnchor: [6, 6],
      }),
    });

    marker.on("click", (ev) => {
      L.DomEvent.stopPropagation(ev);
      if (suppressClick) {
        suppressClick = false;
        return;
      }
      // Click inserts a vertex in place (no drag needed).
      const pos = marker.getLatLng();
      const next = [...areaDraft.value];
      next.splice(edge.insertAt, 0, [pos.lat, pos.lng]);
      areaDraft.value = next;
      renderOutline();
    });
    marker.on("dblclick", (ev) => {
      L.DomEvent.stopPropagation(ev);
      L.DomEvent.preventDefault(ev.originalEvent);
    });
    marker.on("dragstart", () => {
      suppressClick = true;
      outlineDragging = true;
      const pos = marker.getLatLng();
      const next = [...areaDraft.value];
      next.splice(edge.insertAt, 0, [pos.lat, pos.lng]);
      areaDraft.value = next;
      liveIndex = edge.insertAt;
      syncOutlineShape(next);
    });
    marker.on("drag", (ev) => {
      if (liveIndex == null) return;
      const pos = (ev.target as Marker).getLatLng();
      const next = areaDraft.value.map((p, i) =>
        i === liveIndex ? ([pos.lat, pos.lng] as [number, number]) : p,
      );
      areaDraft.value = next;
      syncOutlineShape(next);
    });
    marker.on("dragend", () => {
      outlineDragging = false;
      liveIndex = null;
      renderOutline();
    });
    outlineLayer.addLayer(marker);
  }
}

function snapshotRouteGeometry() {
  routeGeometrySnapshot = {
    id: editingRouteId.value,
    path: routeDraft.value.map((p) => [p[0], p[1]] as [number, number]),
  };
}

function restoreRouteGeometrySnapshot() {
  if (!routeGeometrySnapshot) return;
  const { id, path } = routeGeometrySnapshot;
  routeGeometrySnapshot = null;
  if (id) {
    routes.value = routes.value.map((r) =>
      r.id === id ? { ...r, path: path.map((p) => [p[0], p[1]] as [number, number]) } : r,
    );
  }
}

function newRouteId() {
  return `route-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 7)}`;
}

function nextRouteName() {
  const used = new Set(routes.value.map((r) => r.name));
  let n = 1;
  while (used.has(`Route ${n}`)) n++;
  return `Route ${n}`;
}

function draftRouteColor(): string {
  if (editingRouteId.value) {
    const route = routes.value.find((r) => r.id === editingRouteId.value);
    if (route) return normalizeAreaColor(route.color);
  }
  // Prefer a different palette offset than areas so the first route ≠ first area.
  return nextPaletteColor(
    [
      ...areas.value.map((a) => a.color),
      ...routes.value.map((r) => r.color),
    ],
    1,
  );
}

/** Append first point at end if the draft is open, so both ends connect. */
function closeRouteLoopIfNeeded() {
  const pts = routeDraft.value;
  if (pts.length < 2) return;
  const first = pts[0];
  const last = pts[pts.length - 1];
  if (first[0] !== last[0] || first[1] !== last[1]) {
    routeDraft.value = [...pts, [first[0], first[1]] as [number, number]];
  }
}

/** Commits draft route if it has ≥2 points. Returns whether a route was saved. */
function commitRouteDraft() {
  if (routeDraft.value.length >= 2) {
    const path = routeDraft.value.map((p) => [p[0], p[1]] as [number, number]);
    const id = editingRouteId.value;
    if (id) {
      routes.value = routes.value.map((r) => (r.id === id ? { ...r, path } : r));
    } else {
      routes.value = [
        ...routes.value,
        {
          id: newRouteId(),
          name: nextRouteName(),
          color: draftRouteColor(),
          path,
        },
      ];
    }
    routeDraft.value = [];
    editingRouteId.value = null;
    routeGeometrySnapshot = null;
    return true;
  }
  routeDraft.value = [];
  restoreRouteGeometrySnapshot();
  editingRouteId.value = null;
  return false;
}

function startRouteDraw() {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!map || !L) return;
  map.getContainer().style.cursor = "crosshair";
  if (editingRouteId.value) {
    const route = routes.value.find((r) => r.id === editingRouteId.value);
    routeDraft.value = route
      ? route.path.map((p) => [p[0], p[1]] as [number, number])
      : [];
  }
  snapshotRouteGeometry();
  renderDrawnRoutes();
  renderOutline();

  const finish = () => {
    commitRouteDraft();
    placeTool.value = null;
    stopPlaceTool();
    editingRouteId.value = null;
    renderDrawnRoutes();
    renderOutline();
  };

  const cancel = () => {
    routeDraft.value = [];
    placeTool.value = null;
    stopPlaceTool();
    restoreRouteGeometrySnapshot();
    editingRouteId.value = null;
    renderDrawnRoutes();
    renderOutline();
  };

  const onClick = (e: LeafletMouseEvent) => {
    const t = e.originalEvent.target as HTMLElement | null;
    if (t?.closest?.(ROUTE_HANDLE_SEL)) return;
    L.DomEvent.stopPropagation(e);
    const pts = routeDraft.value;
    if (pts.length >= 2) {
      const last = L.latLng(pts[pts.length - 1][0], pts[pts.length - 1][1]);
      const first = L.latLng(pts[0][0], pts[0][1]);
      // Click near start closes the loop (connect both ends), then finishes.
      if (first.distanceTo(e.latlng) < 20) {
        closeRouteLoopIfNeeded();
        finish();
        return;
      }
      // Click near the current end finishes an open path.
      if (last.distanceTo(e.latlng) < 20) {
        finish();
        return;
      }
    }
    routeDraft.value = [...pts, [e.latlng.lat, e.latlng.lng]];
    renderDrawnRoutes();
  };

  const onDblClick = (e: LeafletMouseEvent) => {
    const t = e.originalEvent.target as HTMLElement | null;
    if (t?.closest?.(ROUTE_HANDLE_SEL)) return;
    L.DomEvent.stopPropagation(e);
    L.DomEvent.preventDefault(e.originalEvent);
    finish();
  };

  const onKeyDown = (ev: KeyboardEvent) => {
    if (ev.key === "Escape") {
      cancel();
    } else if ((ev.key === "Backspace" || ev.key === "Delete") && routeDraft.value.length) {
      ev.preventDefault();
      routeDraft.value = routeDraft.value.slice(0, -1);
      renderDrawnRoutes();
    }
  };

  map.on("click", onClick);
  map.on("dblclick", onDblClick);
  document.addEventListener("keydown", onKeyDown);
  const wasDbl = map.doubleClickZoom.enabled();
  if (wasDbl) map.doubleClickZoom.disable();

  stopPlaceSession = () => {
    map?.off("click", onClick);
    map?.off("dblclick", onDblClick);
    document.removeEventListener("keydown", onKeyDown);
    if (wasDbl) map?.doubleClickZoom.enable();
    if (map) map.getContainer().style.cursor = "";
  };
}

function syncRouteShape(pts: [number, number][]) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!L || !routeShape) return;
  routeShape.setLatLngs(pts.map(([lat, lng]) => L.latLng(lat, lng)));
}

function addCommittedRoutePolyline(
  L: typeof import("leaflet").default,
  route: MapRoute,
  interactive: boolean,
) {
  if (!drawnRoutesLayer || route.path.length < 2) return;
  const color = normalizeAreaColor(route.color);
  const latlngs = route.path.map(([lat, lng]) => L.latLng(lat, lng));
  const line = L.polyline(latlngs, {
    color,
    weight: 4,
    opacity: 0.9,
    interactive,
  });
  line.bindTooltip(route.name, {
    sticky: true,
    direction: "top",
    opacity: 0.95,
    className: "area-tooltip",
  });
  const onRouteClick = (ev: LeafletMouseEvent) => {
    L.DomEvent.stopPropagation(ev);
    editRoute(route.id);
  };
  if (interactive) {
    line.on("click", onRouteClick);
  }
  drawnRoutesLayer.addLayer(line);

  // Start flag always; end flag only when the path is open (not a loop).
  const start = L.marker(latlngs[0], {
    icon: routeStartIcon(L, false),
    interactive,
    zIndexOffset: 900,
  });
  start.bindTooltip(route.name, {
    direction: "top",
    opacity: 0.95,
    className: "area-tooltip",
  });
  if (interactive) start.on("click", onRouteClick);
  drawnRoutesLayer.addLayer(start);

  const endLl = latlngs[latlngs.length - 1];
  if (latlngs[0].distanceTo(endLl) > 4) {
    const end = L.marker(endLl, {
      icon: routeEndIcon(L, false),
      interactive,
      zIndexOffset: 900,
    });
    end.bindTooltip(`${route.name} (end)`, {
      direction: "top",
      opacity: 0.95,
      className: "area-tooltip",
    });
    if (interactive) end.on("click", onRouteClick);
    drawnRoutesLayer.addLayer(end);
  }
}

function renderDrawnRoutes() {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!drawnRoutesLayer || !L || routeDragging) return;
  drawnRoutesLayer.clearLayers();
  routeShape = null;
  const editing = placeTool.value === "draw_route";
  const color = draftRouteColor();

  const routesClickable = !editing && placeTool.value !== "outline" && !placingPoi();
  for (const route of routes.value) {
    if (editing && editingRouteId.value === route.id) continue;
    addCommittedRoutePolyline(L, route, routesClickable);
  }

  if (!editing) return;

  const pts = routeDraft.value;
  if (!pts.length) return;
  const latlngs = pts.map(([lat, lng]) => L.latLng(lat, lng));

  if (pts.length >= 2) {
    routeShape = L.polyline(latlngs, {
      color,
      weight: 4,
      dashArray: "6 4",
    });
    drawnRoutesLayer.addLayer(routeShape);
  }

  latlngs.forEach((ll, index) => {
    const isEnd = index === 0 || index === latlngs.length - 1;
    const vertex = L.marker(ll, {
      draggable: true,
      autoPan: true,
      zIndexOffset: 1200,
      icon: L.divIcon({
        className: "outline-vertex-wrap",
        html: `<div class="outline-vertex${isEnd ? " outline-vertex-first" : ""}" style="border-color:${isEnd ? "#f0a202" : color}" title="Drag to move · double-click to remove"></div>`,
        iconSize: [16, 16],
        iconAnchor: [8, 8],
      }),
    });
    vertex.on("click", (ev) => {
      L.DomEvent.stopPropagation(ev);
      // Vertex markers intercept map clicks — handle close/finish here.
      if (routeDraft.value.length < 2) return;
      if (index === 0) {
        closeRouteLoopIfNeeded();
        finishRouteEdit();
        return;
      }
      if (index === routeDraft.value.length - 1) {
        finishRouteEdit();
      }
    });
    vertex.on("dblclick", (ev) => {
      L.DomEvent.stopPropagation(ev);
      L.DomEvent.preventDefault(ev.originalEvent);
      routeDraft.value = routeDraft.value.filter((_, i) => i !== index);
      renderDrawnRoutes();
    });
    vertex.on("dragstart", () => {
      routeDragging = true;
    });
    vertex.on("drag", (ev) => {
      const pos = (ev.target as Marker).getLatLng();
      const next = routeDraft.value.map((p, i) =>
        i === index ? ([pos.lat, pos.lng] as [number, number]) : p,
      );
      routeDraft.value = next;
      syncRouteShape(next);
    });
    vertex.on("dragend", () => {
      routeDragging = false;
      renderDrawnRoutes();
    });
    drawnRoutesLayer!.addLayer(vertex);
  });

  if (pts.length >= 2) {
    addRouteMidpointHandles(L, latlngs, color);
  }
}

const ROUTE_HANDLE_SEL = ".outline-vertex, .outline-vertex-wrap, .outline-midpoint, .outline-midpoint-wrap";

/** Mid-edge handles for open polylines (no closing edge). */
function addRouteMidpointHandles(
  L: typeof import("leaflet").default,
  latlngs: import("leaflet").LatLng[],
  color: string,
) {
  if (!drawnRoutesLayer) return;
  const n = latlngs.length;
  for (let i = 0; i < n - 1; i++) {
    const insertAt = i + 1;
    const a = latlngs[i];
    const b = latlngs[i + 1];
    const mid = L.latLng((a.lat + b.lat) / 2, (a.lng + b.lng) / 2);
    let liveIndex: number | null = null;
    let suppressClick = false;

    const marker = L.marker(mid, {
      draggable: true,
      autoPan: true,
      zIndexOffset: 1100,
      icon: L.divIcon({
        className: "outline-midpoint-wrap",
        html: `<div class="outline-midpoint" style="border-color:${color};background:${color}59" title="Drag or click to split edge"></div>`,
        iconSize: [12, 12],
        iconAnchor: [6, 6],
      }),
    });

    marker.on("click", (ev) => {
      L.DomEvent.stopPropagation(ev);
      if (suppressClick) {
        suppressClick = false;
        return;
      }
      const pos = marker.getLatLng();
      const next = [...routeDraft.value];
      next.splice(insertAt, 0, [pos.lat, pos.lng]);
      routeDraft.value = next;
      renderDrawnRoutes();
    });
    marker.on("dblclick", (ev) => {
      L.DomEvent.stopPropagation(ev);
      L.DomEvent.preventDefault(ev.originalEvent);
    });
    marker.on("dragstart", () => {
      suppressClick = true;
      routeDragging = true;
      const pos = marker.getLatLng();
      const next = [...routeDraft.value];
      next.splice(insertAt, 0, [pos.lat, pos.lng]);
      routeDraft.value = next;
      liveIndex = insertAt;
      syncRouteShape(next);
    });
    marker.on("drag", (ev) => {
      if (liveIndex == null) return;
      const pos = (ev.target as Marker).getLatLng();
      const next = routeDraft.value.map((p, i) =>
        i === liveIndex ? ([pos.lat, pos.lng] as [number, number]) : p,
      );
      routeDraft.value = next;
      syncRouteShape(next);
    });
    marker.on("dragend", () => {
      routeDragging = false;
      liveIndex = null;
      renderDrawnRoutes();
    });
    drawnRoutesLayer.addLayer(marker);
  }
}

function clearSelection() {
  if (!selected.value.size) return;
  selected.value = new Set();
  exportPoisById.value = new Map();
  refreshMarkerSelection();
  syncMarkers();
  nextTick(() => map?.invalidateSize());
}

function clearCampsitePois() {
  campsitePois.value = [];
  campsiteConflicts.value = new Set();
  proximityWarning.value = "";
  clearWarnCircle();
  syncMarkers();
}

function removeCampsitePoi(id: string) {
  campsitePois.value = campsitePois.value.filter((p) => p.id !== id);
  refreshCampsiteConflicts();
  syncMarkers();
}

function showWarnCircle(lat: number, lng: number) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!map || !L) return;
  clearWarnCircle();
  warnCircle = L.circleMarker([lat, lng], {
    radius: 18,
    color: "#e74c3c",
    weight: 2,
    fillColor: "#e74c3c",
    fillOpacity: 0.2,
  });
  warnCircle.addTo(map);
}

function clearWarnCircle() {
  if (warnCircle && map) {
    map.removeLayer(warnCircle);
    warnCircle = null;
  }
}

function visibleMapPois(desired?: Map<string, Poi>): Map<string, Poi> {
  if (desired) return desired;
  const source = new Map<string, Poi>();
  for (const [id] of markers) {
    const p =
      campsitePois.value.find((c) => c.id === id) ??
      exportPoisById.value.get(id) ??
      poiCache.get(id) ??
      pois.value.find((poi) => poi.id === id);
    if (p) source.set(id, p);
  }
  return source;
}

/** Every range, including campsite spacing, uses the POIs currently on the map. */
function radiusSourceFor(_def: RadiusOverlayDef, desired?: Map<string, Poi>): Map<string, Poi> {
  return visibleMapPois(desired);
}

function syncProximityRadii(desired?: Map<string, Poi>) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!proximityRadiiLayer || !L) return;
  proximityRadiiLayer.clearLayers();
  if (!anyRadiusOverlayEnabled(radiusOverlays.value)) return;

  const active = RADIUS_OVERLAYS.filter((d) => radiusOverlays.value[d.id]);
  // Draw largest first so smaller rings stay visible on top.
  const ordered = [...active].sort((a, b) => b.meters - a.meters);
  for (const def of ordered) {
    for (const p of radiusSourceFor(def, desired).values()) {
      if (!radiusOverlayApplies(def, p)) continue;
      L.circle([p.lat, p.lng], {
        radius: def.meters,
        color: def.color,
        weight: 1,
        opacity: 0.55,
        fillColor: def.color,
        fillOpacity: 0.06,
        interactive: false,
      }).addTo(proximityRadiiLayer);
    }
  }
}

function importPlan(plan: CampfirePlan) {
  exportMode.value = true;
  const byId = new Map<string, Poi>();
  const ids: string[] = [];
  for (const p of plan.existingPois) {
    const n = normalizePoi(p);
    byId.set(n.id, n);
    poiCache.set(n.id, n);
    ids.push(n.id);
  }
  exportPoisById.value = byId;
  selected.value = new Set(ids);
  campsitePois.value = plan.campsitePois.map((p) => normalizePoi({ ...p, source: "campsite" }));
  // Saved powerspots are already in the file. Show them even without Wayfarer auth
  // (auth is only required to fetch live powerspots).
  const importedPowerspots = [...byId.values(), ...campsitePois.value].filter(
    (p) => p.type === "powerspot",
  );
  if (importedPowerspots.length) {
    enabled.value = { ...enabled.value, powerspot: true };
    if (importedPowerspots.some((p) => isInactivePowerspot(p))) {
      showInactivePowerspots.value = true;
    }
  }
  areas.value = plan.areas
    .filter((a) => a.ring.length >= 3)
    .map((a) => ({
      id: a.id,
      name: a.name,
      color: normalizeAreaColor(a.color),
      ring: a.ring.map((p) => [p[0], p[1]] as [number, number]),
    }));
  areaDraft.value = [];
  editingAreaId.value = null;
  areaGeometrySnapshot = null;
  routes.value = plan.routes
    .filter((r) => r.path.length >= 2)
    .map((r) => ({
      id: r.id,
      name: r.name,
      color: normalizeAreaColor(r.color),
      path: r.path.map((p) => [p[0], p[1]] as [number, number]),
    }));
  routeDraft.value = [];
  editingRouteId.value = null;
  routeGeometrySnapshot = null;
  try {
    const settings: ExportSettings = {
      ...DEFAULT_EXPORT_SETTINGS,
      ...plan.exportSettings,
      mapName: plan.mapName,
      fileName: plan.fileName,
      includeTypes: {
        ...DEFAULT_EXPORT_SETTINGS.includeTypes,
        ...plan.exportSettings.includeTypes,
      },
      layers: normalizeExportLayers(plan.layers),
    };
    localStorage.setItem("campfire-export.exportSettings", JSON.stringify(settings));
  } catch {
    /* ignore */
  }
  enterCampsiteEdit();
  renderOutline();
  renderDrawnRoutes();
  if (map && (ids.length || campsitePois.value.length || areas.value.length || routes.value.length)) {
    const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
    if (L) {
      const pts: [number, number][] = [];
      for (const p of [...exportPois.value, ...campsitePois.value]) pts.push([p.lat, p.lng]);
      for (const a of areas.value) pts.push(...a.ring);
      for (const r of routes.value) pts.push(...r.path);
      if (pts.length) {
        map.fitBounds(L.latLngBounds(pts.map(([lat, lng]) => L.latLng(lat, lng))), {
          padding: [48, 48],
          maxZoom: 18,
        });
      }
    }
  }
}

function applyBaseLayer(id: string) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!map || !L) return;
  if (baseTileLayer) {
    map.removeLayer(baseTileLayer);
    baseTileLayer = null;
  }
  if (isHybridBaseMap(id)) {
    const group = L.layerGroup();
    for (const layer of HYBRID_BASE_LAYERS) {
      L.tileLayer(layer.url, {
        attribution: layer.attribution,
        maxZoom: layer.maxZoom,
        subdomains: layer.subdomains ?? "abc",
      }).addTo(group);
    }
    group.addTo(map);
    baseTileLayer = group;
    return;
  }
  const def = getBaseMap(id);
  baseTileLayer = L.tileLayer(withCartoApiKey(def.url, cartoApiKey.value), {
    attribution: def.attribution,
    maxZoom: def.maxZoom,
    subdomains: def.subdomains ?? "abc",
  });
  baseTileLayer.addTo(map);
}

function togglePoi(p: Poi) {
  if (!exportMode.value) {
    exportMode.value = true;
  }
  const next = new Set(selected.value);
  if (next.has(p.id)) {
    next.delete(p.id);
    forgetExportPoi(p.id);
  } else {
    next.add(p.id);
    rememberExportPoi(p);
  }
  selected.value = next;
}

function onSidebarPoiClick(p: Poi, ev?: MouseEvent, exportSelect = false) {
  if (exportSelect || ev?.shiftKey) {
    togglePoi(p);
  }
  focusPoi(p);
}

function focusPoi(p: Poi) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!map || !L || !cluster) return;
  const poi = resolvePoi(p);

  if (poi.type === "route" && poi.path && poi.path.length > 1) {
    expandRoute(poi);
    const bounds = L.latLngBounds(poi.path.map(([lat, lng]) => L.latLng(lat, lng)));
    map.fitBounds(bounds, { padding: [48, 48], maxZoom: 18 });
    const marker = markers.get(poi.id);
    if (!marker) return;
    map.once("moveend", () => {
      cluster?.zoomToShowLayer(marker, () => {
        marker.openPopup();
      });
    });
    return;
  }

  const marker = markers.get(poi.id);
  if (marker) {
    cluster.zoomToShowLayer(marker, () => {
      marker.openPopup();
    });
    return;
  }

  map.setView([poi.lat, poi.lng], Math.max(map.getZoom(), DEFAULT_MAP_ZOOM));
}

function poiById(id: string): Poi | undefined {
  return (
    campsitePois.value.find((c) => c.id === id) ??
    poiCache.get(id) ??
    exportPoisById.value.get(id) ??
    pois.value.find((p) => p.id === id)
  );
}

function resolvePoi(p: Poi) {
  return poiById(p.id) ?? p;
}

function attachExportSelect(layer: Layer, p: Poi) {
  attachExportGestures(layer, () => togglePoi(resolvePoi(p)));
}

function rememberExportPoi(p: Poi) {
  exportPoisById.value = new Map(exportPoisById.value).set(p.id, p);
}

function forgetExportPoi(id: string) {
  if (!exportPoisById.value.has(id)) return;
  const next = new Map(exportPoisById.value);
  next.delete(id);
  exportPoisById.value = next;
}

function refreshExportPoisFromViewport() {
  if (exportPoisById.value.size === 0) return;
  const next = new Map(exportPoisById.value);
  for (const p of pois.value) {
    if (selected.value.has(p.id)) {
      next.set(p.id, p);
    }
  }
  exportPoisById.value = next;
}

function persistMapView() {
  if (!map) return;
  const center = map.getCenter();
  writeStoredMapView(center.lat, center.lng, map.getZoom());
}

function scheduleLoad() {
  if (campsiteEdit.value) return;
  if (loadTimer) clearTimeout(loadTimer);
  loadTimer = setTimeout(() => {
    loadPois();
  }, 400);
}

function onRequestPowerspotAuth() {
  pendingPowerspotEnable = true;
  openSettings();
}

function onWayfarerSave(payload: { enabled: boolean; session: string; xsrfToken: string }) {
  if (!saveWayfarer(payload)) return;
  if (pendingPowerspotEnable && wayfarerReady.value) {
    pendingPowerspotEnable = false;
    enabled.value = { ...enabled.value, powerspot: true };
  }
  if (!payload.enabled) {
    disablePowerspotLayer();
  }
  closeSettings();
  scheduleLoad();
}

function onWayfarerClear() {
  clearWayfarer();
  disablePowerspotLayer();
  scheduleLoad();
}

function disablePowerspotLayer() {
  pendingPowerspotEnable = false;
  enabled.value = { ...enabled.value, powerspot: false };
  for (const [id, p] of [...poiCache.entries()]) {
    if (p.type === "powerspot") poiCache.delete(id);
  }
  const nextSelected = new Set(selected.value);
  const nextExport = new Map(exportPoisById.value);
  for (const [id, p] of nextExport) {
    if (p.type === "powerspot") {
      nextSelected.delete(id);
      nextExport.delete(id);
    }
  }
  exportPoisById.value = nextExport;
  selected.value = nextSelected;
  if (map) {
    pois.value = poisInBounds(map.getBounds());
  }
  syncMarkers();
}

function goToPlace(place: PlaceResult) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!map || !L) return;
  const sw = L.latLng(place.south, place.west);
  const ne = L.latLng(place.north, place.east);
  if (place.south !== place.north || place.west !== place.east) {
    map.fitBounds(L.latLngBounds(sw, ne), { maxZoom: 17, padding: [40, 40] });
  } else {
    map.setView([place.lat, place.lng], DEFAULT_MAP_ZOOM);
  }
}

function requestTypes(): PoiType[] {
  if (canLoadPowerspots()) return ALL_TYPES;
  return ALL_TYPES.filter((t) => t !== "powerspot");
}

async function loadPois() {
  if (!map) return;
  if (campsiteEdit.value) {
    loading.value = false;
    syncMarkers();
    return;
  }
  const seq = ++loadSeq;
  const b = map.getBounds();
  const bbox = [b.getSouth(), b.getWest(), b.getNorth(), b.getEast()].join(",");
  loading.value = true;
  error.value = "";
  try {
    const types = requestTypes().join(",");
    const res = await fetch(
      `${config.public.apiBase}/api/pois?bbox=${encodeURIComponent(bbox)}&types=${encodeURIComponent(types)}`,
      { headers: wayfarerHeaders() },
    );
    if (!res.ok) {
      if (res.status === 401 || res.status === 403) {
        invalidateWayfarer();
        enabled.value = { ...enabled.value, powerspot: false };
        openSettings();
        throw new Error("Wayfarer session rejected. Paste fresh SESSION and XSRF-TOKEN.");
      }
      throw new Error(await res.text());
    }
    const data = await res.json();
    if (seq !== loadSeq) return;
    for (const p of (data.pois || []) as Poi[]) {
      const n = normalizePoi(p);
      poiCache.set(n.id, n);
    }
    prunePoiCache(b);
    cells.value = data.cells || [];
    pois.value = poisInBounds(b);
    refreshExportPoisFromViewport();
    renderCells();
    syncMarkers();
  } catch (e) {
    if (seq !== loadSeq) return;
    error.value = e instanceof Error ? e.message : "Failed to load POIs";
  } finally {
    if (seq === loadSeq) loading.value = false;
  }
}

function poisInBounds(b: LatLngBounds) {
  const out: Poi[] = [];
  for (const p of poiCache.values()) {
    if (b.contains([p.lat, p.lng])) out.push(p);
  }
  return out;
}

function showCachedViewport() {
  if (!map || poiCache.size === 0) return;
  pois.value = poisInBounds(map.getBounds());
  syncMarkers();
}

function prunePoiCache(b: LatLngBounds) {
  if (poiCache.size <= 12000) return;
  const padLat = (b.getNorth() - b.getSouth()) * 2;
  const padLng = (b.getEast() - b.getWest()) * 2;
  const south = b.getSouth() - padLat;
  const north = b.getNorth() + padLat;
  const west = b.getWest() - padLng;
  const east = b.getEast() + padLng;
  for (const [id, p] of poiCache) {
    if (selected.value.has(id)) continue;
    if (p.lat < south || p.lat > north || p.lng < west || p.lng > east) {
      poiCache.delete(id);
    }
  }
}

function poiPopupContent(p: Poi) {
  const cur = resolvePoi(p);
  return poiPopupHtml(cur, selected.value.has(cur.id), displayType(cur));
}

/** Keep popup HTML in sync (Leaflet setContent replaces the factory and can go stale). */
function syncPoiPopupContent(layer: Layer, p: Poi) {
  const popup = layer.getPopup();
  if (!popup?.isOpen()) return;
  suppressPopupClose = true;
  try {
    popup.setContent(poiPopupContent(p));
  } finally {
    suppressPopupClose = false;
  }
}

/**
 * Delegate popup actions on the Leaflet container so setContent() can replace the
 * inner HTML without dropping click handlers (per-button binds were flaky on routes).
 */
const POPUP_TOGGLE_GUARD_MS = 400;

function ensurePoiPopupActions(layer: Layer, p: Poi) {
  const root = layer.getPopup()?.getElement();
  if (!root || root.dataset.poiPopupActions === "1") return;
  root.dataset.poiPopupActions = "1";
  // A fast second click (double-click / quick re-tap) would undo the toggle it just made.
  let lastToggleAt = 0;
  root.addEventListener("click", (ev) => {
    const t = ev.target as HTMLElement | null;
    if (!t) return;
    if (t.closest("[data-poi-delete]")) {
      ev.preventDefault();
      ev.stopPropagation();
      layer.closePopup();
      removeCampsitePoi(p.id);
      return;
    }
    if (t.closest("[data-poi-toggle]")) {
      ev.preventDefault();
      ev.stopPropagation();
      const now = Date.now();
      if (ev.detail > 1 || now - lastToggleAt < POPUP_TOGGLE_GUARD_MS) return;
      lastToggleAt = now;
      const cur = resolvePoi(p);
      togglePoi(cur);
      syncPoiPopupContent(layer, cur);
    }
  });
}

function attachPoiPopup(layer: Layer, p: Poi) {
  const id = p.id;
  layer.bindPopup(() => poiPopupContent(p), POI_POPUP_OPTS);
  layer.on("popupopen", () => {
    openPopupId = id;
    ensurePoiPopupActions(layer, p);
    // Defer content refresh until the container is mounted; keeps labels correct
    // after prior setContent() calls replaced the factory.
    nextTick(() => {
      if (layer.getPopup()?.isOpen()) syncPoiPopupContent(layer, p);
    });
  });
  layer.on("popupclose", () => {
    if (suppressPopupClose) return;
    if (openPopupId === id) openPopupId = null;
  });
}

function routeStartLatLng(L: typeof import("leaflet").default, p: Poi) {
  if (p.path && p.path.length > 0) {
    const [lat, lng] = p.path[0];
    return L.latLng(lat, lng);
  }
  return L.latLng(p.lat, p.lng);
}

function expandRoute(p: Poi) {
  if (!p.path || p.path.length <= 1) return;
  const prevFocus = focusedRouteId.value;
  focusedRouteId.value = p.id;

  if (!showAllRoutes.value) {
    for (const id of [...expandedRoutes.value]) {
      if (id === p.id) continue;
      hideRouteOverlay(id);
    }
    expandedRoutes.value = new Set([p.id]);
  } else {
    const next = new Set(expandedRoutes.value);
    next.add(p.id);
    expandedRoutes.value = next;
    if (prevFocus && prevFocus !== p.id) {
      const prev = poiCache.get(prevFocus) ?? exportPoisById.value.get(prevFocus);
      if (prev?.path && prev.path.length > 1) showRouteOverlay(prev);
    }
  }

  showRouteOverlay(p);
  const layers = routeOverlays.get(p.id);
  if (layers) {
    for (const layer of layers) {
      if ("bringToFront" in layer && typeof layer.bringToFront === "function") {
        layer.bringToFront();
      }
    }
  }
}

function collapseRoute(id: string) {
  if (showAllRoutes.value) {
    if (focusedRouteId.value !== id) return;
    focusedRouteId.value = null;
    const p = poiCache.get(id) ?? exportPoisById.value.get(id);
    if (p?.path && p.path.length > 1 && enabled.value.route) showRouteOverlay(p);
    return;
  }
  if (!expandedRoutes.value.has(id)) return;
  const next = new Set(expandedRoutes.value);
  next.delete(id);
  expandedRoutes.value = next;
  if (focusedRouteId.value === id) focusedRouteId.value = null;
  hideRouteOverlay(id);
}

function hideRouteOverlay(id: string) {
  const layers = routeOverlays.get(id);
  if (!layers || !routesLayer) return;
  for (const layer of layers) {
    routesLayer.removeLayer(layer);
  }
  routeOverlays.delete(id);
}

function showRouteOverlay(p: Poi) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!L || !routesLayer || !p.path || p.path.length <= 1) return;
  hideRouteOverlay(p.id);

  const latlngs = p.path.map(([lat, lng]) => L.latLng(lat, lng));
  const exportSelected = !campsiteEdit.value && selected.value.has(p.id);
  const clickFocused = focusedRouteId.value === p.id;
  const highlighted = exportSelected || clickFocused;
  const strokeWeight = 5;
  const strokeColor = highlighted ? "#e040fb" : ROUTE_COLORS.line;
  const layers: Layer[] = [];

  const border = L.polyline(latlngs, {
    color: "#ffffff",
    weight: strokeWeight + 4,
    opacity: highlighted ? 1 : 0.9,
    lineCap: "round",
    lineJoin: "round",
    interactive: false,
  });
  border.addTo(routesLayer);
  layers.push(border);

  const line = L.polyline(latlngs, {
    color: strokeColor,
    weight: strokeWeight,
    opacity: highlighted ? 1 : 0.85,
    lineCap: "round",
    lineJoin: "round",
    interactive: false,
  });
  line.addTo(routesLayer);
  layers.push(line);

  // Wider invisible stroke so the path is easy to click.
  const hit = L.polyline(latlngs, {
    color: strokeColor,
    weight: strokeWeight + 12,
    opacity: 0,
    lineCap: "round",
    lineJoin: "round",
    interactive: true,
  });
  hit.addTo(routesLayer);
  attachPoiPopup(hit, p);
  hit.on("click", (ev) => {
    L.DomEvent.stopPropagation(ev);
    onRoutePartClick(p, ev as LeafletMouseEvent);
  });
  hit.on("add", () => {
    const el = hit.getElement();
    if (el && el.dataset.exportGesture !== "1") {
      el.dataset.exportGesture = "1";
      attachLongPress(el, () => onRoutePartClick(p, undefined, true));
    }
  });
  const hitEl = hit.getElement();
  if (hitEl && hitEl.dataset.exportGesture !== "1") {
    hitEl.dataset.exportGesture = "1";
    attachLongPress(hitEl, () => onRoutePartClick(p, undefined, true));
  }
  layers.push(hit);

  if (highlighted) {
    border.bringToFront();
    line.bringToFront();
    hit.bringToFront();
  }

  const endLl = latlngs[latlngs.length - 1];
  if (latlngs[0].distanceTo(endLl) > 4) {
    const end = L.marker(endLl, {
      icon: routeEndIcon(L, exportSelected),
      zIndexOffset: highlighted ? 1200 : 800,
    });
    end.addTo(routesLayer);
    attachRouteEndpoint(end, p);
    layers.push(end);
  }

  routeOverlays.set(p.id, layers);
}

function onRoutePartClick(p: Poi, ev?: LeafletMouseEvent, exportSelect = false) {
  const cur = resolvePoi(p);
  if (!cur.path || cur.path.length <= 1) return;
  const select = exportSelect || (!!ev && eventHasShift(ev));
  // Rebuilding the overlay removes the end marker; suppress popupclose→collapse.
  suppressPopupClose = true;
  try {
    expandRoute(cur);
  } finally {
    suppressPopupClose = false;
  }
  // Export toggle only via shift-click / long-press (or popup button) — not a plain click.
  if (select) {
    togglePoi(cur);
    markers.get(cur.id)?.closePopup();
    return;
  }
  // Overlay rebuild destroys path/end layers from this click; open on the start marker after.
  nextTick(() => {
    requestAnimationFrame(() => {
      openRouteInfoPopup(cur.id);
    });
  });
}

function openRouteInfoPopup(id: string) {
  const start = markers.get(id);
  if (start) {
    start.openPopup();
    return;
  }
  const overlay = routeOverlays.get(id);
  if (!overlay) return;
  for (let i = overlay.length - 1; i >= 0; i--) {
    const layer = overlay[i];
    if (!layer.getPopup()) continue;
    layer.openPopup();
    return;
  }
}

function attachRouteEndpoint(marker: Marker, p: Poi) {
  // No popup on the end pin — opening/closing it during overlay rebuild was
  // collapsing the route. Info opens on the start marker via onRoutePartClick.
  marker.on("click", (ev) => {
    const Lany = (window as unknown as { L?: typeof import("leaflet").default }).L;
    Lany?.DomEvent.stopPropagation(ev);
    onRoutePartClick(p, ev as LeafletMouseEvent);
  });
  attachExportGestures(marker, () => onRoutePartClick(p, undefined, true), { shiftClick: false });
}

function attachRouteMarker(marker: Marker, p: Poi) {
  attachPoiPopup(marker, p);
  marker.on("click", (ev) => {
    onRoutePartClick(p, ev as LeafletMouseEvent);
  });
  attachExportGestures(marker, () => onRoutePartClick(p, undefined, true), { shiftClick: false });
  marker.on("popupclose", () => {
    if (suppressPopupClose) return;
    collapseRoute(p.id);
  });
}

function cellOccupantPois(): Poi[] {
  const out: Poi[] = [];
  const seen = new Set<string>();
  for (const p of [...pois.value, ...campsitePois.value]) {
    if (!occupiesS2Cell(p) || seen.has(p.id)) continue;
    seen.add(p.id);
    out.push(p);
  }
  return out;
}

function renderCells() {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!cellsLayer || !L) return;
  cellsLayer.clearLayers();
  const draw14 = showCells.value && showL14.value;
  const draw17 = showCells.value && showL17.value;
  if (!draw14 && !draw17) return;

  const occupancy = showCells.value && emptyCells.value ? s2Occupancy(cells.value, cellOccupantPois()) : null;
  const ordered = [...cells.value].sort((a, b) => (b.level ?? 0) - (a.level ?? 0));
  for (const cell of ordered) {
    const l17 = cell.level === 17;
    const l14 = cell.level === 14;
    if (l17 && !draw17) continue;
    if (l14 && !draw14) continue;
    if (!l14 && !l17) continue;
    if (!cell.ring || cell.ring.length < 3) continue;
    const latlngs = cell.ring.map(([lat, lng]) => L.latLng(lat, lng));
    const filled = !!(occupancy && l17 && occupancy.occupiedL17.has(cell.id));
    const empty = !!(occupancy && l17 && !filled);
    const progress = occupancy && l14 ? gymProgress(occupancy.byL14.get(cell.id) ?? 0) : null;
    const roomForGym = !!progress && progress.remaining > 0;
    let color = l17 ? "#9eb6ff" : "#5b8cff";
    let fillColor = "#5b8cff";
    let fillOpacity = l17 ? 0.03 : 0.06;
    if (empty) {
      color = "#3dba86";
      fillColor = "#3dba86";
      fillOpacity = 0.28;
    } else if (filled) {
      color = "#e74c3c";
      fillColor = "#e74c3c";
      fillOpacity = 0.28;
    } else if (roomForGym) {
      color = "#e0a04a";
      fillColor = "#e0a04a";
      fillOpacity = 0.16;
    }
    L.polygon(latlngs, {
      color,
      weight: l17 ? 1 : 2,
      opacity: empty || filled || roomForGym || !l17 ? 0.9 : 0.55,
      fillColor,
      fillOpacity,
      interactive: false,
    }).addTo(cellsLayer);
  }

  if (!occupancy || !draw14) return;
  for (const cell of cells.value) {
    if (cell.level !== 14 || !cell.ring || cell.ring.length < 3) continue;
    const progress = gymProgress(occupancy.byL14.get(cell.id) ?? 0);
    if (progress.remaining === 0) continue;
    const pips = [0, 1, 2]
      .map((i) => `<i class="${i < progress.gyms ? "on" : ""}"></i>`)
      .join("");
    const [lat, lng] = ringCentroid(cell.ring);
    L.marker([lat, lng], {
      interactive: false,
      keyboard: false,
      icon: L.divIcon({
        className: "s2-cell-label",
        html: `<span class="s2-gym-badge"><span class="s2-gym-pips">${pips}</span><b>+${progress.remaining}</b></span>`,
        iconSize: [88, 22],
        iconAnchor: [44, 11],
      }),
    }).addTo(cellsLayer);
  }
}

function removeMarkerFromHost(marker: Marker) {
  cluster?.removeLayer(marker);
  campsiteLayer?.removeLayer(marker);
}

function applyCampsiteDragStyle(marker: Marker, tooClose: boolean) {
  const el = marker.getElement()?.querySelector(".poi-marker");
  if (!el) return;
  el.classList.add("campsite-pin");
  el.classList.toggle("campsite-too-close", tooClose);
  const glyph = el.querySelector(".poi-glyph") as HTMLElement | null;
  if (glyph) glyph.style.background = tooClose ? "#e74c3c" : CAMPSITE_MARKER.color;
}

function syncMarkers() {
  const L = (window as unknown as { L: typeof import("leaflet").default }).L;
  if (!cluster || !campsiteLayer || !routesLayer || !L) return;
  const desired = new Map<string, Poi>();
  if (campsiteEdit.value && !spacingPeersOn.value) {
    for (const p of exportPois.value) {
      if (!isLayerEnabled(p)) continue;
      desired.set(p.id, p);
    }
  } else {
    for (const p of pois.value) {
      if (isLayerEnabled(p)) desired.set(p.id, p);
    }
    for (const [id, p] of exportPoisById.value) {
      if (!selected.value.has(id)) continue;
      if (!isLayerEnabled(p)) continue;
      if (!desired.has(id)) desired.set(id, p);
    }
  }
  for (const p of campsitePois.value) desired.set(p.id, p);

  for (const [id, marker] of markers) {
    if (desired.has(id)) continue;
    removeMarkerFromHost(marker);
    markers.delete(id);
    hideRouteOverlay(id);
    if (openPopupId === id) openPopupId = null;
  }

  for (const p of desired.values()) {
    const host = p.source === "campsite" ? campsiteLayer : cluster;
    const existing = markers.get(p.id);
    if (existing) {
      // Don't touch a marker mid-drag (setIcon / setLatLng would abort the gesture).
      if (draggingCampsiteId === p.id) continue;
      // Existing→planned conversion: recreate so drag handlers attach on a campsite layer pin.
      const markedCampsite = !!(existing as Marker & { _campfireCampsite?: boolean })._campfireCampsite;
      if (p.source === "campsite" && !markedCampsite) {
        removeMarkerFromHost(existing);
        markers.delete(p.id);
      } else {
        if (p.source === "campsite" && cluster.hasLayer(existing)) {
          cluster.removeLayer(existing);
          campsiteLayer.addLayer(existing);
        }
        const ll = existing.getLatLng();
        if (ll.lat !== p.lat || ll.lng !== p.lng) existing.setLatLng([p.lat, p.lng]);
        refreshMarker(existing, p);
        if (p.source === "campsite") {
          if (campsiteEdit.value) existing.dragging?.enable();
          else existing.dragging?.disable();
        }
        continue;
      }
    }
    if (p.type === "route") {
      const marker = L.marker(routeStartLatLng(L, p), {
        icon: pinIcon(L, p),
        title: p.name,
      });
      attachRouteMarker(marker, p);
      markers.set(p.id, marker);
      cluster.addLayer(marker);
      continue;
    }
    const marker = L.marker([p.lat, p.lng], {
      icon: pinIcon(L, p),
      title: p.name,
      draggable: p.source === "campsite" && campsiteEdit.value,
      autoPan: false,
    });
    attachPoiPopup(marker, p);
    if (p.source === "campsite") {
      (marker as Marker & { _campfireCampsite?: boolean })._campfireCampsite = true;
      marker.on("dragstart", () => {
        draggingCampsiteId = p.id;
      });
      marker.on("drag", () => {
        const dragLl = marker.getLatLng();
        const near = spacingConflict(dragLl.lat, dragLl.lng, p.id);
        applyCampsiteDragStyle(marker, !!near);
        if (near) {
          showWarnCircle(dragLl.lat, dragLl.lng);
          proximityWarning.value = spacingWarning(near);
        } else {
          clearWarnCircle();
        }
      });
      marker.on("dragend", () => {
        draggingCampsiteId = null;
        const endLl = marker.getLatLng();
        campsitePois.value = campsitePois.value.map((c) =>
          c.id === p.id ? { ...c, lat: endLl.lat, lng: endLl.lng } : c,
        );
        refreshCampsiteConflicts();
        applyCampsiteDragStyle(marker, campsiteConflicts.value.has(p.id));
        if (campsiteConflicts.value.has(p.id)) showWarnCircle(endLl.lat, endLl.lng);
        else clearWarnCircle();
      });
      // Shift-click / long-press deletes planned pins (same gesture as export select).
      attachExportGestures(marker, () => removeCampsitePoi(p.id));
    } else {
      attachExportSelect(marker, p);
    }
    markers.set(p.id, marker);
    host.addLayer(marker);
  }

  syncRouteOverlays(desired);
  syncProximityRadii(desired);
  restoreOpenPopup();
}

function syncRouteOverlays(desired?: Map<string, Poi>) {
  if (!enabled.value.route) {
    for (const id of [...routeOverlays.keys()]) hideRouteOverlay(id);
    return;
  }

  const source = desired ?? new Map<string, Poi>();
  if (!desired) {
    for (const p of pois.value) {
      if (isLayerEnabled(p)) source.set(p.id, p);
    }
    for (const [id, p] of exportPoisById.value) {
      if (selected.value.has(id) && isLayerEnabled(p) && !source.has(id)) source.set(id, p);
    }
  }

  const keep = new Set<string>();
  if (showAllRoutes.value) {
    for (const p of source.values()) {
      if (p.type !== "route" || !p.path || p.path.length <= 1) continue;
      keep.add(p.id);
      showRouteOverlay(p);
    }
  } else {
    for (const id of expandedRoutes.value) {
      const p = source.get(id) ?? poiCache.get(id) ?? exportPoisById.value.get(id);
      if (p && p.type === "route" && p.path && p.path.length > 1) {
        keep.add(id);
        showRouteOverlay(p);
      }
    }
  }

  for (const id of [...routeOverlays.keys()]) {
    if (!keep.has(id)) hideRouteOverlay(id);
  }

  for (const id of keep) {
    if (!selected.value.has(id) && focusedRouteId.value !== id) continue;
    const layers = routeOverlays.get(id);
    if (!layers) continue;
    for (const layer of layers) {
      if ("bringToFront" in layer && typeof layer.bringToFront === "function") {
        layer.bringToFront();
      }
    }
  }
}

function markerShowsExportSelect(p: Poi) {
  // Once locked, selection is the export set — no purple outline needed.
  if (campsiteEdit.value) return false;
  return selected.value.has(p.id);
}

function refreshMarker(marker: Marker, p: Poi) {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (L) {
    marker.setIcon(pinIcon(L, p));
  }
  const outlineSelected = markerShowsExportSelect(p);
  const el = marker.getElement()?.querySelector(".poi-marker");
  if (el) el.classList.toggle("selected-pin", outlineSelected);
  if (marker.getPopup()?.isOpen()) syncPoiPopupContent(marker, p);
}

function refreshMarkerSelection() {
  const L = (window as unknown as { L?: typeof import("leaflet").default }).L;
  if (!L) return;
  for (const [id, marker] of markers) {
    const p = poiById(id);
    if (!p) continue;
    const outlineSelected = markerShowsExportSelect(p);
    marker.setIcon(pinIcon(L, p));
    const el = marker.getElement()?.querySelector(".poi-marker");
    if (el) el.classList.toggle("selected-pin", outlineSelected);
    if (marker.getPopup()?.isOpen()) syncPoiPopupContent(marker, p);
  }
  syncRouteOverlays();
}

function restoreOpenPopup() {
  if (!openPopupId) return;
  const marker = markers.get(openPopupId);
  if (!marker) return;
  if (marker.getPopup()?.isOpen()) return;
  marker.openPopup();
}

function routeFlagIcon(
  L: typeof import("leaflet").default,
  kind: "start" | "end",
  selected: boolean,
) {
  const sel = selected ? " selected-pin" : "";
  const color = kind === "start" ? ROUTE_COLORS.start : ROUTE_COLORS.end;
  const image = "/images/pgo-route.svg";
  const inner = `<span class="poi-glyph" style="background:${color};-webkit-mask-image:url(${image});mask-image:url(${image})"></span>`;
  return L.divIcon({
    className: `poi-icon-wrap route-endpoint-icon route-endpoint-${kind}`,
    html: `<div class="poi-marker route-endpoint route-endpoint-${kind}${sel}">${inner}</div>`,
    iconSize: [32, 32],
    iconAnchor: [16, 16],
  });
}

function routeStartIcon(L: typeof import("leaflet").default, selected: boolean) {
  return routeFlagIcon(L, "start", selected);
}

function routeEndIcon(L: typeof import("leaflet").default, selected: boolean) {
  return routeFlagIcon(L, "end", selected);
}

function pinIcon(L: typeof import("leaflet").default, p: Poi, conflictOverride?: boolean) {
  const type = displayType(p);
  const inactive = isInactivePowerspot(p);
  const campsite = p.source === "campsite";
  const tooClose =
    campsite && (conflictOverride ?? campsiteConflicts.value.has(p.id));
  const meta = TYPE_META[type];
  const color = tooClose
    ? "#e74c3c"
    : campsite
      ? CAMPSITE_MARKER.color
      : inactive
        ? INACTIVE_POWERSPOT.color
        : meta.color;
  const image = inactive ? INACTIVE_POWERSPOT.image : meta.image;
  const sel = markerShowsExportSelect(p) ? " selected-pin" : "";
  const inactiveClass = inactive ? " inactive-powerspot" : "";
  const campClass = campsite ? (tooClose ? " campsite-pin campsite-too-close" : " campsite-pin") : "";
  const inner =
    type === "super_mega_gym" && !campsite
      ? `<img src="${meta.image}" alt="">`
      : `<span class="poi-glyph" style="background:${color};-webkit-mask-image:url(${image});mask-image:url(${image})"></span>`;
  return L.divIcon({
    className: "poi-icon-wrap",
    html: `<div class="poi-marker${sel}${inactiveClass}${campClass}">${inner}</div>`,
    iconSize: [32, 32],
    iconAnchor: [16, 30],
  });
}
</script>
