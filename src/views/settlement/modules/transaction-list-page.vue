<script setup lang="ts">
import { computed, reactive, ref, watch } from 'vue';
import type { DataTableRowKey, SelectOption } from 'naive-ui';
import { useRouter } from 'vue-router';
import { useI18n } from 'vue-i18n';
import { useNaivePaginatedTable } from '@/hooks/common/table';
import { sjcTransform } from '@/utils/maintain/transform';
import type { SettlementTransactionQueryParams, SettlementTransactionRecord } from '@/service/api/business/settlement';
import {
  exportPayableTransactions,
  exportReceivableTransactions,
  queryPayableTransactions,
  queryReceivableTransactions
} from '@/service/api/business/settlement';
import {
  mapWriteOffBankRow,
  matchTransactionsQueryOrgAddress,
  matchTransactionsGetWriteOffBank,
  orgAddressRowLabel,
  parseOrgAddressQueryResponse,
  type WriteOffBankRow
} from '@/service/api/business/match-transactions';
import { downloadBlob } from '@/utils/download';
import { getExportColumns } from '@/utils/export-columns';
import { getSettlementTransactionColumns, type SettlementTransactionActionKey } from './transaction-columns';

type TransactionPageType = 'receivable' | 'payable';

interface Props {
  type: TransactionPageType;
}

interface TransactionFilterState {
  field1: {
    key: string;
    start: string;
    end: string;
  };
  field2: {
    key: string;
    value: string;
  };
  ledger: string;
  tranType: string;
  branch: string;
  department: string;
  canceled: string;
  settleCompany: string;
  currency: string;
  writeOffBank: string;
  writeOffUser: string;
}

const props = defineProps<Props>();

const { t } = useI18n();
const router = useRouter();

const showMoreFilters = ref(true);
const checkedRowKeys = ref<DataTableRowKey[]>([]);
const exportLoading = ref(false);
const companyOptions = ref<Array<{ label: string; value: string }>>([]);
const companyLoading = ref(false);
const bankOptions = ref<Array<{ label: string; value: string; data: WriteOffBankRow }>>([]);
const bankLoading = ref(false);
/** 勾选行的完整数据：Naive 在远程分页下只对内存中的节点解析得到 row，翻页时用当前页 rows 补全 */
const selectedRowsByPk = ref(new Map<string, SettlementTransactionRecord>());

function formatDate(date: Date) {
  const year = date.getFullYear();
  const month = `${date.getMonth() + 1}`.padStart(2, '0');
  const day = `${date.getDate()}`.padStart(2, '0');

  return `${year}-${month}-${day}`;
}

const today = new Date();
const defaultEnd = formatDate(today);
const defaultStart = formatDate(new Date('2026-01-01'));

function createDefaultFilters(): TransactionFilterState {
  return {
    field1: {
      key: 'ah_invoicedate',
      start: defaultStart,
      end: defaultEnd
    },
    field2: {
      key: 'creditor_debtor',
      value: ''
    },
    ledger: '',
    tranType: '',
    branch: '',
    department: '',
    canceled: '',
    settleCompany: '',
    currency: '',
    writeOffBank: '',
    writeOffUser: ''
  };
}

const filters = reactive<TransactionFilterState>(createDefaultFilters());

async function handleSearchCompany(query: string) {
  companyLoading.value = true;
  try {
    const res: any = await matchTransactionsQueryOrgAddress({ Query: query ?? '', IncludeAll: true });
    const uniqueCompanies = new Map<string, { label: string; value: string }>();
    for (const item of parseOrgAddressQueryResponse(res)) {
      const name = String(item.oH_FullName ?? '').trim();
      if (!name) continue;
      const key = name.toLocaleLowerCase();
      if (!uniqueCompanies.has(key)) {
        uniqueCompanies.set(key, { label: orgAddressRowLabel(item), value: name });
      }
    }
    companyOptions.value = [...uniqueCompanies.values()];
  } catch {
    companyOptions.value = [];
  } finally {
    companyLoading.value = false;
  }
}

function onCompanyMenuShow(show: boolean) {
  if (show && companyOptions.value.length === 0) void handleSearchCompany('');
}

