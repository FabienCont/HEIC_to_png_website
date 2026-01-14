<script setup lang="ts">
import { heicTo, isHeic } from 'heic-to'
import { ref } from 'vue'

interface FileItem {
  id: string
  file: File
  status: 'pending' | 'converting' | 'done' | 'error'
  previewUrl: string | null
  pngUrl: string | null
  error?: string
}

const files = ref<FileItem[]>([])
const isDragging = ref(false)
const fileInput = ref<HTMLInputElement | null>(null)

const handleDrop = (e: DragEvent) => {
  isDragging.value = false
  if (e.dataTransfer?.files) {
    processFiles(e.dataTransfer.files)
  }
}

const handleFileInput = (e: Event) => {
  const target = e.target as HTMLInputElement
  if (target.files) {
    processFiles(target.files)
  }
  if (target) target.value = ''
}

const processFiles = (fileList: FileList) => {
  for (const file of Array.from(fileList)) {
    files.value.push({
      id: Math.random().toString(36).substring(7),
      file,
      status: 'pending',
      previewUrl: null,
      pngUrl: null
    })
  }
}

const convertAll = async () => {
  const pending = files.value.filter(f => f.status === 'pending')
  await Promise.all(pending.map(convertFile))
}

const convertFile = async (item: FileItem) => {
  if (item.status === 'converting' || item.status === 'done') return

  item.status = 'converting'
  try {
    const isHeicFile = await isHeic(item.file)

    if (!isHeicFile) {
      item.status = 'error'
      item.error = 'Not HEIC/HEIF'
      return
    }

    const blob = await heicTo({
      blob: item.file,
      type: 'image/png'
    }) as Blob

    const url = URL.createObjectURL(blob)
    item.pngUrl = url
    item.previewUrl = url
    item.status = 'done'
  } catch (e: unknown) {
    console.error('Conversion failed', e)
    item.status = 'error'
    item.error = e instanceof Error ? e.message : 'Error'
  }
}

const removeFile = (id: string) => {
  const file = files.value.find(f => f.id === id)
  if (file && file.pngUrl) {
    URL.revokeObjectURL(file.pngUrl)
  }
  files.value = files.value.filter(f => f.id !== id)
}

const download = (item: FileItem) => {
  if (!item.pngUrl) return
  const a = document.createElement('a')
  a.href = item.pngUrl
  a.download = item.file.name.replace(/\.[^/.]+$/, '') + '.png'
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
}

const downloadAll = async () => {
  const doneFiles = files.value.filter(f => f.status === 'done')
  if (doneFiles.length === 0) return

  // Download sequentially to avoid browser throttles
  for (const item of doneFiles) {
    download(item)
    await new Promise(resolve => setTimeout(resolve, 500))
  }
}

