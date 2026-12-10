<template>
  <section class="page">
    <header class="page-head">
      <div>
        <h1>{{ config.title }}</h1>
        <p>{{ config.subtitle }}</p>
      </div>
      <button v-if="canCreate" class="btn primary" type="button" @click="openCreate">新建</button>
    </header>

    <div class="card filters">
      <div class="filter-grid">
        <label v-for="field in config.search" :key="field.key">
          <span>{{ field.label }}</span>
          <select v-if="field.type === 'select'" v-model="query[field.key]" class="control">
            <option value="">{{ field.placeholder || '全部' }}</option>
            <option v-for="opt in optionsOf(field)" :key="String(opt.value)" :value="String(opt.value)">{{ opt.label }}</option>
          </select>
          <input v-else v-model.trim="query[field.key]" class="control" :placeholder="field.placeholder || field.label" @keyup.enter="search" />
        </label>
      </div>
      <div class="filter-actions">
        <button class="btn ghost" type="button" @click="reset">重置</button>
        <button class="btn primary" type="button" @click="search">查询</button>
      </div>
    </div>

    <div class="card table-card">
      <div v-if="loading" class="loading-line"></div>
      <div class="table-scroll">
        <table class="sheet">
          <thead>
            <tr>
              <th v-for="col in config.columns" :key="col.key" :style="col.width ? { width: col.width } : undefined">{{ col.label }}</th>
              <th :style="{ width: config.recharge ? '248px' : '168px' }">操作</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="row in rows" :key="String(row.id)">
              <td v-for="col in config.columns" :key="col.key" :class="{ clip: true }">
                <span v-if="isStatus(col.key)" :class="['pill', statusTone(row[col.key])]">{{ show(row, col) }}</span>
                <template v-else>{{ show(row, col) }}</template>
              </td>
              <td class="ops">
                <button v-if="config.recharge" class="btn link" type="button" @click="openRecharge(row)">充值</button>
                <button class="btn link" type="button" @click="openView(row)">查看</button>
                <button v-if="canEdit" class="btn link" type="button" @click="openEdit(row)">编辑</button>
                <button v-if="config.copyable" class="btn link" type="button" @click="copyRow(row)">复制</button>
                <button v-if="canDelete" class="btn link danger-link" type="button" @click="askDelete(row)">删除</button>
              </td>
            </tr>
            <tr v-if="!loading && !rows.length">
              <td :colspan="config.columns.length + 1" class="empty">没有符合条件的数据</td>
            </tr>
          </tbody>
        </table>
      </div>
      <div class="pager">
        <span>共 {{ total }} 条</span>
        <label>
          每页
          <select :value="pageSize" @change="changeSize">
            <option :value="10">10</option>
            <option :value="20">20</option>
            <option :value="50">50</option>
          </select>
        </label>
        <button type="button" :disabled="pageNo <= 1" @click="toPage(pageNo - 1)">‹</button>
        <button type="button" class="on">{{ pageNo }}</button>
        <button type="button" :disabled="pageNo >= pages" @click="toPage(pageNo + 1)">›</button>
      </div>
    </div>

    <div v-if="editing" class="mask">
      <div class="dialog" role="dialog">
        <h3>{{ form.id ? '编辑' : '新建' }}{{ config.title }}</h3>
        <p class="sub">带星号的字段为必填</p>
        <div class="form-grid">
          <template v-for="field in config.fields" :key="field.key">
            <div v-if="field.section" class="section-title">{{ field.section }}</div>
            <div class="field" :class="{ full: field.type === 'textarea' || field.type === 'images' || field.type === 'video' }">
              <span>{{ field.label }}<i v-if="field.required" class="req">*</i></span>
              <textarea v-if="field.type === 'textarea'" v-model="form[field.key]" class="control" :placeholder="field.placeholder"></textarea>
              <ImageUpload v-else-if="field.type === 'images'" v-model="form[field.key]" :max-count="field.maxCount || 1" />
              <VideoUpload v-else-if="field.type === 'video'" v-model="form[field.key]" />
              <select v-else-if="field.type === 'select'" v-model="form[field.key]" class="control" @change="onSelect(field)">
                <option value="">请选择</option>
                <option v-for="opt in optionsOf(field)" :key="String(opt.value)" :value="String(opt.value)">{{ opt.label }}</option>
              </select>
              <input
                v-else
                v-model="form[field.key]"
                class="control"
                :type="inputType(field)"
                :placeholder="field.placeholder || `请输入${field.label}`"
              />
              <small v-if="limitHint(field)" class="limit-hint" :class="{ over: limitExceeded(field) }">{{ limitHint(field) }}</small>
              <small v-else-if="floorHint(field)" class="limit-hint" :class="{ over: floorExceeded(field) }">{{ floorHint(field) }}</small>
            </div>
          </template>
        </div>
        <div class="dialog-actions">
          <button class="btn ghost" type="button" @click="editing = false">取消</button>
          <button class="btn primary" type="button" :disabled="saving" @click="save">{{ saving ? '保存中…' : '保存' }}</button>
        </div>
      </div>
    </div>

    <div v-if="viewing" class="mask">
      <div class="dialog detail-dialog" role="dialog">
        <h3>{{ detailTitle }}</h3>
        <p v-if="detailSub" class="sub">{{ detailSub }}</p>
        <div class="detail">
          <template v-for="item in detailItems" :key="item.key">
            <div v-if="item.section" class="section-title">{{ item.section }}</div>
            <div class="detail-item" :class="{ full: item.full }">
              <span>{{ item.label }}</span>
              <div v-if="item.images.length" class="detail-images">
                <img v-for="path in item.images" :key="path" :src="fileAccessUrl(path)" :alt="item.label" />
              </div>
              <video v-else-if="item.video" :src="fileAccessUrl(item.video)" controls />
              <span v-else-if="item.status" :class="['pill', item.tone]">{{ item.text }}</span>
              <b v-else>{{ item.text }}</b>
            </div>
          </template>
          <template v-if="config.recharge">
            <div class="section-title">充值记录</div>
            <div class="detail-item full">
              <p v-if="rechargeRecordsLoading" class="recharge-empty">充值记录加载中…</p>
              <p v-else-if="!rechargeRecords.length" class="recharge-empty">暂无充值记录</p>
              <table v-else class="sheet recharge-sheet">
                <thead>
                  <tr>
                    <th>充值金额</th>
                    <th>备注</th>
                    <th>时间</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="item in rechargeRecords" :key="String(item.id)">
                    <td>{{ moneyText(item.chargenum) }}</td>
                    <td>{{ memoText(item.memo) }}</td>
                    <td>{{ textOf(item.createTime) }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </template>
        </div>
        <div class="dialog-actions">
          <button class="btn ghost" type="button" @click="viewing = null">关闭</button>
        </div>
      </div>
    </div>

    <div v-if="rechargeTarget" class="mask">
      <div class="confirm recharge-dialog">
        <h3>充值</h3>
        <p>{{ textOf(rechargeTarget[config.recharge?.nameKey || 'compony']) }}，当前已充值 {{ moneyText(rechargeTarget[config.recharge?.balanceKey || 'rechargenum']) }} 元。已入账金额不能修改，只能继续充值。</p>
        <label class="field">
          <span>本次充值<i class="req">*</i></span>
          <input v-model="rechargeAmount" class="control" type="number" min="0.01" step="0.01" placeholder="请输入大于 0 的金额" />
        </label>
        <label class="field">
          <span>备注说明</span>
          <textarea v-model="rechargeMemo" class="control" placeholder="选填"></textarea>
        </label>
        <div class="dialog-actions">
          <button class="btn ghost" type="button" @click="rechargeTarget = null">取消</button>
          <button class="btn primary" type="button" :disabled="rechargeSaving" @click="submitRecharge">{{ rechargeSaving ? '提交中…' : '确认充值' }}</button>
        </div>
      </div>
    </div>

    <div v-if="pendingDelete" class="mask">
      <div class="confirm">
        <h3>确认删除</h3>
        <p>删除后不可恢复，确定删除这条记录吗？</p>
        <div class="dialog-actions">
          <button class="btn ghost" type="button" @click="pendingDelete = null">取消</button>
          <button class="btn danger" type="button" @click="remove">删除</button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, reactive, ref, watch } from 'vue';
