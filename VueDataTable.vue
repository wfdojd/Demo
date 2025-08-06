<template>
  <div class="vue-data-table">
    <!-- 工具栏 -->
    <div class="table-toolbar">
      <div class="toolbar-left">
        <el-button 
          type="primary" 
          icon="Plus" 
          @click="handleAdd"
          v-if="showAdd"
        >
          新增
        </el-button>
        <el-button 
          type="danger" 
          icon="Delete" 
          @click="handleBatchDelete"
          :disabled="!multipleSelection.length"
          v-if="showBatchDelete"
        >
          批量删除
        </el-button>
        <el-button 
          type="success" 
          icon="Download" 
          @click="handleExport"
          v-if="showExport"
        >
          导出
        </el-button>
        <el-upload
          ref="uploadRef"
          :action="importUrl"
          :headers="uploadHeaders"
          :before-upload="beforeImport"
          :on-success="handleImportSuccess"
          :on-error="handleImportError"
          :show-file-list="false"
          accept=".xlsx,.xls,.csv"
          v-if="showImport"
        >
          <el-button type="warning" icon="Upload">
            导入
          </el-button>
        </el-upload>
      </div>
      
      <!-- 搜索区域 -->
      <div class="toolbar-right" v-if="showSearch">
        <el-input
          v-model="searchKeyword"
          placeholder="请输入搜索关键词"
          clearable
          @input="handleSearch"
          style="width: 250px; margin-right: 10px;"
        >
          <template #prefix>
            <el-icon><Search /></el-icon>
          </template>
        </el-input>
        <el-button 
          type="primary" 
          icon="Refresh" 
          @click="handleRefresh"
        >
          刷新
        </el-button>
      </div>
    </div>

    <!-- 表格 -->
    <el-table
      ref="tableRef"
      :data="tableData"
      :loading="loading"
      @selection-change="handleSelectionChange"
      @sort-change="handleSortChange"
      stripe
      border
      style="width: 100%"
      :height="tableHeight"
    >
      <!-- 选择列 -->
      <el-table-column 
        type="selection" 
        width="50"
        v-if="showSelection"
      />
      
      <!-- 序号列 -->
      <el-table-column 
        type="index" 
        label="序号" 
        width="60"
        v-if="showIndex"
      />
      
      <!-- 动态列 -->
      <el-table-column
        v-for="column in tableColumns"
        :key="column.prop"
        :prop="column.prop"
        :label="column.label"
        :width="column.width"
        :min-width="column.minWidth || 100"
        :sortable="column.sortable"
        :fixed="column.fixed"
        :align="column.align || 'left'"
        :show-overflow-tooltip="column.showOverflowTooltip !== false"
      >
        <template #default="{ row, column: col, $index }">
          <!-- 自定义插槽 -->
          <slot 
            v-if="column.slot" 
            :name="column.slot" 
            :row="row" 
            :column="col" 
            :index="$index"
          />
          <!-- 图片显示 -->
          <el-image
            v-else-if="column.type === 'image'"
            :src="row[column.prop]"
            :preview-src-list="[row[column.prop]]"
            fit="cover"
            style="width: 50px; height: 50px;"
          />
          <!-- 标签显示 -->
          <el-tag
            v-else-if="column.type === 'tag'"
            :type="getTagType(row[column.prop], column.tagOptions)"
          >
            {{ getTagText(row[column.prop], column.tagOptions) }}
          </el-tag>
          <!-- 日期格式化 -->
          <span v-else-if="column.type === 'date'">
            {{ formatDate(row[column.prop], column.dateFormat) }}
          </span>
          <!-- 普通文本 -->
          <span v-else>
            {{ row[column.prop] }}
          </span>
        </template>
      </el-table-column>
      
      <!-- 操作列 -->
      <el-table-column 
        label="操作" 
        :width="actionColumnWidth"
        fixed="right"
        v-if="showActions"
      >
        <template #default="{ row, $index }">
          <el-button
            type="primary"
            size="small"
            icon="Edit"
            @click="handleEdit(row, $index)"
            v-if="showEdit"
          >
            编辑
          </el-button>
          <el-button
            type="danger"
            size="small"
            icon="Delete"
            @click="handleDelete(row, $index)"
            v-if="showDelete"
          >
            删除
          </el-button>
          <!-- 自定义操作按钮插槽 -->
          <slot name="actions" :row="row" :index="$index" />
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <el-pagination
      v-if="showPagination"
      v-model:current-page="pagination.currentPage"
      v-model:page-size="pagination.pageSize"
      :total="pagination.total"
      :page-sizes="pageSizes"
      layout="total, sizes, prev, pager, next, jumper"
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
      style="margin-top: 20px; text-align: right;"
    />

    <!-- 编辑/新增弹窗 -->
    <el-dialog
      v-model="dialogVisible"
      :title="isEdit ? '编辑' : '新增'"
      :width="dialogWidth"
      :close-on-click-modal="false"
    >
      <el-form
        ref="formRef"
        :model="formData"
        :rules="formRules"
        label-width="120px"
      >
        <el-form-item
          v-for="field in formFields"
          :key="field.prop"
          :label="field.label"
          :prop="field.prop"
          :required="field.required"
        >
          <!-- 输入框 -->
          <el-input
            v-if="!field.type || field.type === 'input'"
            v-model="formData[field.prop]"
            :placeholder="field.placeholder || `请输入${field.label}`"
            :disabled="field.disabled"
          />
          <!-- 数字输入框 -->
          <el-input-number
            v-else-if="field.type === 'number'"
            v-model="formData[field.prop]"
            :min="field.min"
            :max="field.max"
            :precision="field.precision"
            style="width: 100%"
          />
          <!-- 选择器 -->
          <el-select
            v-else-if="field.type === 'select'"
            v-model="formData[field.prop]"
            :placeholder="field.placeholder || `请选择${field.label}`"
            style="width: 100%"
            :multiple="field.multiple"
            :disabled="field.disabled"
          >
            <el-option
              v-for="option in field.options"
              :key="option.value"
              :label="option.label"
              :value="option.value"
            />
          </el-select>
          <!-- 日期选择器 -->
          <el-date-picker
            v-else-if="field.type === 'date'"
            v-model="formData[field.prop]"
            type="date"
            :placeholder="field.placeholder || `请选择${field.label}`"
            style="width: 100%"
            :disabled="field.disabled"
          />
          <!-- 时间范围选择器 -->
          <el-date-picker
            v-else-if="field.type === 'daterange'"
            v-model="formData[field.prop]"
            type="daterange"
            range-separator="至"
            start-placeholder="开始日期"
            end-placeholder="结束日期"
            style="width: 100%"
            :disabled="field.disabled"
          />
          <!-- 文本域 -->
          <el-input
            v-else-if="field.type === 'textarea'"
            v-model="formData[field.prop]"
            type="textarea"
            :rows="field.rows || 3"
            :placeholder="field.placeholder || `请输入${field.label}`"
            :disabled="field.disabled"
          />
          <!-- 开关 -->
          <el-switch
            v-else-if="field.type === 'switch'"
            v-model="formData[field.prop]"
            :disabled="field.disabled"
          />
          <!-- 文件上传 -->
          <el-upload
            v-else-if="field.type === 'upload'"
            :action="field.uploadUrl || uploadUrl"
            :headers="uploadHeaders"
            :on-success="(response) => handleUploadSuccess(response, field.prop)"
            :before-upload="beforeUpload"
            :file-list="getFileList(field.prop)"
            list-type="picture-card"
            :limit="field.limit || 1"
          >
            <el-icon><Plus /></el-icon>
          </el-upload>
        </el-form-item>
      </el-form>
      
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogVisible = false">取消</el-button>
          <el-button type="primary" @click="handleSubmit" :loading="submitLoading">
            确定
          </el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted, nextTick } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { Plus, Edit, Delete, Search, Download, Upload, Refresh } from '@element-plus/icons-vue'
