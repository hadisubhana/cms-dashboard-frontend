<script setup>

defineProps({
    message: String,
    type: String
})

</script>

<template>

    <div class="toast" :class="type">
        {{ message }}
    </div>

</template>

<style scoped>
.toast {
    position: fixed;
    top: 20px;
    right: 20px;

    padding: 15px 20px;
    border-radius: 8px;

    color: white;
    font-weight: bold;

    z-index: 9999;
}

.success {
    background: #16a34a;
}

.error {
    background: #dc2626;
}
</style>