<script setup lang="ts">
import type { RoleRow } from '@/apis/system/auth/role'
import * as roleApi from '@/apis/system/auth/role'
import AddChildSvg from '@/assets/icons/add_child.svg'
import BindAdminsSvg from '@/assets/icons/user-plus-fill.svg'
import GaPage from '@/components/ga-page/index.vue'
import GaSearchBar from '@/components/ga-search-bar/index.vue'
import { useTreeCrud } from '@/composables/useTreeCrud'
import AdminIndex from '@/views/system/auth/admin/index.vue'
import BindAdminsDialog from '@/views/system/auth/role/BindAdminsDialog.vue'
import EditView from '@/views/system/auth/role/edit.vue'
import { Delete, Edit, Plus, User } from '@element-plus/icons-vue'
import { computed, onMounted, reactive, ref } from 'vue'


const { treeData, loading, editController, load, remove, openEdit, openAdd, openAddChild, onSaved } =
    useTreeCrud<RoleRow>(
        () => roleApi.fetchTree(),
        (id) => roleApi.deleteRole(id),
        {
            getDeleteMessage: () => '确定删除该角色？',
            deleteSuccessMsg: '已删除',
        },
    )

const keyword = ref('')
const advanced = reactive({
    code: '',
    name: '',
    status: undefined as number | undefined,
})

/** applied 点击查询后生效的条件 */
const applied = reactive({
    keyword: '',
    code: '',
    name: '',
    status: undefined as number | undefined,
})

const usersDialog = reactive<{
    show: boolean
    roleId?: number
    roleName: string
}>({
    show: false,
    roleId: undefined,
    roleName: '',
})

/** roleMatches 当前节点是否命中筛选（不含子树） */
const roleMatches = (row: RoleRow): boolean => {
    const kw = applied.keyword.trim().toLowerCase()
    if (kw) {
        const hay = `${row.code} ${row.name} ${row.desc ?? ''}`.toLowerCase()
        if (!hay.includes(kw)) {
            return false
        }
    }
    const code = applied.code.trim().toLowerCase()
    if (code && !row.code.toLowerCase().includes(code)) {
        return false
    }
    const name = applied.name.trim().toLowerCase()
    if (name && !row.name.toLowerCase().includes(name)) {
        return false
    }
    if (applied.status === 0 || applied.status === 1) {
        if (row.status !== applied.status) {
            return false
        }
    }
    return true
}

/** filterRoleTree 保留命中节点及其祖先，便于树表展示 */
const filterRoleTree = (nodes: RoleRow[]): RoleRow[] => {
    const out: RoleRow[] = []
    for (const node of nodes) {
        const children = node.children?.length ? filterRoleTree(node.children) : []
        if (roleMatches(node) || children.length > 0) {
            out.push({
                ...node,
                children: children.length > 0 ? children : node.children?.length ? [] : undefined,
            })
        }
    }
    return out
}

const hasFilter = computed(() => {
    return (
        applied.keyword.trim() !== '' ||
        applied.code.trim() !== '' ||
        applied.name.trim() !== '' ||
        applied.status === 0 ||
        applied.status === 1
    )
})

const displayTree = computed(() => {
    if (!hasFilter.value) {
        return treeData.value
    }
    return filterRoleTree(treeData.value)
})

const onSearch = () => {
    applied.keyword = keyword.value
    applied.code = advanced.code
    applied.name = advanced.name
    applied.status = advanced.status
}

const resetAdvanced = () => {
    advanced.code = ''
    advanced.name = ''
    advanced.status = undefined
    applied.code = ''
    applied.name = ''
    applied.status = undefined
    applied.keyword = ''
}

onMounted(load)

const onEdit = (row: RoleRow) => openEdit(row.id)
const onAddChild = (row: RoleRow) => openAddChild(row.id)

const openUsers = (row: RoleRow) => {
    usersDialog.roleId = row.id
    usersDialog.roleName = row.name
    usersDialog.show = true
}

/** bindDialogRef 批量绑定用户弹窗 */
const bindDialogRef = ref<InstanceType<typeof BindAdminsDialog>>()

