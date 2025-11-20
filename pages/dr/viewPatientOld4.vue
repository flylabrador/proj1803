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
          <v-alert v-if="patientStore.loading" type="info" variant="tonal" class="mb-4">
            載入資料中，請稍候…
          </v-alert>

          <v-alert v-else-if="patientStore.error" type="error" variant="tonal" class="mb-4">
            {{ patientStore.error }}
          </v-alert>

          <v-alert v-else-if="filteredPatients.length === 0" type="warning" variant="tonal" class="mb-4">
            查無符合條件的資料。
          </v-alert>

          <!-- table -->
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

          <!-- 明細區 -->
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
                    v-for="(value, key) in selectedPatient"
                    :key="key"
                    class="mb-1"
                  >
                    <strong>{{ labelOf(key) }}：</strong>
                    <span>{{ formatValue(value) }}</span>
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

/* -------------------------------
   日期選擇器（可清空）
-------------------------------- */
const dateMenu = ref(false);
const dateValue = ref<Date | null>(null);
const searchDate = ref<string>(""); // 空白 = 不限制日期

// Date → YYYY-MM-DD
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

/* -------------------------------
   其他查詢欄位
-------------------------------- */
const searchSession = ref<string | null>(null);
const searchName = ref<string>("");
const searchVisitNumber = ref<string>("");

const sessionOptions = [
  { title: "早上診", value: "morning" },
  { title: "下午診", value: "afternoon" },
  { title: "夜間診", value: "evening" },
];

/* -------------------------------
   中文欄位名稱對照
-------------------------------- */
const fieldLabels: Record<string, string> = {
  id: "ID",
  name: "姓名",
  gender: "性別",
  age: "年齡",
  heightCm: "身高",
  weightKg: "體重",
  bmi: "BMI",
  visitNumber: "看診號碼",
  visitDate: "看診日期",
  session: "看診時段",
  bpSys: "收縮壓",
  bpDia: "舒張壓",
  pulseRate: "心跳 / 脈搏",
  medicalHistory1: "過去病史 1",
  medicalHistory2: "過去病史 2",
  medicalHistory2Notes: "過去病史備註",
  familyHistory: "家族病史",
  familyHistoryNotes: "家族病史備註",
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
};

const labelOf = (key: string): string => fieldLabels[key] ?? key;

/* -------------------------------
   查詢邏輯
-------------------------------- */
const filteredPatients = computed(() => {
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

/* -------------------------------
   明細
-------------------------------- */
const selectedPatient = ref<PatientForm | null>(null);
const showDetail = (p: PatientForm) => (selectedPatient.value = p);

const sessionLabel = (s: any) => {
  if (s === "morning") return "早上診";
  if (s === "afternoon") return "下午診";
  if (s === "evening") return "夜間診";
  return "—";
};

const formatValue = (v: any) => {
  if (v === null || v === undefined) return "—";
  if (Array.isArray(v)) return v.join(", ");
  if (typeof v === "object") return JSON.stringify(v);
  return String(v);
};

/* -------------------------------
   查詢 / 清除
-------------------------------- */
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

/* -------------------------------
   載入資料
-------------------------------- */
onMounted(async () => {
  if (patientStore.list.length === 0) {
    await patientStore.fetchForms();
  }
});
</script>
