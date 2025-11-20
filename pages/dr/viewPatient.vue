<template>
  <v-main>
    <v-container class="py-6">
      <v-card elevation="2">
        <v-card-title class="text-h6 font-weight-bold">
          病患資料查詢（依看診時段 / 姓名 / 看診號碼）
        </v-card-title>

        <v-card-text>
          <!-- 查詢條件 -->
          <v-form @submit.prevent="onSearch">
            <v-row>
              <!-- 看診日期：日曆選擇器，可清空 -->
              <v-col cols="12" md="3">
                <v-menu
                  v-model="dateMenu"
                  :close-on-content-click="false"
                  transition="scale-transition"
                  offset-y
                >
                  <template #activator="{ props }">
                    <v-text-field
                      v-bind="props"
                      v-model="searchDate"
                      label="看診日期"
                      density="comfortable"
                      readonly
                      clearable
                      @click:clear="clearDate"
                    />
                  </template>

                  <v-card>
                    <v-date-picker
                      v-model="dateValue"
                      @update:model-value="onDateSelected"
                      show-adjacent-months
                    />
                    <v-card-actions>
                      <v-spacer></v-spacer>
                      <v-btn text @click="clearDate">清除</v-btn>
                      <v-btn text @click="dateMenu = false">關閉</v-btn>
                    </v-card-actions>
                  </v-card>
                </v-menu>
              </v-col>

              <!-- 看診時段 -->
              <v-col cols="12" md="3">
                <v-select
                  v-model="searchSession"
                  :items="sessionOptions"
                  label="看診時段"
                  density="comfortable"
                  clearable
                />
              </v-col>

              <!-- 姓名 -->
              <v-col cols="12" md="3">
                <v-text-field
                  v-model="searchName"
                  label="姓名"
                  density="comfortable"
                  clearable
                />
              </v-col>

              <!-- 看診號碼 -->
              <v-col cols="12" md="3">
                <v-text-field
                  v-model="searchVisitNumber"
                  label="看診號碼"
                  type="number"
                  density="comfortable"
                  clearable
                />
              </v-col>
            </v-row>

            <v-row justify="end" class="mt-2">
              <v-col cols="12" md="4" class="d-flex justify-end ga-2">
                <v-btn variant="outlined" color="secondary" @click="onReset">
                  清除條件
                </v-btn>
                <v-btn color="primary" type="submit">
                  查詢
                </v-btn>
              </v-col>
            </v-row>
          </v-form>

          <v-divider class="my-4" />

          <!-- 查詢結果 -->
          <v-alert
            v-if="patientStore.loading"
            type="info"
            variant="tonal"
            class="mb-4"
          >
            載入資料中，請稍候…
          </v-alert>

          <v-alert
            v-else-if="patientStore.error"
            type="error"
            variant="tonal"
            class="mb-4"
          >
            {{ patientStore.error }}
          </v-alert>

          <v-alert
            v-else-if="filteredPatients.length === 0"
            type="warning"
            variant="tonal"
            class="mb-4"
          >
            查無符合條件的資料。
          </v-alert>

          <v-table v-else density="comfortable">
            <thead>
              <tr>
                <th>ID</th>
                <th>看診日期</th>
                <th>看診時段</th>
                <th>姓名</th>
                <th>看診號碼</th>
                <th>動作</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="p in filteredPatients" :key="p.id">
                <td>{{ p.id }}</td>
                <td>{{ p.visitDate ?? "—" }}</td>
                <td>{{ sessionLabel(p.session) }}</td>
                <td>{{ p.name ?? "—" }}</td>
                <td>{{ p.visitNumber ?? "—" }}</td>
                <td>
                  <v-btn size="small" variant="text" @click="showDetail(p)">
                    明細
                  </v-btn>
                </td>
              </tr>
            </tbody>
          </v-table>

          <!-- 明細 -->
          <v-expand-transition>
            <v-card v-if="selectedPatient" class="mt-6" variant="outlined">
              <v-card-title class="text-h6">
                問診明細（ID：{{ selectedPatient.id }}）
              </v-card-title>

              <v-card-text>
                <v-row>
                  <v-col cols="12" sm="6">
                    <strong>看診日期：</strong>{{ selectedPatient.visitDate ?? "—" }}
                  </v-col>
                  <v-col cols="12" sm="6">
                    <strong>看診時段：</strong>{{ sessionLabel(selectedPatient.session) }}
                  </v-col>
                </v-row>

                <v-divider class="my-3" />

                <div class="text-body-2">
                  <div
                    v-for="entry in visibleDetailEntries"
                    :key="entry[0]"
                    class="mb-1"
                  >
                    <strong>{{ labelOf(entry[0] as string) }}：</strong>
                    <!-- 支援多行（如備註一行一項） -->
                    <span style="white-space: pre-line">{{ formatValue(entry[1]) }}</span>
                  </div>
                </div>
              </v-card-text>
            </v-card>
          </v-expand-transition>
        </v-card-text>
      </v-card>
    </v-container>
  </v-main>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { usePatientStore, type PatientForm } from "~/stores/patient";

