<template>
<div class="drag-region">
    <slot>
        <span class="_placeholder">
            _hidden
        </span>
    </slot>
</div>
</template>

<script setup lang="ts">
import { ref } from 'vue'


</script>

<style scoped lang="scss">
._placeholder {
    opacity: 0;
}
// .drag-region {
//     -webkit-app-region: drag;
// }
</style>