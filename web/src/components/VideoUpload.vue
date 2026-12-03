<template>
  <div class="video-uploader">
    <div v-if="path" class="file">
      <video :src="fileAccessUrl(path)" controls />
      <button type="button" class="btn ghost" @click="clear">移除</button>
    </div>
    <label v-else class="pick">
      <input type="file" accept="video/*" :disabled="uploading" @change="onPick" />
      <span>{{ uploading ? '上传中…' : '上传' }}</span>
    </label>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';
import { fileAccessUrl, uploadFile } from '@/api/http';
import { useToastStore } from '@/stores/user';

const props = withDefaults(defineProps<{ modelValue?: string }>(), { modelValue: '' });
const emit = defineEmits<{ 'update:modelValue': [value: string] }>();
const toast = useToastStore();
const uploading = ref(false);

const path = computed(() => props.modelValue.trim());

function clear() {
  emit('update:modelValue', '');
}

async function onPick(event: Event) {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  input.value = '';
  if (!file) return;
  if (!file.type.startsWith('video/')) {
    toast.err('请上传视频');
    return;
  }
  uploading.value = true;
  try {
    emit('update:modelValue', await uploadFile(file));
  } catch (error) {
    toast.err(error instanceof Error ? error.message : '上传失败');
  } finally {
    uploading.value = false;
  }
}
</script>

<style scoped>
.file { display: grid; gap: 8px; justify-items: start; }
video { width: min(100%, 360px); max-height: 200px; border-radius: 10px; background: #1c1416; }
.pick {
  display: inline-flex;
  align-items: center;
  height: 36px;
  padding: 0 14px;
  border: 1px solid #e4cfd3;
  border-radius: 8px;
  color: #ad102b;
  cursor: pointer;
  font-size: 13px;
}
.pick input { display: none; }
</style>