const patientStore = usePatientStore();

/* ---------- 日期邏輯（可清空 & 格式化） ---------- */
const dateMenu = ref(false);
const dateValue = ref<Date | null>(null);
const searchDate = ref<string>("");

const toYMD = (d: Date): string => {
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, "0");
  const da = String(d.getDate()).padStart(2, "0");
  return `${y}-${m}-${da}`;
};

const onDateSelected = (v: Date | null) => {
  if (v instanceof Date) {
    searchDate.value = toYMD(v);
  }
  dateMenu.value = false;
};

const clearDate = () => {
  searchDate.value = "";
  dateValue.value = null;
  dateMenu.value = false;
};

/* ---------- 查詢欄位 ---------- */
const searchSession = ref<string | null>(null);
const searchName = ref<string>("");
const searchVisitNumber = ref<string>("");

const sessionOptions = [
  { title: "早上診", value: "morning" },
  { title: "下午診", value: "afternoon" },
  { title: "夜間診", value: "evening" },
];

/* ---------- 中文欄位名稱（完整） ---------- */
const fieldLabels: Record<string, string> = {
  id: "ID",
  name: "姓名",
  visitNumber: "看診號碼",
  gender: "性別",
  age: "年齡",
  heightCm: "身高",
  weightKg: "體重",
  bmi: "BMI",
  bpSys: "收縮壓",
  bpDia: "舒張壓",
  pulseRate: "心跳 / 脈搏",

  visitDate: "看診日期",
  session: "看診時段",

  chestTightnessPain: "胸悶胸痛",
  chestTightnessPainDurationValue: "胸悶胸痛-持續時間",
  chestTightnessPainDurationUnit: "胸悶胸痛-時間單位",
  chestTightnessPainFrequency: "胸悶胸痛-頻率",
  chestTightnessPainLocation: "胸悶胸痛-位置",
  chestTightnessPainSyncope: "胸悶胸痛-是否昏倒",

  dyspnea: "呼吸困難",
  dyspneaDurationValue: "呼吸困難-持續時間",
  dyspneaDurationUnit: "呼吸困難-時間單位",
  dyspneaFrequency: "呼吸困難-頻率",

  palpitation: "心悸",
  palpitationDurationValue: "心悸-持續時間",
  palpitationDurationUnit: "心悸-時間單位",
  palpitationFrequency: "心悸-頻率",
  palpitationType: "心悸-類型",

  dizziness: "頭暈",
  dizzinessDurationValue: "頭暈-持續時間",
  dizzinessDurationUnit: "頭暈-時間單位",
  dizzinessFrequency: "頭暈-頻率",
  dizzinessType: "頭暈-類型",

  edema: "下肢水腫",
  edemaDurationValue: "下肢水腫-持續時間",
  edemaDurationUnit: "下肢水腫-時間單位",
  edemaFrequency: "下肢水腫-頻率",
  edemaType: "下肢水腫-類型",

  claudication: "間歇性跛行",
  claudicationDurationValue: "間歇性跛行-持續時間",
  claudicationDurationUnit: "間歇性跛行-時間單位",
  claudicationFrequency: "間歇性跛行-頻率",

  hypertensionPoorControl: "高血壓控制不佳",
  hypertensionPoorControlDurationValue: "高血壓控制不佳-持續時間",
  hypertensionPoorControlDurationUnit: "高血壓控制不佳-時間單位",
  hypertensionPoorControlFrequency: "高血壓控制不佳-頻率",

  hypertensionRecentSys: "近期收縮壓",
  hypertensionRecentDia: "近期舒張壓",
  hypertensionMedicationAdherence: "用藥遵從性",
  hypertensionMedNames: "降壓藥物名稱",

  otherSymptom: "其他狀況",
  otherSymptomDurationValue: "其他狀況-持續時間",
  otherSymptomDurationUnit: "其他狀況-時間單位",
  otherSymptomFrequency: "其他狀況-頻率",
  otherDescription: "其他狀況描述",

  medicalHistory1: "過去病史 1",
  medicalHistory2: "過去病史 2",
  medicalHistory2Notes: "過去病史備註",
  medicalHistory2WithNotes: "過去病史（含備註）",

  familyHistory: "家族病史",
  familyHistoryNotes: "家族病史備註",
  familyHistoryWithNotes: "家族病史（含備註）",

  opHistory: "手術史",
  surgeryName: "手術名稱",

  drugAllergy: "藥物過敏",
  allergyName: "過敏來源",

  livingStatus: "生活狀態",
  educationLevel: "教育程度",

  smokingStatus: "抽菸狀況",
  smokeYears: "抽菸年數",
  smokePerDay: "每日抽菸量",

  alcoholStatus: "飲酒狀況",
  alcoholAmountCc: "飲酒量（cc）",
  alcoholFrequencyDays: "飲酒頻率（天）",
  alcoholDrinkName: "酒的種類",

  // 家族病史各項 key 的中文（給備註用）
  hypertension: "高血壓",
  diabetes: "糖尿病",
  heartDisease: "心臟病",
  malignancy: "惡性腫瘤",
};

