<script setup lang="tsx">
import { ref, computed } from "vue";
import { ElMessage, ElMessageBox } from "element-plus";
import {Delete, Edit, Search} from "@element-plus/icons-vue";

// 使用 TSX 渲染表格列
const renderStatusColumn = (row: User) => {
  const statusType = row.status === 'active' ? 'success' : 'danger';
  const statusText = row.status === 'active' ? '启用' : '禁用';
  return (
    <el-tag type={statusType} effect="light">
      {statusText}
    </el-tag>
  );
};

const renderRoleColumn = (row: User) => {
  const roleType = row.role === '管理员' ? 'danger' : row.role === '编辑' ? 'warning' : 'info';
  return (
    <el-tag type={roleType}>
      {row.role}
    </el-tag>
  );
};

interface User {
  id: number;
  name: string;
  email: string;
  role: string;
  status: "active" | "inactive";
  createdAt: string;
}

const search = ref("");
const currentPage = ref(1);
const pageSize = ref(10);

const tableData = ref<User[]>([
  { id: 1, name: "张三", email: "zhangsan@example.com", role: "管理员", status: "active", createdAt: "2025-01-15" },
  { id: 2, name: "李四", email: "lisi@example.com", role: "编辑", status: "active", createdAt: "2025-02-20" },
  { id: 3, name: "王五", email: "wangwu@example.com", role: "用户", status: "inactive", createdAt: "2025-03-10" },
  { id: 4, name: "赵六", email: "zhaoliu@example.com", role: "编辑", status: "active", createdAt: "2025-04-05" },
  { id: 5, name: "孙七", email: "sunqi@example.com", role: "用户", status: "inactive", createdAt: "2025-05-18" },
  { id: 6, name: "周八", email: "zhouba@example.com", role: "管理员", status: "active", createdAt: "2025-06-22" },
  { id: 7, name: "吴九", email: "wujiu@example.com", role: "用户", status: "active", createdAt: "2025-07-30" },
  { id: 8, name: "郑十", email: "zhengshi@example.com", role: "编辑", status: "inactive", createdAt: "2025-08-12" },
  { id: 9, name: "钱十一", email: "qian11@example.com", role: "用户", status: "active", createdAt: "2025-09-01" },
  { id: 10, name: "陈十二", email: "chen12@example.com", role: "管理员", status: "active", createdAt: "2025-10-14" },
  { id: 11, name: "林十三", email: "lin13@example.com", role: "用户", status: "inactive", createdAt: "2025-11-08" },
  { id: 12, name: "黄十四", email: "huang14@example.com", role: "编辑", status: "active", createdAt: "2025-12-25" }
]);

const filteredData = computed(() => {
  if (!search.value) return tableData.value;
  const keyword = search.value.toLowerCase();
  return tableData.value.filter(
    item =>
      item.name.toLowerCase().includes(keyword) ||
      item.email.toLowerCase().includes(keyword) ||
      item.role.toLowerCase().includes(keyword)
  );
});

const paginatedData = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value;
  return filteredData.value.slice(start, start + pageSize.value);
});

const multipleSelection = ref<User[]>([]);

function handleSelectionChange(val: User[]) {
  multipleSelection.value = val;
}

function handleEdit(row: User) {
  ElMessage.info(`编辑用户: ${row.name}`);
}

function handleDelete(row: User) {
  ElMessageBox.confirm(`确定要删除用户「${row.name}」吗？`, "提示", {
    confirmButtonText: "确定",
    cancelButtonText: "取消",
    type: "warning"
  })
    .then(() => {
      const index = tableData.value.findIndex(item => item.id === row.id);
      if (index !== -1) {
        tableData.value.splice(index, 1);
        ElMessage.success("删除成功");
      }
    })
    .catch(() => {
      ElMessage.info("已取消删除");
    });
}