const formatSize = (bytes: number) => {
  if (bytes === 0) return '0 B'
  const k = 1024
  const sizes = ['B', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}
</script>

<template>
  <UContainer class="py-10 space-y-8">
    <div class="text-center space-y-4">
      <h1 class="text-4xl font-bold text-gray-900 dark:text-white">
        HEIC/HEIF to PNG Converter
      </h1>
      <p class="text-gray-500 dark:text-gray-400 max-w-2xl mx-auto">
        Convert your HEIC images to PNG instantly in your browser.
        <br>
        <span class="font-medium text-primary flex items-center justify-center gap-1 mt-2">
          <UIcon
            name="i-lucide-shield-check"
            class="w-4 h-4"
          />
          100% Private: Your files never leave your device.
        </span>
      </p>
    </div>

    <!-- Upload Zone -->
    <div
      class="border-2 border-dashed rounded-xl p-12 text-center transition-colors cursor-pointer"
      :class="[
        isDragging
          ? 'border-primary-500 bg-primary-50 dark:bg-primary-950/30'
          : 'border-gray-300 dark:border-gray-700 hover:border-primary-400'
      ]"
      @dragover.prevent="isDragging = true"
      @dragleave.prevent="isDragging = false"
      @drop.prevent="handleDrop"
      @click="fileInput?.click()"
    >
      <div class="flex flex-col items-center gap-4">
        <UIcon
          name="i-lucide-upload-cloud"
          class="w-16 h-16 text-gray-400"
        />
        <div>
          <p class="text-lg font-medium">
            Click or Drop HEIC or HEIF files here
          </p>
          <p class="text-sm text-gray-500">
            Supports .heic, .heif (HEVC)
          </p>
        </div>
        <UButton
          color="primary"
          variant="soft"
        >
          Select Files
        </UButton>
        <input
          ref="fileInput"
          type="file"
          multiple
          accept=".heic,.heif"
          class="hidden"
          @change="handleFileInput"
        >
      </div>
    </div>

    <!-- Controls -->
    <div
      v-if="files.length > 0"
      class="flex justify-between items-center"
    >
      <h2 class="text-xl font-semibold">
        Queue ({{ files.length }})
      </h2>
      <div class="flex gap-2">
        <UButton
          v-if="files.some(f => f.status === 'done') && files.every(f => f.status === 'done' || f.status === 'error')"
          color="primary"
          icon="i-lucide-download"
          @click="downloadAll"
        >
          Download All
        </UButton>
        <UButton
          v-if="files.some(f => f.status === 'pending')"
          color="primary"
          icon="i-lucide-play"
          @click="convertAll"
        >
          Convert All
        </UButton>
        <UButton
          color="error"
          variant="soft"
          icon="i-lucide-trash-2"
          @click="files = []"
        >
          Clear All
        </UButton>
      </div>
    </div>

    <!-- File List -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <UCard
        v-for="item in files"
        :key="item.id"
        class="relative overflow-hidden"
      >
        <div class="flex gap-4 items-start">
          <!-- Preview / Icon -->
          <div
            class="w-20 h-20 bg-gray-100 dark:bg-gray-800 rounded-lg flex items-center justify-center flex-shrink-0 overflow-hidden"
          >
            <img
              v-if="item.previewUrl"
              :src="item.previewUrl"
              class="w-full h-full object-cover"
              alt="Preview"
            >
            <UIcon
              v-else
              name="i-lucide-file-image"
              class="w-8 h-8 text-gray-400"
            />
          </div>

          <!-- Info -->
          <div class="flex-1 min-w-0">
            <p
              class="font-medium truncate"
              :title="item.file.name"
            >
              {{ item.file.name }}
            </p>
            <p class="text-xs text-gray-500">
              {{ formatSize(item.file.size) }}
            </p>

            <div class="mt-2">
              <UBadge
                v-if="item.status === 'pending'"
                color="neutral"
                variant="subtle"
              >
                Pending
              </UBadge>
              <UBadge
                v-else-if="item.status === 'converting'"
                color="secondary"
                variant="subtle"
              >
                Converting...
              </UBadge>
              <UBadge
                v-else-if="item.status === 'done'"
                color="primary"
                variant="subtle"
              >
                Done
              </UBadge>
              <UBadge
                v-else-if="item.status === 'error'"
                color="error"
                variant="subtle"
              >
                {{ item.error }}
              </UBadge>
            </div>
          </div>

          <!-- Actions -->
          <div class="flex flex-col gap-2">
            <UButton
              v-if="item.status === 'done'"
              icon="i-lucide-download"
              color="primary"
              variant="ghost"
              size="xs"
              @click="download(item)"
            />
            <UButton
              v-if="item.status === 'pending'"
              icon="i-lucide-play"
              color="primary"
              variant="ghost"
              size="xs"
              @click="convertFile(item)"
            />
            <UButton
              icon="i-lucide-x"
              color="error"
              variant="ghost"
              size="xs"
              @click="removeFile(item.id)"
            />
          </div>
        </div>
      </UCard>
    </div>
  </UContainer>
</template>