const labelOf = (key: string): string => fieldLabels[key] ?? key;

/* 家族病史各項目對應的中文，給 familyHistory 使用 */
const familyHistoryItemLabels: Record<string, string> = {
  hypertension: "高血壓",
  diabetes: "糖尿病",
  heartDisease: "心臟病",
  malignancy: "惡性腫瘤",
};

/* ---------- 判斷欄位是否「沒有東西」或是 none ---------- */
const isEmptyField = (value: any): boolean => {
  if (value === null || value === undefined) return true;

  if (typeof value === "string") {
    const trimmed = value.trim();
    if (!trimmed) return true;
    if (trimmed === "—" || trimmed === "-") return true;
    if (trimmed.toLowerCase() === "none") return true;
    return false;
  }

  if (Array.isArray(value)) {
    return value.length === 0;
  }

  if (typeof value === "object") {
    return Object.keys(value).length === 0;
  }

  return false;
};

/* ---------- 顯示順序與群組 ---------- */
type DetailEntry = [string, any];

const basicKeys: string[] = [
  "name",
  "gender",
  "age",
  "heightCm",
  "weightKg",
  "bmi",
  "visitNumber",
  "visitDate",
  "session",
  "bpSys",
  "bpDia",
  "pulseRate",
];

const groupDefs: { root: string; keys: string[] }[] = [
  {
    root: "chestTightnessPain",
    keys: [
      "chestTightnessPain",
      "chestTightnessPainDurationValue",
      "chestTightnessPainDurationUnit",
      "chestTightnessPainFrequency",
      "chestTightnessPainLocation",
      "chestTightnessPainSyncope",
    ],
  },
  {
    root: "dyspnea",
    keys: [
      "dyspnea",
      "dyspneaDurationValue",
      "dyspneaDurationUnit",
      "dyspneaFrequency",
    ],
  },
  {
    root: "palpitation",
    keys: [
      "palpitation",
      "palpitationDurationValue",
      "palpitationDurationUnit",
      "palpitationFrequency",
      "palpitationType",
    ],
  },
  {
    root: "dizziness",
    keys: [
      "dizziness",
      "dizzinessDurationValue",
      "dizzinessDurationUnit",
      "dizzinessFrequency",
      "dizzinessType",
    ],
  },
  {
    root: "edema",
    keys: [
      "edema",
      "edemaDurationValue",
      "edemaDurationUnit",
      "edemaFrequency",
      "edemaType",
    ],
  },
  {
    root: "claudication",
    keys: [
      "claudication",
      "claudicationDurationValue",
      "claudicationDurationUnit",
      "claudicationFrequency",
    ],
  },
  {
    root: "hypertensionPoorControl",
    keys: [
      "hypertensionPoorControl",
      "hypertensionPoorControlDurationValue",
      "hypertensionPoorControlDurationUnit",
      "hypertensionPoorControlFrequency",
      "hypertensionRecentSys",
      "hypertensionRecentDia",
      "hypertensionMedicationAdherence",
      "hypertensionMedNames",
    ],
  },
  {
    root: "otherSymptom",
    keys: [
      "otherSymptom",
      "otherSymptomDurationValue",
      "otherSymptomDurationUnit",
      "otherSymptomFrequency",
      "otherDescription",
    ],
  },
];

