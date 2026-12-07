<script setup lang="ts">
import { onMounted, onBeforeUnmount, ref, watch } from 'vue';
import AppHeader from './components/AppHeader.vue';
import EditorPane from './components/EditorPane.vue';
import PreviewPane from './components/PreviewPane.vue';
import ConverterModal from './components/ConverterModal.vue';
import { useWorkspace } from './app/workspace';
import { usePreferences, applyPageTheme, applyEditorColors } from './app/preferences';
import { CONFIG } from './config';

const ws = useWorkspace();
const prefs = usePreferences();

// Tema da página e do editor: aplicados sempre que mudam
watch(() => prefs.theme, applyPageTheme, { immediate: true });
watch(() => prefs.editorThemeId, applyEditorColors, { immediate: true });

// Celular: um painel por vez (Código | Preview)
const phoneQuery = window.matchMedia('(max-width: 767px)');
const view = ref<'editor' | 'preview'>('editor');
const runFromHeader = () => { if (phoneQuery.matches) view.value = 'preview'; };

// Divisor arrastável entre editor e preview
const editorWidth = ref('50%');
const dragging = ref(false);
const mainArea = ref<HTMLElement>();

const RESIZER_WIDTH = 10;
const KEY_STEP = 24;
const editorPct = ref(50);

function setEditorWidth(width: number): void {
  if (!mainArea.value) return;
  const total = mainArea.value.getBoundingClientRect().width;
  const max = total - CONFIG.MIN_PANE_WIDTH - RESIZER_WIDTH;
  const clamped = Math.max(CONFIG.MIN_PANE_WIDTH, Math.min(max, width));
  editorWidth.value = `${clamped}px`;
  editorPct.value = Math.round((clamped / total) * 100);
  ws.requestLayoutRefresh();
}

function onPointerMove(event: PointerEvent): void {
  if (!mainArea.value) return;
  setEditorWidth(event.clientX - mainArea.value.getBoundingClientRect().left);
}

// Divisor pelo teclado (padrão ARIA de separator): setas, Shift para passos maiores, Home/End, Enter restaura
function onResizerKey(event: KeyboardEvent): void {
  if (!mainArea.value) return;
  const current = (mainArea.value.firstElementChild as HTMLElement).getBoundingClientRect().width;
  const step = event.shiftKey ? KEY_STEP * 4 : KEY_STEP;
  const total = mainArea.value.getBoundingClientRect().width;
  switch (event.key) {
    case 'ArrowLeft': setEditorWidth(current - step); break;
    case 'ArrowRight': setEditorWidth(current + step); break;
    case 'Home': setEditorWidth(0); break;
    case 'End': setEditorWidth(total); break;
    case 'Enter': resetWidth(); break;
    default: return;
  }
  event.preventDefault();
}

function stopDrag(): void {
  dragging.value = false;
  window.removeEventListener('pointermove', onPointerMove);
  window.removeEventListener('pointerup', stopDrag);
  window.removeEventListener('pointercancel', stopDrag);
}

function startDrag(event: PointerEvent): void {
  dragging.value = true;
  (event.target as HTMLElement).setPointerCapture(event.pointerId);
  window.addEventListener('pointermove', onPointerMove);
  window.addEventListener('pointerup', stopDrag);
  window.addEventListener('pointercancel', stopDrag);
  event.preventDefault();
}

function resetWidth(): void {
  editorWidth.value = '50%';
  editorPct.value = 50;
  ws.requestLayoutRefresh();
}

// Aviso ao fechar a página quando há o que salvar ou o salvamento falhou
function onBeforeUnload(event: BeforeUnloadEvent): void {
  if (!ws.persistedOk || ws.isDirty) {
    event.preventDefault();
    event.returnValue = '';
  }
}

function reload(): void {
  window.location.reload();
}

// Abas do celular: setas, Home e End movem a seleção (roving tabindex)
function onTabKey(event: KeyboardEvent): void {
  const order = ['editor', 'preview'] as const;
  const index = order.indexOf(view.value);
  let next = index;
  if (event.key === 'ArrowRight') next = (index + 1) % order.length;
  else if (event.key === 'ArrowLeft') next = (index - 1 + order.length) % order.length;
  else if (event.key === 'Home') next = 0;
  else if (event.key === 'End') next = order.length - 1;
  else return;
  event.preventDefault();
  view.value = order[next]!;
  (document.querySelector(`[data-view-btn="${view.value}"]`) as HTMLElement | null)?.focus();
}