import { fetchAll, fetchPage, fileAccessUrl, http, type Row } from '@/api/http';
import ImageUpload from '@/components/ImageUpload.vue';
import VideoUpload from '@/components/VideoUpload.vue';
import type { ColumnDef, FieldDef, Option, ResourceDef } from '@/modules/resources';
import { useToastStore } from '@/stores/user';
import { textOf, toInputDate, toServerDate } from '@/utils/format';

const props = defineProps<{ config: ResourceDef }>();
const toast = useToastStore();

const rows = ref<Row[]>([]);
const total = ref(0);
const pageNo = ref(1);
const pageSize = ref(10);
const loading = ref(false);
const saving = ref(false);
const editing = ref(false);
const viewing = ref<Row | null>(null);
const pendingDelete = ref<Row | null>(null);
const editingSource = ref<Row | null>(null);
const rechargeTarget = ref<Row | null>(null);
const rechargeAmount = ref('');
const rechargeMemo = ref('');
const rechargeSaving = ref(false);
const rechargeRecords = ref<Row[]>([]);
const rechargeRecordsLoading = ref(false);
let rechargeRecordsToken = 0;
const query = reactive<Record<string, string>>({});
const form = reactive<Record<string, string>>({});
const remoteOptions = ref<Record<string, Option[]>>({});
const remoteRows = ref<Record<string, Row[]>>({});
const accountLimit = ref<number | null>(null);
let accountLimitToken = 0;