import * as XLSX from 'xlsx'

// Props定义
const props = defineProps({
  // 表格数据相关
  data: {
    type: Array,
    default: () => []
  },
  columns: {
    type: Array,
    required: true
  },
  loading: {
    type: Boolean,
    default: false
  },
  
  // 分页相关
  showPagination: {
    type: Boolean,
    default: true
  },
  pagination: {
    type: Object,
    default: () => ({
      currentPage: 1,
      pageSize: 10,
      total: 0
    })
  },
  pageSizes: {
    type: Array,
    default: () => [10, 20, 50, 100]
  },
  
  // 功能开关
  showAdd: {
    type: Boolean,
    default: true
  },
  showEdit: {
    type: Boolean,
    default: true
  },
  showDelete: {
    type: Boolean,
    default: true
  },
  showBatchDelete: {
    type: Boolean,
    default: true
  },
  showExport: {
    type: Boolean,
    default: true
  },
  showImport: {
    type: Boolean,
    default: true
  },
  showSearch: {
    type: Boolean,
    default: true
  },
  showSelection: {
    type: Boolean,
    default: true
  },
  showIndex: {
    type: Boolean,
    default: true
  },
  showActions: {
    type: Boolean,
    default: true
  },
  
  // 表单相关
  formFields: {
    type: Array,
    default: () => []
  },
  formRules: {
    type: Object,
    default: () => ({})
  },
  
  // API相关
  apiUrl: {
    type: String,
    default: ''
  },
  importUrl: {
    type: String,
    default: ''
  },
  uploadUrl: {
    type: String,
    default: ''
  },
  
  // 样式相关
  tableHeight: {
    type: [String, Number],
    default: 'auto'
  },
  actionColumnWidth: {
    type: [String, Number],
    default: 150
  },
  dialogWidth: {
    type: String,
    default: '600px'
  }
})

