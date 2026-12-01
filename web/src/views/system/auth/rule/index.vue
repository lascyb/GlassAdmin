<script setup lang="ts">
import GaPage from '@/components/ga-page/index.vue'
import Backend from './backend.vue'
import Frontend from './frontend.vue'
</script>

<template>
  <ga-page fill padding="sm">
    <div class="min-h-0 flex-1 overflow-auto">
      <el-tabs class="min-w-[900px]" type="border-card">
        <el-tab-pane label="前端页面规则">
          <frontend/>
        </el-tab-pane>
        <el-tab-pane label="后端接口规则">
          <backend/>
        </el-tab-pane>
      </el-tabs>
    </div>
  </ga-page>
</template>
