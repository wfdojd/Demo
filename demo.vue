<template>
  <div class="demo-container">
    <h1>Vue通用表格组件示例</h1>
    
    <!-- 用户管理表格 -->
    <div class="demo-section">
      <h2>用户管理示例</h2>
      <VueDataTable
        :data="userData"
        :columns="userColumns"
        :form-fields="userFormFields"
        :form-rules="userFormRules"
        :loading="loading"
        :pagination="pagination"
        @add-submit="handleUserAdd"
        @edit-submit="handleUserEdit"
        @delete="handleUserDelete"
        @batch-delete="handleUserBatchDelete"
        @export="handleUserExport"
        @import="handleUserImport"
        @search="handleUserSearch"
        @refresh="handleUserRefresh"
        @page-change="handlePageChange"
        @size-change="handleSizeChange"
      >
        <!-- 自定义状态列插槽 -->
        <template #status="{ row }">
          <el-switch
            v-model="row.status"
            :active-value="1"
            :inactive-value="0"
            @change="handleStatusChange(row)"
          />
        </template>
        
        <!-- 自定义操作列插槽 -->
        <template #actions="{ row }">
          <el-button
            size="small"
            type="warning"
            @click="handleUserDetail(row)"
          >
            详情
          </el-button>
        </template>
      </VueDataTable>
    </div>

    <!-- 产品管理表格 -->
    <div class="demo-section">
      <h2>产品管理示例</h2>
      <VueDataTable
        :data="productData"
        :columns="productColumns"
        :form-fields="productFormFields"
        :form-rules="productFormRules"
        :loading="productLoading"
        :pagination="productPagination"
        :show-selection="false"
        :show-batch-delete="false"
        @add-submit="handleProductAdd"
        @edit-submit="handleProductEdit"
        @delete="handleProductDelete"
        @export="handleProductExport"
        @import="handleProductImport"
        @search="handleProductSearch"
        @refresh="handleProductRefresh"
        @page-change="handleProductPageChange"
        @size-change="handleProductSizeChange"
      >
        <!-- 自定义价格列插槽 -->
        <template #price="{ row }">
          <span style="color: #f56c6c; font-weight: bold;">
            ¥{{ row.price.toFixed(2) }}
          </span>
        </template>
        
        <!-- 自定义图片列插槽 -->
        <template #image="{ row }">
          <el-image
            :src="row.image"
            :preview-src-list="[row.image]"
            fit="cover"
            style="width: 60px; height: 60px; border-radius: 4px;"
          />
        </template>
      </VueDataTable>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { ElMessage } from 'element-plus'
import VueDataTable from './VueDataTable.vue'

// 用户管理相关数据
const loading = ref(false)
const userData = ref([
  {
    id: 1,
    name: '张三',
    email: 'zhangsan@example.com',
    phone: '13888888888',
    role: '管理员',
    status: 1,
    createdAt: '2023-01-01',
    avatar: 'https://via.placeholder.com/50'
  },
  {
    id: 2,
    name: '李四',
    email: 'lisi@example.com',
    phone: '13777777777',
    role: '普通用户',
    status: 0,
    createdAt: '2023-01-02',
    avatar: 'https://via.placeholder.com/50'
  },
  {
    id: 3,
    name: '王五',
    email: 'wangwu@example.com',
    phone: '13666666666',
    role: '编辑',
    status: 1,
    createdAt: '2023-01-03',
    avatar: 'https://via.placeholder.com/50'
  }
])

const userColumns = [
  {
    prop: 'id',
    label: 'ID',
    width: 80,
    sortable: true
  },
  {
    prop: 'avatar',
    label: '头像',
    width: 80,
    type: 'image'
  },
  {
    prop: 'name',
    label: '姓名',
    minWidth: 120
  },
  {
    prop: 'email',
    label: '邮箱',
    minWidth: 180
  },
  {
    prop: 'phone',
    label: '电话',
    width: 140
  },
  {
    prop: 'role',
    label: '角色',
    width: 100,
    type: 'tag',
    tagOptions: [
      { value: '管理员', label: '管理员', type: 'danger' },
      { value: '编辑', label: '编辑', type: 'warning' },
      { value: '普通用户', label: '普通用户', type: 'info' }
    ]
  },
  {
    prop: 'status',
    label: '状态',
    width: 100,
    slot: 'status'
  },
  {
    prop: 'createdAt',
    label: '创建时间',
    width: 140,
    type: 'date'
  }
]

