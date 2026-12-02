<template>
  <div class="uploader">
    <div v-for="(path, index) in paths" :key="path + index" class="thumb">
      <img :src="fileAccessUrl(path)" :alt="nameOf(path)" />
      <button type="button" class="remove" @click="remove(index)">移除</button>
    </div>
    <label v-if="paths.length < maxCount" class="add">
      <input type="file" accept="image/*" :disabled="uploading" @change="onPick" />
      <span>{{ uploading ? '上传中…' : '上传' }}</span>
    </label>
    <p class="hint">最多 {{ maxCount }} 张，保存的是上传后的文件路径</p>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';
import { fileAccessUrl, uploadFile } from '@/api/http';
import { useToastStore } from '@/stores/user';

const props = withDefaults(
  defineProps<{
    modelValue?: string;
    maxCount?: number;
  }>(),
  { modelValue: '', maxCount: 1 },
);
const emit = defineEmits<{ 'update:modelValue': [value: string] }>();
const toast = useToastStore();
const uploading = ref(false);

const paths = computed(() =>
  props.modelValue
    .split(',')
    .map((item) => item.trim())
    .filter(Boolean),
);

function nameOf(path: string) {
  const parts = path.split(/[/\\]/);
  return parts[parts.length - 1] || '图片';
}

function write(next: string[]) {
  emit('update:modelValue', next.join(','));
}

function remove(index: number) {
  const next = paths.value.slice();
  next.splice(index, 1);
  write(next);
}

async function onPick(event: Event) {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  input.value = '';
  if (!file) return;
  if (!file.type.startsWith('image/')) {
    toast.err('请上传图片');
    return;
  }
  if (paths.value.length >= props.maxCount) {
    toast.err(`最多上传 ${props.maxCount} 张`);
    return;
  }
  uploading.value = true;
  try {
    const path = await uploadFile(file);
    write([...paths.value, path]);
  } catch (error) {
    toast.err(error instanceof Error ? error.message : '上传失败');
  } finally {
    uploading.value = false;
  }
}
</script>

<style scoped>
.uploader { display: flex; flex-wrap: wrap; gap: 10px; }
.thumb, .add {
  width: 96px;
  height: 96px;
  border-radius: 10px;
  overflow: hidden;
  position: relative;
  background: #f7f3f3;
}
.thumb img { width: 100%; height: 100%; object-fit: cover; display: block; }
.remove {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  border: 0;
  background: rgba(50, 20, 28, 0.62);
  color: #fff;
  font-size: 12px;
  height: 24px;
}
.add {
  display: grid;
  place-items: center;
  border: 1px dashed #e4cfd3;
  color: #ad102b;
  cursor: pointer;
  font-size: 13px;
}
.add input { display: none; }
.hint { flex-basis: 100%; margin: 0; color: #a09094; font-size: 12px; }
</style>