const pages = computed(() => Math.max(1, Math.ceil(total.value / pageSize.value)));
const canCreate = computed(() => props.config.creatable !== false);
const canEdit = computed(() => props.config.editable !== false);
const canDelete = computed(() => props.config.deletable !== false);
interface DetailItem {
  key: string;
  label: string;
  section: string;
  full: boolean;
  images: string[];
  video: string;
  status: boolean;
  tone: string;
  text: string;
}

const detailTitle = computed(() => {
  const row = viewing.value;
  if (!row) return '';
  const name = String(row.taskname || row.compony || row.appname || '').trim();
  return name || `${props.config.title}详情`;
});

const detailSub = computed(() => {
  const row = viewing.value;
  if (!row?.id) return '';
  return detailTitle.value === `${props.config.title}详情` ? '' : `${props.config.title} · ${row.id}`;
});

const detailItems = computed(() => {
  const row = viewing.value;
  if (!row) return [];
  const items: DetailItem[] = [];
  const seen = new Set<string>();
  const filled = new Set<string>();
  for (const field of props.config.fields) {
    if (field.optionsFrom?.fill) filled.add(field.optionsFrom.fill);
    seen.add(field.key);
    items.push(detailItem(row, field.key, field.label, field.section || '', field));
  }
  const extras = props.config.columns.filter((col) => !seen.has(col.key) && !filled.has(col.key));
  extras.forEach((col, index) => {
    items.push(detailItem(row, col.key, col.label, index === 0 ? '记录' : '', undefined, col));
  });
  return items;
});

function detailItem(row: Row, key: string, label: string, section: string, field?: FieldDef, col?: ColumnDef): DetailItem {
  const images = imagePaths(key, row);
  const video = videoPath(key, row);
  const value = row[key];
  const status = isStatus(key);
  return {
    key,
    label,
    section,
    full: field?.type === 'textarea' || field?.type === 'images' || field?.type === 'video',
    images,
    video,
    status,
    tone: status ? statusTone(value) : '',
    text: detailText(row, key, field, col),
  };
}

function detailText(row: Row, key: string, field?: FieldDef, col?: ColumnDef) {
  const named = field?.optionsFrom?.fill ? row[field.optionsFrom.fill] : undefined;
  if (named != null && String(named).trim()) return String(named);
  const value = row[key];
  const options = field?.options || col?.options || remoteOptions.value[key];
  const opt = options?.find((item) => String(item.value) === String(value));
  if (opt) return opt.label;
  if (key === props.config.recharge?.balanceKey) return moneyText(value);
  return textOf(value);
}

function optionsOf(field: FieldDef) {
  return remoteOptions.value[field.key] || field.options || [];
}

function inputType(field: FieldDef) {
  if (field.type === 'number') return 'number';
  if (field.type === 'date') return 'datetime-local';
  if (field.type === 'password') return 'password';
  return 'text';
}

const imageKeys = computed(() => new Set(props.config.fields.filter((field) => field.type === 'images').map((field) => field.key)));
const videoKeys = computed(() => new Set(props.config.fields.filter((field) => field.type === 'video').map((field) => field.key)));

function imagePaths(key: string, row: Row | null) {
  if (!row || !imageKeys.value.has(key)) return [];
  return String(row[key] ?? '')
    .split(',')
    .map((item) => item.trim())
    .filter(Boolean);
}

function videoPath(key: string, row: Row | null) {
  if (!row || !videoKeys.value.has(key)) return '';
  return String(row[key] ?? '').trim();
}