function onPhoneChange(): void {
  ws.requestLayoutRefresh();
}

onMounted(() => {
  ws.init();
  window.addEventListener('beforeunload', onBeforeUnload);
  phoneQuery.addEventListener('change', onPhoneChange);
});

onBeforeUnmount(() => {
  window.removeEventListener('beforeunload', onBeforeUnload);
  phoneQuery.removeEventListener('change', onPhoneChange);
});

</script>

<template>
  <div id="app-root" class="flex flex-col h-dvh">
    <AppHeader @run="runFromHeader" />

    <div id="main-area" ref="mainArea" class="flex flex-1 overflow-hidden" style="min-height: 0;" :data-view="view">
      <EditorPane :width="editorWidth" />

      <div
        id="resizer"
        class="resizer shrink-0"
        :class="{ active: dragging }"
        role="separator"
        aria-orientation="vertical"
        aria-label="Redimensionar painéis (setas para mover, Enter para restaurar)"
        tabindex="0"
        :aria-valuenow="editorPct"
        aria-valuemin="0"
        aria-valuemax="100"
        @keydown="onResizerKey"
        @pointerdown="startDrag"
        @dblclick="resetWidth"
      ></div>

      <PreviewPane />
    </div>

    <nav id="view-switch" class="view-switch" role="tablist" aria-label="Alternar entre código e preview" @keydown="onTabKey">
      <button class="view-switch-btn" :class="{ active: view === 'editor' }" role="tab" :aria-selected="view === 'editor'" :tabindex="view === 'editor' ? 0 : -1" data-view-btn="editor" @click="view = 'editor'"><i class="fas fa-code"></i><span>Código</span></button>
      <button class="view-switch-btn" :class="{ active: view === 'preview' }" role="tab" :aria-selected="view === 'preview'" :tabindex="view === 'preview' ? 0 : -1" data-view-btn="preview" @click="view = 'preview'"><i class="fas fa-eye"></i><span>Preview</span></button>
    </nav>

    <footer class="flex items-center justify-between px-3 shrink-0 border-t" style="height: 26px; background: var(--color-base-100); border-color: var(--border-subtle); font-family: var(--pug-font-mono); font-size: 11px; color: color-mix(in oklch, var(--color-base-content) 65%, transparent);">
      <div class="flex items-center gap-4">
        <span>Ln <span id="cursor-line">{{ ws.cursor.line }}</span>, Col <span id="cursor-col">{{ ws.cursor.col }}</span></span>
        <span class="hidden sm:inline" id="active-file-label">{{ ws.activeLabel }}</span>
        <span class="hidden md:inline">UTF-8</span>
      </div>
      <div class="flex items-center gap-4">
        <span id="compile-time">{{ ws.compileMs.toFixed(1) }} ms</span>
        <span id="save-indicator" aria-live="polite">
          <template v-if="ws.saveLabel === 'salvando'">salvando…</template>
          <template v-else-if="ws.saveLabel === 'salvo'">salvo <i class="fas fa-check"></i></template>
          <template v-else>salvar: off</template>
        </span>
        <span class="hidden sm:inline">Ctrl+Enter · Ctrl+S · Ctrl+Shift+V</span>
      </div>
    </footer>

    <div id="toast" role="status" aria-live="polite" :class="{ show: ws.toastText }">{{ ws.toastText }}</div>

    <div v-if="ws.criticalError" id="critical-error" class="visible" role="alert">
      <h2><i class="fas fa-circle-exclamation"></i> Falha ao inicializar o playground</h2>
      <p>Não foi possível carregar o compilador Pug.</p>
      <div class="diag" id="critical-diag">{{ ws.criticalError }}</div>
      <button id="critical-reload" class="btn-pug btn-pug-primary" style="margin-top: 20px;" @click="reload">
        <i class="fas fa-rotate-right"></i> Tentar novamente
      </button>
    </div>

    <ConverterModal />
  </div>
</template>