// Emits定义
const emit = defineEmits([
  'add',
  'edit', 
  'delete',
  'batch-delete',
  'export',
  'import',
  'search',
  'refresh',
  'selection-change',
  'sort-change',
  'page-change',
  'size-change'
])

// 响应式数据
const tableRef = ref()
const formRef = ref()
const uploadRef = ref()

const tableData = ref([])
const tableColumns = computed(() => props.columns)
const multipleSelection = ref([])
const searchKeyword = ref('')
const dialogVisible = ref(false)
const isEdit = ref(false)
const editIndex = ref(-1)
const formData = ref({})
const submitLoading = ref(false)
const uploadHeaders = ref({
  'Authorization': `Bearer ${localStorage.getItem('token') || ''}`
})

// 初始化表单数据
const initFormData = () => {
  const data = {}
  props.formFields.forEach(field => {
    data[field.prop] = field.defaultValue || null
  })
  return data
}

// 处理选择改变
const handleSelectionChange = (selection) => {
  multipleSelection.value = selection
  emit('selection-change', selection)
}

// 处理排序改变
const handleSortChange = (sortInfo) => {
  emit('sort-change', sortInfo)
}

// 处理搜索
const handleSearch = () => {
  emit('search', searchKeyword.value)
}

// 处理刷新
const handleRefresh = () => {
  searchKeyword.value = ''
  emit('refresh')
}

// 处理新增
const handleAdd = () => {
  isEdit.value = false
  formData.value = initFormData()
  dialogVisible.value = true
  emit('add')
}

// 处理编辑
const handleEdit = (row, index) => {
  isEdit.value = true
  editIndex.value = index
  formData.value = { ...row }
  dialogVisible.value = true
  emit('edit', row, index)
}

// 处理删除
const handleDelete = (row, index) => {
  ElMessageBox.confirm(
    '确定要删除这条记录吗？',
    '提示',
    {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning',
    }
  ).then(() => {
    emit('delete', row, index)
    ElMessage.success('删除成功')
  }).catch(() => {
    ElMessage.info('已取消删除')
  })
}

// 处理批量删除
const handleBatchDelete = () => {
  if (!multipleSelection.value.length) {
    ElMessage.warning('请选择要删除的数据')
    return
  }
  
  ElMessageBox.confirm(
    `确定要删除选中的 ${multipleSelection.value.length} 条记录吗？`,
    '提示',
    {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning',
    }
  ).then(() => {
    emit('batch-delete', multipleSelection.value)
    ElMessage.success('批量删除成功')
  }).catch(() => {
    ElMessage.info('已取消删除')
  })
}

// 处理导出
const handleExport = () => {
  const exportData = tableData.value.map(row => {
    const item = {}
    props.columns.forEach(col => {
      if (col.prop && col.label) {
        item[col.label] = row[col.prop]
      }
    })
    return item
  })
  
  const worksheet = XLSX.utils.json_to_sheet(exportData)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, 'Sheet1')
  
  const fileName = `export_${new Date().getTime()}.xlsx`
  XLSX.writeFile(workbook, fileName)
  
  emit('export', exportData)
  ElMessage.success('导出成功')
}

