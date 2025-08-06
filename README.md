# Vue通用表格组件

一个功能完整的Vue 3表格组件，基于Element Plus开发，支持增删改查、导出导入等功能。

## 特性

- 🚀 **Vue 3 + Element Plus** - 基于最新的Vue 3组合式API
- 📊 **完整的CRUD操作** - 支持增删改查功能
- 📤 **导出导入** - 支持Excel/CSV文件导出导入
- 🔍 **搜索过滤** - 内置搜索功能
- 📄 **分页支持** - 完整的分页功能
- 🎨 **高度可定制** - 支持自定义列、表单字段和样式
- 📱 **响应式设计** - 适配各种屏幕尺寸
- 🔧 **TypeScript支持** - 完整的类型定义

## 安装

```bash
npm install vue element-plus @element-plus/icons-vue xlsx
```

## 基本使用

```vue
<template>
  <VueDataTable
    :data="tableData"
    :columns="columns"
    :form-fields="formFields"
    :form-rules="formRules"
    @add-submit="handleAdd"
    @edit-submit="handleEdit"
    @delete="handleDelete"
  />
</template>

<script setup>
import VueDataTable from './VueDataTable.vue'

const tableData = ref([
  { id: 1, name: '张三', email: 'zhangsan@example.com' }
])

const columns = [
  { prop: 'id', label: 'ID', width: 80 },
  { prop: 'name', label: '姓名', minWidth: 120 },
  { prop: 'email', label: '邮箱', minWidth: 180 }
]

const formFields = [
  { prop: 'name', label: '姓名', type: 'input', required: true },
  { prop: 'email', label: '邮箱', type: 'input', required: true }
]

const formRules = {
  name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  email: [{ required: true, message: '请输入邮箱', trigger: 'blur' }]
}

const handleAdd = (data) => {
  // 处理新增
}

const handleEdit = (data, index) => {
  // 处理编辑
}

const handleDelete = (row, index) => {
  // 处理删除
}
</script>
```

## Props

### 表格数据
- `data` - 表格数据数组
- `columns` - 列配置数组
- `loading` - 加载状态

### 分页配置
- `showPagination` - 是否显示分页（默认：true）
- `pagination` - 分页配置对象
- `pageSizes` - 每页大小选项

### 功能开关
- `showAdd` - 显示新增按钮（默认：true）
- `showEdit` - 显示编辑按钮（默认：true）
- `showDelete` - 显示删除按钮（默认：true）
- `showBatchDelete` - 显示批量删除（默认：true）
- `showExport` - 显示导出按钮（默认：true）
- `showImport` - 显示导入按钮（默认：true）
- `showSearch` - 显示搜索功能（默认：true）
- `showSelection` - 显示选择列（默认：true）
- `showIndex` - 显示序号列（默认：true）
- `showActions` - 显示操作列（默认：true）

### 表单配置
- `formFields` - 表单字段配置
- `formRules` - 表单验证规则

### API配置
- `apiUrl` - 接口地址
- `importUrl` - 导入接口地址
- `uploadUrl` - 上传接口地址

### 样式配置
- `tableHeight` - 表格高度
- `actionColumnWidth` - 操作列宽度
- `dialogWidth` - 弹窗宽度

## 列配置 (columns)

```javascript
const columns = [
  {
    prop: 'name',        // 字段名
    label: '姓名',       // 列标题
    width: 120,          // 固定宽度
    minWidth: 100,       // 最小宽度
    sortable: true,      // 是否可排序
    fixed: 'left',       // 固定列：left/right
    align: 'center',     // 对齐方式：left/center/right
    type: 'tag',         // 列类型：text/image/tag/date
    slot: 'custom',      // 自定义插槽名
    
    // 标签类型配置
    tagOptions: [
      { value: '启用', label: '启用', type: 'success' },
      { value: '禁用', label: '禁用', type: 'danger' }
    ],
    
    // 日期格式化
    dateFormat: 'YYYY-MM-DD'
  }
]
```

## 表单字段配置 (formFields)

```javascript
const formFields = [
  {
    prop: 'name',              // 字段名
    label: '姓名',             // 标签
    type: 'input',             // 字段类型
    required: true,            // 是否必填
    placeholder: '请输入姓名',  // 占位符
    disabled: false,           // 是否禁用
    defaultValue: '',          // 默认值
    
    // select类型配置
    options: [
      { value: 'option1', label: '选项1' },
      { value: 'option2', label: '选项2' }
    ],
    multiple: false,           // 是否多选
    
    // number类型配置
    min: 0,                    // 最小值
    max: 100,                  // 最大值
    precision: 2,              // 精度
    
    // textarea类型配置
    rows: 3,                   // 行数
    
    // upload类型配置
    uploadUrl: '/api/upload',  // 上传地址
    limit: 1                   // 文件数量限制
  }
]
```

### 支持的表单字段类型

- `input` - 文本输入框
- `number` - 数字输入框
- `select` - 下拉选择器
- `date` - 日期选择器
- `daterange` - 日期范围选择器
- `textarea` - 文本域
- `switch` - 开关
- `upload` - 文件上传

## 事件

### CRUD事件
- `@add` - 点击新增按钮
- `@add-submit` - 提交新增表单
- `@edit` - 点击编辑按钮
- `@edit-submit` - 提交编辑表单
- `@delete` - 点击删除按钮
- `@batch-delete` - 批量删除

### 其他事件
- `@export` - 导出数据
- `@import` - 导入数据
- `@search` - 搜索
- `@refresh` - 刷新
- `@selection-change` - 选择改变
- `@sort-change` - 排序改变
- `@page-change` - 页码改变
- `@size-change` - 每页大小改变

## 插槽

### 列插槽
可以为任意列定义自定义插槽：

```vue
<template #columnName="{ row, column, index }">
  <!-- 自定义内容 -->
</template>
```

### 操作插槽
自定义操作列额外按钮：

```vue
<template #actions="{ row, index }">
  <el-button size="small" @click="handleCustomAction(row)">
    自定义操作
  </el-button>
</template>
```

## 方法

通过ref可以调用组件方法：

```javascript
const tableRef = ref()

// 刷新表格
tableRef.value.refresh()

// 清空选择
tableRef.value.clearSelection()

// 获取选中行
const selection = tableRef.value.getSelectionRows()
```

## 高级功能

### 导出导入

组件内置了Excel/CSV导出导入功能：

- 导出：自动将表格数据导出为Excel文件
- 导入：支持上传Excel/CSV文件并解析数据

### 搜索过滤

内置搜索功能，可以根据关键词过滤表格数据。

### 自定义列类型

支持多种列类型：
- 图片预览
- 标签显示
- 日期格式化
- 自定义插槽

## 样式定制

组件提供了完整的CSS变量，可以轻松定制样式：

```css
.vue-data-table {
  --table-border-color: #ebeef5;
  --table-header-bg: #fafafa;
  --table-hover-bg: #f5f7fa;
}
```

## 示例

查看 `demo.vue` 文件了解完整的使用示例，包括：
- 用户管理表格
- 产品管理表格
- 自定义插槽使用
- 事件处理示例

## 开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建
npm run build
```

## 许可证

MIT License