const otherGroups: string[] = [
  "medicalHistory1",
  "medicalHistory2",
  "medicalHistory2Notes",
  "medicalHistory2WithNotes",
  "familyHistory",
  "familyHistoryNotes",
  "familyHistoryWithNotes",
  "opHistory",
  "surgeryName",
  "drugAllergy",
  "allergyName",
  "livingStatus",
  "educationLevel",
  "smokingStatus",
  "smokeYears",
  "smokePerDay",
  "alcoholStatus",
  "alcoholAmountCc",
  "alcoholFrequencyDays",
  "alcoholDrinkName",
];

/* ---------- 查詢結果 ---------- */
const filteredPatients = computed<PatientForm[]>(() => {
  return patientStore.list.filter((p) => {
    if (searchDate.value && p.visitDate !== searchDate.value) return false;
    if (searchSession.value && p.session !== searchSession.value) return false;
    if (searchName.value && p.name !== searchName.value) return false;

    if (searchVisitNumber.value) {
      const num = Number(searchVisitNumber.value);
      if (Number.isNaN(num) || p.visitNumber !== num) return false;
    }

    return true;
  });
});

/* ---------- 明細 ---------- */
const selectedPatient = ref<PatientForm | null>(null);

const showDetail = (p: PatientForm) => {
  selectedPatient.value = p;
};

const sessionLabel = (s: any) => {
  if (s === "morning") return "早上診";
  if (s === "afternoon") return "下午診";
  if (s === "evening") return "夜間診";
  return "—";
};

const formatValue = (v: any): string => {
  if (v === null || v === undefined) return "—";
  if (Array.isArray(v)) return v.join(", ");
  if (typeof v === "object") return JSON.stringify(v);
  return String(v);
};