async function loadWriteOffBanks() {
  bankLoading.value = true;
  try {
    const res: any = await matchTransactionsGetWriteOffBank({ settleCompanyName: '' });
    const list: WriteOffBankRow[] = Array.isArray(res?.data) ? res.data : [];
    const uniqueBanks = new Map<string, { label: string; value: string; data: WriteOffBankRow }>();
    for (const item of list) {
      const row = mapWriteOffBankRow(item);
      const bankName = row?.ab_bankname.trim() ?? '';
      if (!row || !bankName) continue;
      const key = bankName.toLocaleLowerCase();
      if (!uniqueBanks.has(key)) {
        uniqueBanks.set(key, { label: bankName, value: bankName, data: row });
      }
    }
    bankOptions.value = [...uniqueBanks.values()];
  } catch {
    bankOptions.value = [];
  } finally {
    bankLoading.value = false;
  }
}

function onBankMenuShow(show: boolean) {
  if (show && bankOptions.value.length === 0) void loadWriteOffBanks();
}

const title = computed(() =>
  t(props.type === 'receivable' ? 'route.settlement_receivable-transactions' : 'route.settlement_payable-transactions')
);

const field1Options = computed<SelectOption[]>(() => [
  {
    label: t('page.settlement.transactions.invoiceDate'),
    value: 'ah_invoicedate'
  },
  {
    label: t('page.settlement.matchTransactions.taxInvoiceDate'),
    value: 'taxInvoiceDate'
  }
]);

const field2Options = computed<SelectOption[]>(() => [
  {
    label: t('page.settlement.transactions.creditorDebtor'),
    value: 'creditor_debtor'
  },
  {
    label: t('page.settlement.transactions.creditorDebtorFullName'),
    value: 'creditor_debtor_full_name'
  },
  {
    label: t('page.settlement.transactions.jobNumber'),
    value: 'job_number'
  },
  {
    label: t('page.settlement.transactions.transactionNum'),
    value: 'transaction_num'
  },
  {
    label: t('page.settlement.transactions.jobInvoiceNumber'),
    value: 'job_invoice_number'
  }
]);

const canceledOptions = computed<SelectOption[]>(() => [
  {
    label: t('common.yesOrNo.yes'),
    value: 'Y'
  },
  {
    label: t('common.yesOrNo.no'),
    value: 'N'
  }
]);

const queryFn = props.type === 'receivable' ? queryReceivableTransactions : queryPayableTransactions;

// --- Pagination refs synced with useNaivePaginatedTable ---
const pageRef = ref(1);
const pageSizeRef = ref(20);

function buildParams(override?: Partial<SettlementTransactionQueryParams>): SettlementTransactionQueryParams {
  return {
    skipCount: (pageRef.value - 1) * pageSizeRef.value,
    maxResultCount: pageSizeRef.value,
    dateStart: filters.field1.start || undefined,
    dateEnd: filters.field1.end || undefined,
    dateField: filters.field1.key,
    keywordField: filters.field2.key,
    keywordValue: filters.field2.value,
    ledger: filters.ledger,
    tranType: filters.tranType,
    branch: filters.branch,
    department: filters.department,
    canceled: filters.canceled,
    settleCompany: filters.settleCompany,
    currency: filters.currency,
    writeOffBank: filters.writeOffBank,
    writeOffUser: filters.writeOffUser,
    ...override
  };
}

// --- Table hook ---
const {
  data: rows,
  loading,
  columns,
  pagination,
  getDataByPage
} = useNaivePaginatedTable<any, SettlementTransactionRecord>({
  api: async () => {
    return queryFn(buildParams());
  },
  columns: () =>
    getSettlementTransactionColumns((key, row) => {
      handleRowAction(key, row);
    }, props.type) as any,
  transform: response =>
    sjcTransform(response, {
      page: pageRef.value,
      pageSize: pageSizeRef.value
    }),
  paginationProps: {
    pageSize: 20,
    pageSizes: [10, 20, 50, 100, 200]
  },
  onPaginationParamsChange: params => {
    pageRef.value = params.page ?? 1;
    pageSizeRef.value = params.pageSize ?? 20;
  }
});

/**
 * Naive UI：`@update:checked-row-keys` 第二个参数为与 keys 同序的完整行数据（见 naive-ui use-check doUpdateCheckedRowKeys）。
 * 远程分页时仅当前页及 tree 内节点能解析出 row，其余下标可能为空，需配合 watch(rows) 补缓存。
 */
function handleCheckedRowKeysUpdate(keys: DataTableRowKey[], rowsPayload?: object[]) {
  checkedRowKeys.value = keys;
  const keySet = new Set(keys.map(k => String(k)));
  const map = selectedRowsByPk.value;
  for (const pk of map.keys()) {
    if (!keySet.has(pk)) {
      map.delete(pk);
    }
  }
  if (rowsPayload?.length) {
    keys.forEach((key, i) => {
      const row = rowsPayload[i] as SettlementTransactionRecord | undefined;
      if (row != null && typeof row === 'object') {
        map.set(String(key), row);
      }
    });
  }
}