function handleBatchDelete() {
  if (multipleSelection.value.length === 0) {
    ElMessage.warning("请先选择要删除的用户");
    return;
  }
  ElMessageBox.confirm(`确定要删除选中的 ${multipleSelection.value.length} 个用户吗？`, "提示", {
    confirmButtonText: "确定",
    cancelButtonText: "取消",
    type: "warning"
  })
    .then(() => {
      const ids = new Set(multipleSelection.value.map(item => item.id));
      tableData.value = tableData.value.filter(item => !ids.has(item.id));
      ElMessage.success("批量删除成功");
    })
    .catch(() => {
      ElMessage.info("已取消删除");
    });
}

function handleSizeChange(val: number) {
  pageSize.value = val;
  currentPage.value = 1;
}

function handleCurrentChange(val: number) {
  currentPage.value = val;
}
</script>

<template>
  <el-card shadow="never">
    <template #header>
      <div class="card-header">
        <span class="title">用户管理</span>
        <el-tag type="info">Element Plus Demo</el-tag>
      </div>
    </template>

    <!-- 工具栏 -->
    <div class="toolbar">
      <el-input v-model="search" placeholder="搜索用户名、邮箱或角色" clearable style="width: 300px">
        <template #prefix>
          <el-icon><Search /></el-icon>
        </template>
      </el-input>
      <el-button type="danger" :disabled="multipleSelection.length === 0" @click="handleBatchDelete">
        <el-icon><Delete /></el-icon>
        批量删除
      </el-button>
    </div>

    <!-- 表格 -->
    <el-table :data="paginatedData" stripe border style="width: 100%" @selection-change="handleSelectionChange">
      <el-table-column type="selection" width="50" />
      <el-table-column prop="id" label="ID" width="70" sortable />
      <el-table-column prop="name" label="姓名" width="120" />
      <el-table-column prop="email" label="邮箱" min-width="200" show-overflow-tooltip />
      <el-table-column prop="role" label="角色" width="120">
        <template #default="scope: { row: User }">
          <component :is="() => renderRoleColumn(scope.row)" />
        </template>
      </el-table-column>
      <el-table-column prop="status" label="状态" width="100">
        <template #default="scope: { row: User }">
          <component :is="() => renderStatusColumn(scope.row)" />
        </template>
      </el-table-column>
      <el-table-column prop="createdAt" label="创建日期" width="140" sortable />
      <el-table-column label="操作" width="180" fixed="right">
        <template #default="scope: { row: User }">
          <el-button type="primary" link @click="handleEdit(scope.row)">
            <el-icon><Edit /></el-icon>
            编辑
          </el-button>
          <el-button type="danger" link @click="handleDelete(scope.row)">
            <el-icon><Delete /></el-icon>
            删除
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <div class="pagination">
      <el-pagination
        v-model:current-page="currentPage"
        v-model:page-size="pageSize"
        :page-sizes="[5, 10, 20]"
        :total="filteredData.length"
        layout="total, sizes, prev, pager, next, jumper"
        @size-change="handleSizeChange"
        @current-change="handleCurrentChange"
      />
    </div>
  </el-card>
</template>

<style scoped>
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-header .title {
  font-size: 18px;
  font-weight: 600;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.pagination {
  display: flex;
  justify-content: flex-end;
  margin-top: 16px;
}

/* TSX 组件样式 */
.custom-badge {
  background-color: #f56c6c;
  color: white;
  border-radius: 10px;
  padding: 2px 8px;
  font-size: 12px;
  margin-left: 8px;
}

.user-info-card {
  display: flex;
  align-items: center;
  padding: 12px;
  border: 1px solid #e4e7ed;
  border-radius: 8px;
  margin-bottom: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.user-info-card:hover {
  background-color: #f5f7fa;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.user-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 16px;
  margin-right: 12px;
}

.user-details {
  flex: 1;
}

.user-name {
  font-weight: 600;
  color: #303133;
  margin-bottom: 4px;
}

.user-email {
  font-size: 12px;
  color: #909399;
}
</style>