// 导入前处理
const beforeImport = (file) => {
  const isExcel = file.type === 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' ||
                  file.type === 'application/vnd.ms-excel'
  const isCSV = file.type === 'text/csv'
  
  if (!isExcel && !isCSV) {
    ElMessage.error('只能上传 Excel 或 CSV 文件!')
    return false
  }
  
  const isLt10M = file.size / 1024 / 1024 < 10
  if (!isLt10M) {
    ElMessage.error('文件大小不能超过 10MB!')
    return false
  }
  
  // 客户端解析文件
  const reader = new FileReader()
  reader.onload = (e) => {
    const data = new Uint8Array(e.target.result)
    const workbook = XLSX.read(data, { type: 'array' })
    const firstSheetName = workbook.SheetNames[0]
    const worksheet = workbook.Sheets[firstSheetName]
    const jsonData = XLSX.utils.sheet_to_json(worksheet)
    
    handleImportSuccess(jsonData)
  }
  reader.readAsArrayBuffer(file)
  
  return false // 阻止自动上传
}

// 导入成功处理
const handleImportSuccess = (data) => {
  emit('import', data)
  ElMessage.success('导入成功')
}

// 导入失败处理
const handleImportError = (error) => {
  console.error('导入失败:', error)
  ElMessage.error('导入失败，请检查文件格式')
}

// 处理表单提交
const handleSubmit = async () => {
  if (!formRef.value) return
  
  try {
    await formRef.value.validate()
    submitLoading.value = true
    
    if (isEdit.value) {
      emit('edit-submit', formData.value, editIndex.value)
    } else {
      emit('add-submit', formData.value)
    }
    
    dialogVisible.value = false
    ElMessage.success(isEdit.value ? '编辑成功' : '新增成功')
  } catch (error) {
    console.error('表单验证失败:', error)
  } finally {
    submitLoading.value = false
  }
}

// 处理分页大小改变
const handleSizeChange = (size) => {
  emit('size-change', size)
}

// 处理当前页改变
const handleCurrentChange = (page) => {
  emit('page-change', page)
}

// 文件上传成功处理
const handleUploadSuccess = (response, prop) => {
  if (response.code === 200) {
    formData.value[prop] = response.data.url
    ElMessage.success('上传成功')
  } else {
    ElMessage.error('上传失败')
  }
}

// 上传前处理
const beforeUpload = (file) => {
  const isImage = file.type.startsWith('image/')
  const isLt2M = file.size / 1024 / 1024 < 2
  
  if (!isImage) {
    ElMessage.error('只能上传图片文件!')
    return false
  }
  if (!isLt2M) {
    ElMessage.error('图片大小不能超过 2MB!')
    return false
  }
  return true
}

// 获取文件列表
const getFileList = (prop) => {
  const url = formData.value[prop]
  return url ? [{ name: 'image', url }] : []
}

// 标签类型处理
const getTagType = (value, options) => {
  const option = options?.find(opt => opt.value === value)
  return option?.type || 'info'
}

const getTagText = (value, options) => {
  const option = options?.find(opt => opt.value === value)
  return option?.label || value
}

// 日期格式化
const formatDate = (date, format = 'YYYY-MM-DD') => {
  if (!date) return ''
  const d = new Date(date)
  return d.toLocaleDateString()
}

// 监听数据变化
watch(() => props.data, (newData) => {
  tableData.value = newData
}, { immediate: true })

// 组件挂载
onMounted(() => {
  tableData.value = props.data
})

// 暴露方法
defineExpose({
  refresh: handleRefresh,
  clearSelection: () => tableRef.value?.clearSelection(),
  getSelectionRows: () => multipleSelection.value
})
</script>

<style scoped>
.vue-data-table {
  width: 100%;
}

.table-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding: 16px;
  background: #f5f5f5;
  border-radius: 4px;
}

.toolbar-left {
  display: flex;
  gap: 8px;
}

.toolbar-right {
  display: flex;
  align-items: center;
  gap: 8px;
}

.el-table {
  border-radius: 4px;
  overflow: hidden;
}

.dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

:deep(.el-table__header) {
  background-color: #fafafa;
}

:deep(.el-table__row:hover) {
  background-color: #f5f7fa;
}

:deep(.el-pagination) {
  justify-content: flex-end;
}
</style>