watch(rows, newRows => {
  const keySet = new Set(checkedRowKeys.value.map(k => String(k)));
  const map = selectedRowsByPk.value;
  for (const row of newRows) {
    const id = String(row.pk);
    if (keySet.has(id)) {
      map.set(id, row);
    }
  }
});

function handleSearch() {
  getDataByPage(1);
}

function handleReset() {
  Object.assign(filters, createDefaultFilters());
  checkedRowKeys.value = [];
  selectedRowsByPk.value = new Map();
  getDataByPage(1);
}

function toggleMoreFilters() {
  showMoreFilters.value = !showMoreFilters.value;
}

async function handleExportSelected() {
  if (exportLoading.value) return;

  exportLoading.value = true;
  try {
    const exportFn = props.type === 'receivable' ? exportReceivableTransactions : exportPayableTransactions;
    const blob = await exportFn({
      ...buildParams({ skipCount: 0, maxResultCount: 0 }),
      selectedPks: [...selectedRowsByPk.value.keys()],
      columns: getExportColumns(columns.value),
      exportTitle: title.value,
      companyNameLabel: t('common.exportMeta.companyName'),
      reportPeriodLabel: t('common.exportMeta.reportGeneratedPeriod')
    });
    downloadBlob(blob, props.type === 'receivable' ? 'receivable_transactions.xlsx' : 'payable_transactions.xlsx');
    window.$message?.success(t('page.settlement.transactions.exportSuccess'));
  } catch {
    window.$message?.error(t('page.settlement.transactions.exportFailed'));
  } finally {
    exportLoading.value = false;
  }
}

function handleCreate() {
  if (props.type === 'receivable') {
    router.push({ name: 'settlement_receivable-transactions-create' });
  } else {
    router.push({ name: 'settlement_payable-transactions-create' });
  }
}

async function handleRowAction(key: SettlementTransactionActionKey, row: SettlementTransactionRecord) {
  if (key === 'export') {
    if (exportLoading.value) return;

    exportLoading.value = true;
    try {
      const exportFn = props.type === 'receivable' ? exportReceivableTransactions : exportPayableTransactions;
      const blob = await exportFn({
        ...buildParams({ skipCount: 0, maxResultCount: 0 }),
        keywordField: 'transaction_num',
        keywordValue: row.transaction_num || row.id,
        columns: getExportColumns(columns.value),
        exportTitle: title.value,
        companyNameLabel: t('common.exportMeta.companyName'),
        reportPeriodLabel: t('common.exportMeta.reportGeneratedPeriod')
      });
      downloadBlob(
        blob,
        `${props.type === 'receivable' ? 'receivable_transactions' : 'payable_transactions'}_${row.transaction_num || row.id}.xlsx`
      );
      window.$message?.success(
        t('page.settlement.transactions.exportRowSuccess', {
          no: row.transaction_num
        })
      );
    } catch {
      window.$message?.error(t('page.settlement.transactions.exportFailed'));
    } finally {
      exportLoading.value = false;
    }
    return;
  }

  if (key === 'print') {
    window.$message?.info(
      t('page.settlement.transactions.printDeveloping', {
        no: row.transaction_num
      })
    );
    return;
  }

  router.push({
    name: 'settlement_writeoff-edit',
    query: {
      pk: row.pk,
      no: row.transaction_num || '',
      jobNumber: row.job_number || '',
      type: props.type
    }
  });
}

function isInteractiveTarget(target: EventTarget | null) {
  return (
    target instanceof HTMLElement &&
    Boolean(target.closest('button, a, input, textarea, [role="button"], .n-checkbox, .n-base-selection'))
  );
}

function getRowProps(row: SettlementTransactionRecord) {
  return {
    style: 'cursor: pointer;',
    onDblclick: (event: MouseEvent) => {
      if (isInteractiveTarget(event.target)) {
        return;
      }

      handleRowAction('edit', row);
    }
  };
}
</script>