const userFormFields = [
  {
    prop: 'name',
    label: '姓名',
    type: 'input',
    required: true,
    placeholder: '请输入用户姓名'
  },
  {
    prop: 'email',
    label: '邮箱',
    type: 'input',
    required: true,
    placeholder: '请输入邮箱地址'
  },
  {
    prop: 'phone',
    label: '电话',
    type: 'input',
    required: true,
    placeholder: '请输入手机号码'
  },
  {
    prop: 'role',
    label: '角色',
    type: 'select',
    required: true,
    options: [
      { value: '管理员', label: '管理员' },
      { value: '编辑', label: '编辑' },
      { value: '普通用户', label: '普通用户' }
    ]
  },
  {
    prop: 'status',
    label: '状态',
    type: 'switch',
    defaultValue: 1
  },
  {
    prop: 'avatar',
    label: '头像',
    type: 'upload',
    limit: 1
  }
]

const userFormRules = {
  name: [
    { required: true, message: '请输入用户姓名', trigger: 'blur' },
    { min: 2, max: 20, message: '长度在 2 到 20 个字符', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱地址', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱地址', trigger: 'blur' }
  ],
  phone: [
    { required: true, message: '请输入手机号码', trigger: 'blur' },
    { pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号码', trigger: 'blur' }
  ],
  role: [
    { required: true, message: '请选择用户角色', trigger: 'change' }
  ]
}

const pagination = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 100
})

// 产品管理相关数据
const productLoading = ref(false)
const productData = ref([
  {
    id: 1,
    name: 'iPhone 15 Pro',
    price: 7999,
    category: '手机',
    stock: 100,
    status: '上架',
    image: 'https://via.placeholder.com/60',
    createdAt: '2023-09-01'
  },
  {
    id: 2,
    name: 'MacBook Pro',
    price: 14999,
    category: '电脑',
    stock: 50,
    status: '下架',
    image: 'https://via.placeholder.com/60',
    createdAt: '2023-09-02'
  },
  {
    id: 3,
    name: 'AirPods Pro',
    price: 1999,
    category: '配件',
    stock: 200,
    status: '上架',
    image: 'https://via.placeholder.com/60',
    createdAt: '2023-09-03'
  }
])

const productColumns = [
  {
    prop: 'id',
    label: 'ID',
    width: 80,
    sortable: true
  },
  {
    prop: 'image',
    label: '图片',
    width: 100,
    slot: 'image'
  },
  {
    prop: 'name',
    label: '产品名称',
    minWidth: 150
  },
  {
    prop: 'price',
    label: '价格',
    width: 120,
    slot: 'price',
    sortable: true
  },
  {
    prop: 'category',
    label: '分类',
    width: 100
  },
  {
    prop: 'stock',
    label: '库存',
    width: 100,
    sortable: true
  },
  {
    prop: 'status',
    label: '状态',
    width: 100,
    type: 'tag',
    tagOptions: [
      { value: '上架', label: '上架', type: 'success' },
      { value: '下架', label: '下架', type: 'danger' }
    ]
  },
  {
    prop: 'createdAt',
    label: '创建时间',
    width: 140,
    type: 'date'
  }
]

const productFormFields = [
  {
    prop: 'name',
    label: '产品名称',
    type: 'input',
    required: true
  },
  {
    prop: 'price',
    label: '价格',
    type: 'number',
    required: true,
    min: 0,
    precision: 2
  },
  {
    prop: 'category',
    label: '分类',
    type: 'select',
    required: true,
    options: [
      { value: '手机', label: '手机' },
      { value: '电脑', label: '电脑' },
      { value: '配件', label: '配件' }
    ]
  },
  {
    prop: 'stock',
    label: '库存',
    type: 'number',
    required: true,
    min: 0
  },
  {
    prop: 'status',
    label: '状态',
    type: 'select',
    required: true,
    options: [
      { value: '上架', label: '上架' },
      { value: '下架', label: '下架' }
    ]
  },
  {
    prop: 'image',
    label: '产品图片',
    type: 'upload',
    limit: 1
  },
  {
    prop: 'description',
    label: '产品描述',
    type: 'textarea',
    rows: 4
  }
]

const productFormRules = {
  name: [
    { required: true, message: '请输入产品名称', trigger: 'blur' }
  ],
  price: [
    { required: true, message: '请输入产品价格', trigger: 'blur' }
  ],
  category: [
    { required: true, message: '请选择产品分类', trigger: 'change' }
  ],
  stock: [
    { required: true, message: '请输入库存数量', trigger: 'blur' }
  ],
  status: [
    { required: true, message: '请选择产品状态', trigger: 'change' }
  ]
}

