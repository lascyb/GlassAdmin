<script setup lang="ts">
withDefaults(
    defineProps<{
        /** title 页面标题 */
        title?: string
        /** shadow el-card shadow */
        shadow?: 'always' | 'hover' | 'never'
        /** padding 内边距变体 */
        padding?: 'none' | 'sm' | 'md' | 'lg'
        /**
         * fill 撑满主视口。
         * 高度用布局上的 --ga-main-view-height，表格在卡片内滚动。
         */
        fill?: boolean
        /** minHeight 最小高度。页面可以继续长高，由主区域滚动 */
        minHeight?: string
    }>(),
    {
        shadow: 'never',
        padding: 'md',
        fill: false,
        minHeight: '',
    },
)

const paddingVar: Record<string, string> = {
    none: '0',
    sm: 'var(--ga-space-2)',
    md: 'var(--ga-space-4)',
    lg: 'var(--ga-space-6)',
}
</script>

<template>
    <div
        class="ga-page"
        :class="{
            'ga-page--fill': fill,
            'ga-page--min': !fill && !!minHeight,
        }"
        :style="{
            padding: paddingVar[padding],
            '--ga-page-min-height': !fill && minHeight ? minHeight : undefined,
        }"
    >
        <el-card :shadow="shadow" :body-style="padding === 'none' ? 'padding:0' : undefined">
            <template v-if="title || $slots.header" #header>
                <slot name="header">{{ title }}</slot>
            </template>
            <slot />
        </el-card>
    </div>
</template>

<style scoped>
.ga-page--fill,
.ga-page--min {
    display: flex;
    flex-direction: column;
    box-sizing: border-box;
}

/* 列表页锁在主视口内，避免主区域跟着表格一起滚 */
.ga-page--fill {
    height: var(--ga-main-view-height);
    max-height: var(--ga-main-view-height);
    overflow: hidden;
}

.ga-page--fill :deep(.el-card),
.ga-page--fill :deep(.el-card__body) {
    flex: 1 1 auto;
    display: flex;
    flex-direction: column;
    min-height: 0;
    overflow: hidden;
}

/* 仪表盘、表单页只保证至少铺满，内容更高时交给主区域滚动 */
.ga-page--min {
    min-height: var(--ga-page-min-height);
}

.ga-page--min :deep(.el-card) {
    flex: 1 1 auto;
    display: flex;
    flex-direction: column;
}
</style>