/* 只顯示「有內容」的欄位，且同一群組連續顯示，病史 / 家族史備註排版好 */
const visibleDetailEntries = computed<DetailEntry[]>(() => {
  if (!selectedPatient.value) return [];

  const p = selectedPatient.value as Record<string, any>;
  const result: DetailEntry[] = [];
  const used = new Set<string>();

  const addIfNotEmpty = (key: string) => {
    if (key in p && !isEmptyField(p[key])) {
      result.push([key, p[key]]);
      used.add(key);
    }
  };

  // 1. 基本欄位
  for (const key of basicKeys) addIfNotEmpty(key);

  // 2. 症狀群組
  for (const group of groupDefs) {
    const rootVal = p[group.root];

    // root 是 none 或完全空 → 整組略過
    if (
      typeof rootVal === "string" &&
      rootVal.trim().toLowerCase() === "none"
    ) {
      group.keys.forEach((k) => used.add(k));
      continue;
    }
    if (isEmptyField(rootVal)) {
      group.keys.forEach((k) => used.add(k));
      continue;
    }

    // 否則這組要顯示：依順序列出有內容的
    for (const key of group.keys) addIfNotEmpty(key);
  }

  // 3. 其他欄位（病史、家族病史、生活習慣等）
  for (const key of otherGroups) {
    if (used.has(key)) continue;

    // ⭐ 不顯示：raw JSON 的備註欄位（只拿來組合 WithNotes）
    if (key === "medicalHistory2Notes" || key === "familyHistoryNotes") {
      used.add(key);
      continue;
    }

    // ⭐ 特殊處理：過去病史（含備註）
    if (key === "medicalHistory2WithNotes") {
      const notesSrc =
        p.medicalHistory2Notes && typeof p.medicalHistory2Notes === "object"
          ? p.medicalHistory2Notes
          : p.medicalHistory2WithNotes;

      if (notesSrc && typeof notesSrc === "object") {
        const entries = Object.entries(notesSrc)
          .filter(([, v]) => !isEmptyField(v))
          .map(([k, v]) => {
            // medicalHistory2Notes 的 key 已經是中文（慢性肺部疾病、惡性腫瘤…）
            const label = typeof k === "string" ? k : labelOf(String(k));
            return `${label}：${v}`;
          });

        if (entries.length > 0) {
          result.push([key, entries.join("\n")]);
          used.add(key);
        }
      }
      continue;
    }

    // ⭐ 特殊處理：家族病史（列出疾病清單）
    if (key === "familyHistory") {
      const raw = p.familyHistory;
      const arr = Array.isArray(raw) ? raw : [];
      const labels = arr
        .map((k: string) => familyHistoryItemLabels[k] ?? k)
        .filter((s) => !!s && s.trim().length > 0);

      if (labels.length > 0) {
        result.push([key, labels.join("、")]); // 家族病史：高血壓、糖尿病…
        used.add(key);
      }
      continue;
    }

    // ⭐ 特殊處理：家族病史（含備註） → 只顯示有備註的疾病
    if (key === "familyHistoryWithNotes") {
      const notesSrc =
        p.familyHistoryNotes && typeof p.familyHistoryNotes === "object"
          ? p.familyHistoryNotes
          : p.familyHistoryWithNotes;

      if (notesSrc && typeof notesSrc === "object") {
        const entries = Object.entries(notesSrc)
          .filter(([, v]) => !isEmptyField(v))
          .map(([k, v]) => {
            const label = familyHistoryItemLabels[k as string] ?? labelOf(String(k));
            return `${label}：${v}`;
          });

        if (entries.length > 0) {
          result.push([key, entries.join("\n")]);
          used.add(key);
        }
      }
      continue;
    }

    addIfNotEmpty(key);
  }

  // 4. 任何其他未列到但有值的欄位（保險用）
  for (const [key, value] of Object.entries(p)) {
    if (!used.has(key) && !isEmptyField(value)) {
      result.push([key, value]);
      used.add(key);
    }
  }

  return result;
});

/* ---------- 查詢 / 清除 ---------- */
const onSearch = () => {
  selectedPatient.value = null;
};

const onReset = () => {
  searchDate.value = "";
  dateValue.value = null;
  searchSession.value = null;
  searchName.value = "";
  searchVisitNumber.value = "";
  selectedPatient.value = null;
};

/* ---------- 載入資料 ---------- */
onMounted(async () => {
  if (patientStore.list.length === 0) {
    await patientStore.fetchForms();
  }
});
</script>