const productPagination = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 50
})

// 用户管理事件处理
const handleUserAdd = (data) => {
  console.log('新增用户:', data)
  // 这里应该调用API新增用户
  const newUser = {
    ...data,
    id: userData.value.length + 1,
    createdAt: new Date().toISOString().split('T')[0]
  }
  userData.value.unshift(newUser)
  ElMessage.success('用户新增成功')
}

const handleUserEdit = (data, index) => {
  console.log('编辑用户:', data, index)
  // 这里应该调用API编辑用户
  userData.value[index] = { ...userData.value[index], ...data }
  ElMessage.success('用户编辑成功')
}

const handleUserDelete = (row, index) => {
  console.log('删除用户:', row, index)
  // 这里应该调用API删除用户
  userData.value.splice(index, 1)
  ElMessage.success('用户删除成功')
}

const handleUserBatchDelete = (rows) => {
  console.log('批量删除用户:', rows)
  // 这里应该调用API批量删除用户
  rows.forEach(row => {
    const index = userData.value.findIndex(item => item.id === row.id)
    if (index > -1) {
      userData.value.splice(index, 1)
    }
  })
  ElMessage.success('批量删除成功')
}

const handleUserExport = (data) => {
  console.log('导出用户数据:', data)
  ElMessage.success('用户数据导出成功')
}

const handleUserImport = (data) => {
  console.log('导入用户数据:', data)
  // 这里应该处理导入的数据
  ElMessage.success('用户数据导入成功')
}

const handleUserSearch = (keyword) => {
  console.log('搜索用户:', keyword)
  // 这里应该调用API搜索用户
  ElMessage.info(`搜索关键词: ${keyword}`)
}

const handleUserRefresh = () => {
  console.log('刷新用户数据')
  // 这里应该重新加载用户数据
  ElMessage.success('数据刷新成功')
}

const handleStatusChange = (row) => {
  console.log('状态改变:', row)
  // 这里应该调用API更新状态
  ElMessage.success('状态更新成功')
}

const handleUserDetail = (row) => {
  console.log('查看用户详情:', row)
  ElMessage.info('查看用户详情')
}

const handlePageChange = (page) => {
  console.log('页码改变:', page)
  pagination.currentPage = page
  // 这里应该重新加载数据
}

const handleSizeChange = (size) => {
  console.log('每页大小改变:', size)
  pagination.pageSize = size
  // 这里应该重新加载数据
}

// 产品管理事件处理
const handleProductAdd = (data) => {
  console.log('新增产品:', data)
  const newProduct = {
    ...data,
    id: productData.value.length + 1,
    createdAt: new Date().toISOString().split('T')[0]
  }
  productData.value.unshift(newProduct)
  ElMessage.success('产品新增成功')
}

const handleProductEdit = (data, index) => {
  console.log('编辑产品:', data, index)
  productData.value[index] = { ...productData.value[index], ...data }
  ElMessage.success('产品编辑成功')
}

const handleProductDelete = (row, index) => {
  console.log('删除产品:', row, index)
  productData.value.splice(index, 1)
  ElMessage.success('产品删除成功')
}

const handleProductExport = (data) => {
  console.log('导出产品数据:', data)
  ElMessage.success('产品数据导出成功')
}

const handleProductImport = (data) => {
  console.log('导入产品数据:', data)
  ElMessage.success('产品数据导入成功')
}

const handleProductSearch = (keyword) => {
  console.log('搜索产品:', keyword)
  ElMessage.info(`搜索关键词: ${keyword}`)
}

const handleProductRefresh = () => {
  console.log('刷新产品数据')
  ElMessage.success('数据刷新成功')
}

const handleProductPageChange = (page) => {
  console.log('产品页码改变:', page)
  productPagination.currentPage = page
}

const handleProductSizeChange = (size) => {
  console.log('产品每页大小改变:', size)
  productPagination.pageSize = size
}

// 组件挂载
onMounted(() => {
  console.log('示例页面加载完成')
})
</script>

<style scoped>
.demo-container {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.demo-section {
  margin-bottom: 40px;
  padding: 20px;
  border: 1px solid #ebeef5;
  border-radius: 8px;
  background: #fff;
}

.demo-section h2 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #409eff;
  border-bottom: 2px solid #409eff;
  padding-bottom: 10px;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
}
</style>