/** openBindAdmins 打开批量绑定弹窗；超管角色等同全量授权，禁止批量绑定 */
const openBindAdmins = (row: RoleRow) => {
    if (row.id === 1 || row.status === 0) {
        return
    }
    void bindDialogRef.value?.open(row)
}
</script>

<template>
    <ga-page fill padding="sm">
            <ga-search-bar class="shrink-0"
                v-model:keyword="keyword"
                :loading="loading"
                keyword-placeholder="识别码 / 名称 / 描述"
                @refresh="load"
                @search="onSearch"
                @reset="resetAdvanced"
            >
                <template #advanced>
                    <el-form-item label="识别码">
                        <el-input
                            v-model.trim="advanced.code"
                            clearable
                            placeholder="模糊匹配"
                            class="!w-40"
                        />
                    </el-form-item>
                    <el-form-item label="名称">
                        <el-input
                            v-model.trim="advanced.name"
                            clearable
                            placeholder="模糊匹配"
                            class="!w-40"
                        />
                    </el-form-item>
                    <el-form-item label="状态">
                        <el-select v-model="advanced.status" clearable placeholder="全部" class="!w-28">
                            <el-option :value="1" label="启用" />
                            <el-option :value="0" label="禁用" />
                        </el-select>
                    </el-form-item>
                </template>
                <template #actions>
                    <el-button v-auth="'add'" type="primary" :icon="Plus" @click="openAdd">新增角色</el-button>
                </template>
            </ga-search-bar>
            <div class="h-0 min-h-0 flex-1 overflow-hidden">
            <el-table
                v-loading="loading"
                height="100%"
                :data="displayTree"
                row-key="id"
                default-expand-all
                stripe
                highlight-current-row
                border
                :tree-props="{ children: 'children' }"
            >
                <el-table-column width="64" />
                <el-table-column label="ID" prop="id" width="80" />
                <el-table-column label="识别码" prop="code" />
                <el-table-column label="名称" prop="name" />
                <el-table-column label="描述" prop="desc" show-overflow-tooltip />
                <el-table-column label="人员管理" width="150" align="center">
                    <template #default="{ row }">
                        <el-button
                            plain
                            type="primary"
                            :icon="User"
                            title="查看用户"
                            @click="openUsers(row)"
                        >{{ row.admin_count ?? 0 }}</el-button>
                        <el-button
                            v-auth="'assignAdmins'"
                            title="批量绑定用户"
                            plain
                            type="success"
                            :icon="BindAdminsSvg"
                            :disabled="row.id === 1 || row.status === 0"
                            @click="openBindAdmins(row)"
                        />
                    </template>
                </el-table-column>
                <el-table-column label="操作" width="190" fixed="right">
                    <template #default="{ row }">
                        <el-button
                            v-auth="'edit'"
                            title="编辑"
                            plain
                            type="primary"
                            :icon="Edit"
                            @click="onEdit(row)"
                        />
                        <el-button
                            v-auth="'add'"
                            title="添加子节点"
                            plain
                            type="warning"
                            :icon="AddChildSvg"
                            @click="onAddChild(row)"
                        />
                        <el-button
                            v-auth="'del'"
                            title="删除"
                            plain
                            type="danger"
                            :icon="Delete"
                            @click="remove(row)"
                        />
                    </template>
                </el-table-column>
            </el-table>
            </div>
            <edit-view
                v-if="editController.show"
                v-model="editController.show"
                :id="editController.id"
                :pid="editController.pid"
                @saved="onSaved"
            />
            <bind-admins-dialog ref="bindDialogRef" @saved="load" />
            <el-dialog
                v-model="usersDialog.show"
                :title="`角色「${usersDialog.roleName}」的用户`"
                width="90%"
                top="5vh"
                destroy-on-close
                append-to-body
            >
                <AdminIndex
                    v-if="usersDialog.show && usersDialog.roleId"
                    :locked-role-id="usersDialog.roleId"
                    embedded
                />
            </el-dialog>
    </ga-page>
</template>