<template>
  <div class="h-full flex-col-stretch gap-16px overflow-hidden">
    <NCard :title="title" :bordered="false" class="flex-shrink-0">
      <NGrid :cols="24" :x-gap="12" :y-gap="12">
        <NGi :span="8">
          <div class="flex items-center gap-8px">
            <NSelect v-model:value="filters.field1.key" :options="field1Options" class="w-150px shrink-0" />
            <NDatePicker
              v-model:formatted-value="filters.field1.start"
              type="date"
              value-format="yyyy-MM-dd"
              clearable
              class="min-w-0 flex-1"
            />
            <span class="text-14px text-#999">-</span>
            <NDatePicker
              v-model:formatted-value="filters.field1.end"
              type="date"
              value-format="yyyy-MM-dd"
              clearable
              class="min-w-0 flex-1"
            />
          </div>
        </NGi>

        <NGi :span="10">
          <div class="flex items-center gap-8px">
            <NSelect v-model:value="filters.field2.key" :options="field2Options" class="w-180px shrink-0" />
            <NInput
              v-model:value="filters.field2.value"
              :placeholder="t('page.settlement.transactions.keywordPlaceholder')"
              clearable
              class="min-w-0 flex-1"
              @keyup.enter="handleSearch"
            />
          </div>
        </NGi>

        <NGi :span="6">
          <NSpace justify="end" class="w-full">
            <NButton type="primary" :loading="loading" @click="handleSearch">
              {{ t('common.search') }}
            </NButton>
            <NButton @click="handleReset">
              {{ t('common.reset') }}
            </NButton>
            <NButton quaternary @click="toggleMoreFilters">
              {{
                t(
                  showMoreFilters
                    ? 'page.settlement.transactions.hideMoreFilters'
                    : 'page.settlement.transactions.moreFilters'
                )
              }}
            </NButton>
          </NSpace>
        </NGi>

        <NGi v-if="showMoreFilters" :span="4">
          <NInput v-model:value="filters.ledger" :placeholder="t('page.settlement.transactions.ledger')" clearable />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NInput v-model:value="filters.tranType" :placeholder="t('page.settlement.transactions.type')" clearable />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NInput v-model:value="filters.branch" :placeholder="t('page.settlement.transactions.branch')" clearable />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NInput
            v-model:value="filters.department"
            :placeholder="t('page.settlement.transactions.department')"
            clearable
          />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NSelect
            :value="filters.canceled || null"
            :options="canceledOptions"
            clearable
            :placeholder="t('page.settlement.transactions.canceledFilter')"
            @update:value="value => (filters.canceled = value ?? '')"
          />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NSelect
            :value="filters.settleCompany || null"
            :options="companyOptions"
            :loading="companyLoading"
            filterable
            remote
            clearable
            :placeholder="t('page.settlement.transactions.settleCompany')"
            @search="handleSearchCompany"
            @update:show="onCompanyMenuShow"
            @update:value="value => (filters.settleCompany = value ?? '')"
          />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NInput
            v-model:value="filters.currency"
            :placeholder="t('page.settlement.transactions.currency')"
            clearable
          />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NSelect
            :value="filters.writeOffBank || null"
            :options="bankOptions"
            :loading="bankLoading"
            filterable
            clearable
            :placeholder="t('page.settlement.transactions.writeOffBank')"
            @update:show="onBankMenuShow"
            @update:value="value => (filters.writeOffBank = value ?? '')"
          />
        </NGi>
        <NGi v-if="showMoreFilters" :span="4">
          <NInput
            v-model:value="filters.writeOffUser"
            :placeholder="t('page.settlement.transactions.writeOffUser')"
            clearable
          />
        </NGi>
      </NGrid>
    </NCard>

    <NCard :bordered="false" class="h-full flex-1-hidden" content-class="h-full flex flex-col overflow-hidden">
      <NSpace class="mb-12px flex-shrink-0" justify="space-between">
        <NSpace>
          <NButton v-if="false" type="primary" @click="handleCreate">
            {{ t('common.add') }}
          </NButton>
          <NButton :loading="exportLoading" @click="handleExportSelected">
            {{ t('page.settlement.transactions.export') }}
          </NButton>
        </NSpace>
      </NSpace>
      <div class="min-h-0 flex-1 overflow-hidden">
        <NDataTable
          class="h-full"
          flex-height
          :checked-row-keys="checkedRowKeys"
          :columns="columns as any"
          :data="rows"
          :loading="loading || exportLoading"
          :pagination="pagination"
          :row-key="row => row.pk"
          :row-props="getRowProps"
          :scroll-x="2520"
          remote
          striped
          @update:checked-row-keys="handleCheckedRowKeysUpdate"
        />
      </div>
    </NCard>
  </div>
</template>
