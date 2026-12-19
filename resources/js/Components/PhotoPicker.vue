<template>
  <div class="photo-picker" dir="rtl">
    <div
      class="pp-box"
      :class="{ over: dragOver }"
      tabindex="0"
      @dragover.prevent="dragOver = true"
      @dragleave="dragOver = false"
      @drop.prevent="onDrop"
      @click="input.click()"
      @keydown.enter.prevent="input.click()"
    >
      <img v-if="preview" :src="preview" alt="" class="pp-img" />
      <svg v-else class="pp-ph" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M14.5 4h-5L7 7H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-3l-2.5-3z"/><circle cx="12" cy="13" r="3"/>
      </svg>
    </div>
    <div class="pp-side">
      <div class="pp-actions">
        <button type="button" class="pp-btn" @click="input.click()" title="בחירת תמונה מהמחשב">{{ preview ? 'החלפת תמונה' : 'הוספת תמונה' }}</button>
        <button v-if="preview" type="button" class="pp-btn pp-del" @click="clear">הסרה</button>
      </div>
      <span class="pp-hint">אפשר גם להדביק (Ctrl+V), או לגרור קובץ לכאן</span>
      <span v-if="error" class="pp-err">{{ error }}</span>
    </div>
    <input ref="input" type="file" accept="image/*" hidden @change="onPick" />
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({ modelValue: { type: [File, Blob, null], default: null } })
const emit = defineEmits(['update:modelValue'])

const input = ref(null)
const preview = ref('')
const error = ref('')
const dragOver = ref(false)

const MAX_SIDE = 1200

function setPreview(url) {
  if (preview.value) URL.revokeObjectURL(preview.value)
  preview.value = url
}

// כיווץ בצד הלקוח כדי שההעלאה תהיה מהירה גם מטלפון / צילום מסך גדול
async function shrink(file) {
  try {
    const bmp = await createImageBitmap(file)
    const scale = Math.min(1, MAX_SIDE / Math.max(bmp.width, bmp.height))
    if (scale === 1 && file.size < 600 * 1024) return file
    const c = document.createElement('canvas')
    c.width = Math.round(bmp.width * scale)
    c.height = Math.round(bmp.height * scale)
    c.getContext('2d').drawImage(bmp, 0, 0, c.width, c.height)
    const blob = await new Promise(r => c.toBlob(r, 'image/jpeg', 0.86))
    return blob ? new File([blob], 'photo.jpg', { type: 'image/jpeg' }) : file
  } catch {
    return file
  }
}

async function accept(file) {
  error.value = ''
  if (!file || !file.type.startsWith('image/')) { error.value = 'אפשר להוסיף קובץ תמונה בלבד'; return }
  const small = await shrink(file)
  setPreview(URL.createObjectURL(small))
  emit('update:modelValue', small)
}

function onPick(e) { accept(e.target.files?.[0]); e.target.value = '' }
function onDrop(e) { dragOver.value = false; accept(e.dataTransfer?.files?.[0]) }
function clear() { setPreview(''); emit('update:modelValue', null) }

function onPaste(e) {
  const item = [...(e.clipboardData?.items ?? [])].find(i => i.type.startsWith('image/'))
  if (!item) return
  e.preventDefault()
  accept(item.getAsFile())
}

onMounted(() => document.addEventListener('paste', onPaste))
onBeforeUnmount(() => {
  document.removeEventListener('paste', onPaste)
  if (preview.value) URL.revokeObjectURL(preview.value)
})
</script>

<style scoped>
.photo-picker { display: flex; align-items: center; gap: 1rem; margin-bottom: 1rem; }
.pp-box {
  width: 76px; height: 76px; flex: 0 0 76px; border-radius: 50%;
  border: 2px dashed #b7c6de; background: #f4f7fd; color: #7a8bab;
  display: flex; align-items: center; justify-content: center;
  overflow: hidden; cursor: pointer; transition: border-color .2s, background .2s;
}
.pp-box:hover, .pp-box:focus, .pp-box.over { border-color: #2d6be4; background: #edf3ff; outline: none; }
.pp-img { width: 100%; height: 100%; object-fit: cover; }
.pp-ph { width: 30px; height: 30px; }
.pp-side { display: flex; flex-direction: column; gap: .35rem; min-width: 0; }
.pp-actions { display: flex; gap: .5rem; flex-wrap: wrap; }
.pp-btn {
  border: 1.5px solid #2d6be4; color: #2d6be4; background: white; border-radius: 999px;
  padding: .3rem .9rem; font-size: .85rem; font-family: inherit; cursor: pointer;
}
.pp-btn:hover { background: #edf3ff; }
.pp-del { border-color: #e0a1a1; color: #c0392b; }
.pp-del:hover { background: #fdf0ef; }
.pp-hint { font-size: .78rem; color: #8a9ab5; }
.pp-err { font-size: .8rem; color: #e74c3c; }
</style>