function moneyText(value: unknown) {
  const n = Number(value);
  if (!Number.isFinite(n)) return '0.00';
  return n.toLocaleString('zh-CN', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
}

function memoText(value: unknown) {
  if (value == null || value === '') return '—';
  if (typeof value === 'string') return value;
  try {
    return JSON.stringify(value);
  } catch {
    return String(value);
  }
}

function show(row: Row, col: ColumnDef) {
  if (col.key === props.config.recharge?.balanceKey) return moneyText(row[col.key]);
  const value = row[col.key];
  const opt = col.options?.find((item) => String(item.value) === String(value));
  if (opt) return opt.label;
  return textOf(value);
}

function isStatus(key: string) {
  return key === 'onlinestatus' || key === 'paystatus';
}

function statusTone(value: unknown) {
  const n = Number(value);
  if (n === 1 || n === 3) return 'ok';
  if (n === 2 || n === 4 || n === 5) return 'bad';
  if (n === 0) return '';
  return 'warn';
}

function blankQuery() {
  for (const key of Object.keys(query)) delete query[key];
  for (const field of props.config.search) query[field.key] = '';
}

async function loadRemote() {
  const fields = [...props.config.fields, ...props.config.search].filter((field) => field.optionsFrom);
  const seen = new Set<string>();
  await Promise.all(
    fields.map(async (field) => {
      const from = field.optionsFrom;
      if (!from || seen.has(field.key)) return;
      seen.add(field.key);
      try {
        const page = await fetchPage(`${from.endpoint}/list`, { pageNo: 1, pageSize: 500 });
        remoteRows.value[field.key] = page.records;
        remoteOptions.value[field.key] = page.records.map((row) => ({
          label: String(row[from.label] ?? row.id ?? ''),
          value: String(row[from.value] ?? ''),
        }));
      } catch {
        remoteOptions.value[field.key] = [];
      }
    }),
  );
}

async function load() {
  loading.value = true;
  try {
    const params: Record<string, unknown> = { pageNo: pageNo.value, pageSize: pageSize.value };
    for (const field of props.config.search) {
      const value = query[field.key];
      if (value !== '' && value != null) params[field.key] = value;
    }
    const page = await fetchPage(`${props.config.endpoint}/list`, params);
    rows.value = page.records;
    total.value = page.total;
  } catch (err) {
    rows.value = [];
    total.value = 0;
    toast.err(err instanceof Error ? err.message : '加载失败');
  } finally {
    loading.value = false;
  }
}

function search() {
  pageNo.value = 1;
  load();
}

function reset() {
  blankQuery();
  search();
}

function toPage(next: number) {
  pageNo.value = next;
  load();
}

function changeSize(event: Event) {
  pageSize.value = Number((event.target as HTMLSelectElement).value);
  pageNo.value = 1;
  load();
}

function fillForm(row?: Row) {
  for (const key of Object.keys(form)) delete form[key];
  form.id = row?.id ? String(row.id) : '';
  for (const field of props.config.fields) {
    const raw = row?.[field.key];
    if (field.type === 'date') form[field.key] = toInputDate(raw);
    else form[field.key] = raw == null ? '' : String(raw);
    const fill = field.optionsFrom?.fill;
    if (fill) form[fill] = row?.[fill] == null ? '' : String(row[fill]);
  }
}

function money(value: unknown) {
  const n = Number(value);
  if (!Number.isFinite(n)) return 0;
  return Math.round(n * 100) / 100;
}

async function loadAccountLimit() {
  const rule = props.config.amountLimit;
  const token = ++accountLimitToken;
  accountLimit.value = null;
  if (!rule) return;
  const accountId = String(form[rule.accountKey] || '');
  if (!accountId) return;
  try {
    const account = (await http.get(`${rule.accountEndpoint}/queryById`, { params: { id: accountId } })).data as Row;
    if (token !== accountLimitToken) return;
    accountLimit.value = money(account?.[rule.limitKey]);
  } catch {
    if (token === accountLimitToken) accountLimit.value = null;
  }
}

function limitHint(field: FieldDef) {
  if (field.key !== props.config.amountLimit?.amountKey || accountLimit.value == null) return '';
  return `该广告主已充值金额 ${accountLimit.value}`;
}

function limitExceeded(field: FieldDef) {
  const rule = props.config.amountLimit;
  if (!rule || field.key !== rule.amountKey || accountLimit.value == null) return false;
  return money(form[rule.amountKey]) > accountLimit.value;
}

function fieldLabel(key: string) {
  return props.config.fields.find((field) => field.key === key)?.label || '';
}

function floorHint(field: FieldDef) {
  const rule = props.config.amountFloor;
  if (!rule || field.key !== rule.amountKey) return '';
  return `不能低于${fieldLabel(rule.floorKey)}`;
}

function floorExceeded(field: FieldDef) {
  const rule = props.config.amountFloor;
  if (!rule || field.key !== rule.amountKey) return false;
  if (form[rule.amountKey] === '' && form[rule.floorKey] === '') return false;
  return money(form[rule.amountKey]) < money(form[rule.floorKey]);
}

function amountFloorMessage() {
  const rule = props.config.amountFloor;
  if (!rule || !floorExceeded({ key: rule.amountKey, label: '' })) return '';
  return `${fieldLabel(rule.amountKey)}不能低于${fieldLabel(rule.floorKey)}`;
}

function openCreate() {
  editingSource.value = null;
  fillForm();
  accountLimit.value = null;
  editing.value = true;
}

async function openEdit(row: Row) {
  editingSource.value = row;
  fillForm(row);
  editing.value = true;
  try {
    const full = (await http.get(`${props.config.endpoint}/queryById`, { params: { id: row.id } })).data as Row;
    if (full && typeof full === 'object') {
      editingSource.value = { ...row, ...full };
      fillForm(editingSource.value);
    }
  } catch {
    /* keep list row */
  }
  await loadAccountLimit();
}

function openRecharge(row: Row) {
  rechargeTarget.value = row;
  rechargeAmount.value = '';
  rechargeMemo.value = '';
}

async function submitRecharge() {
  const rule = props.config.recharge;
  const row = rechargeTarget.value;
  if (!rule || !row) return;
  const amount = Number(rechargeAmount.value);
  if (!Number.isFinite(amount) || amount <= 0) {
    toast.err('请输入大于 0 的充值金额');
    return;
  }
  rechargeSaving.value = true;
  try {
    await http.post(`${rule.endpoint}/add`, {
      cusid: row.id,
      cusname: row[rule.nameKey] || '',
      chargenum: Math.round(amount * 100) / 100,
      memo: rechargeMemo.value.trim(),
    });
    toast.ok('已充值');
    rechargeTarget.value = null;
    await load();
  } catch (err) {
    toast.err(err instanceof Error ? err.message : '充值失败');
  } finally {
    rechargeSaving.value = false;
  }
}

async function openView(row: Row) {
  viewing.value = row;
  rechargeRecords.value = [];
  const rule = props.config.recharge;
  if (!rule || !row.id) return;
  const token = ++rechargeRecordsToken;
  rechargeRecordsLoading.value = true;
  try {
    const list = await fetchAll(`${rule.endpoint}/list`, { cusid: row.id });
    if (token !== rechargeRecordsToken) return;
    rechargeRecords.value = list
      .filter((item) => item.cusid == null || item.cusid === '' || String(item.cusid) === String(row.id))
      .sort((a, b) => String(b.createTime || '').localeCompare(String(a.createTime || '')));
  } catch (err) {
    if (token !== rechargeRecordsToken) return;
    rechargeRecords.value = [];
    toast.err(err instanceof Error ? err.message : '充值记录加载失败');
  } finally {
    if (token === rechargeRecordsToken) rechargeRecordsLoading.value = false;
  }
}

function onSelect(field: FieldDef) {
  const from = field.optionsFrom;
  if (from?.fill && from.fillFrom) {
    const picked = remoteRows.value[field.key]?.find((row) => String(row[from.value]) === String(form[field.key]));
    form[from.fill] = picked ? String(picked[from.fillFrom] ?? '') : '';
  }
  if (field.key === props.config.amountLimit?.accountKey) loadAccountLimit();
}

async function amountLimitMessage() {
  const rule = props.config.amountLimit;
  if (!rule) return '';
  const accountId = String(form[rule.accountKey] || '');
  if (!accountId) return '';
  const account = (await http.get(`${rule.accountEndpoint}/queryById`, { params: { id: accountId } })).data as Row;
  const limit = money(account?.[rule.limitKey]);
  accountLimit.value = limit;
  const amount = money(form[rule.amountKey]);
  if (amount > limit) {
    const label = props.config.fields.find((field) => field.key === rule.amountKey)?.label || '金额';
    return `${label} ${amount} 超过该广告主已充值金额 ${limit}`;
  }
  return '';
}

function payload() {
  const body: Record<string, unknown> = {};
  if (form.id) body.id = form.id;
  for (const field of props.config.fields) {
    const value = form[field.key] ?? '';
    if (field.type === 'number') body[field.key] = value === '' ? null : Number(value);
    else if (field.type === 'select' && field.options?.some((opt) => typeof opt.value === 'number')) {
      body[field.key] = value === '' ? null : Number(value);
    } else if (field.type === 'date') body[field.key] = value ? toServerDate(value) : '';
    else body[field.key] = value;
  }
  for (const field of props.config.fields) {
    const fill = field.optionsFrom?.fill;
    if (fill && Object.prototype.hasOwnProperty.call(form, fill)) body[fill] = form[fill];
  }
  const balanceKey = props.config.recharge?.balanceKey;
  if (body.id && balanceKey && editingSource.value) body[balanceKey] = money(editingSource.value[balanceKey]);
  return body;
}

async function save() {
  for (const field of props.config.fields) {
    if (field.required && !String(form[field.key] || '').trim()) {
      toast.err(`请填写${field.label}`);
      return;
    }
  }
  const floorMessage = amountFloorMessage();
  if (floorMessage) {
    toast.err(floorMessage);
    return;
  }
  saving.value = true;
  try {
    const limitMessage = await amountLimitMessage();
    if (limitMessage) {
      toast.err(limitMessage);
      return;
    }
    const action = form.id ? 'edit' : 'add';
    await http.post(`${props.config.endpoint}/${action}`, payload());
    toast.ok(form.id ? '已保存' : '已创建');
    editing.value = false;
    await load();
  } catch (err) {
    toast.err(err instanceof Error ? err.message : '保存失败');
  } finally {
    saving.value = false;
  }
}

function askDelete(row: Row) {
  pendingDelete.value = row;
}

async function remove() {
  const row = pendingDelete.value;
  if (!row) return;
  try {
    await http.delete(`${props.config.endpoint}/delete`, { params: { id: row.id } });
    toast.ok('已删除');
    pendingDelete.value = null;
    await load();
  } catch (err) {
    toast.err(err instanceof Error ? err.message : '删除失败');
  }
}

async function copyRow(row: Row) {
  try {
    await http.get(`${props.config.endpoint}/copy`, { params: { id: row.id } });
    toast.ok('已复制');
    await load();
  } catch (err) {
    toast.err(err instanceof Error ? err.message : '复制失败');
  }
}

watch(
  () => props.config.key,
  () => {
    blankQuery();
    pageNo.value = 1;
    load();
    loadRemote();
  },
);

onMounted(() => {
  blankQuery();
  load();
  loadRemote();
});
</script>

<style scoped>
.page-head, .table-card { margin-bottom: 14px; }
.page-head { display: flex; justify-content: space-between; align-items: flex-end; gap: 12px; }
h1 { margin: 0; font-size: 22px; font-weight: 650; }
.page-head p { margin: 6px 0 0; color: var(--muted); font-size: 13px; }
.filters { padding: 16px; margin-bottom: 14px; }
.filter-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}
.filter-grid label span { display: block; margin-bottom: 6px; color: #8a7d81; font-size: 12px; }
.filter-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 14px; }
.table-card { padding: 8px 8px 12px; overflow: hidden; }
.table-scroll { overflow: auto; }
.ops { white-space: nowrap; }
.ops .btn { margin-right: 10px; }
.danger-link { color: #d23b45; }
.recharge-dialog { width: min(460px, 100%); }
.recharge-dialog .field { display: block; margin-bottom: 12px; }
.recharge-dialog .field span { display: block; margin-bottom: 6px; color: #6d6165; font-size: 12px; }
.recharge-empty { margin: 0; color: #8d8084; font-size: 13px; }
.recharge-sheet { font-size: 13px; }
.recharge-sheet th { color: #8d8084; font-weight: 550; }
.recharge-sheet td { padding-top: 8px; padding-bottom: 8px; }
.limit-hint { display: block; margin-top: 6px; color: #8d8084; font-size: 12px; }
.limit-hint.over { color: #d23b45; }
@media (max-width: 1100px) {
  .filter-grid { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 720px) {
  .filter-grid, .detail { grid-template-columns: 1fr; }
}
</style>
