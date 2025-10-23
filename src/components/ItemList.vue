<template>
<div>
<div v-if="items.length === 0" class="alert alert-info">No items yet.</div>


<div class="list-group">
<ItemCard v-for="item in items" :key="item.id" :item="item"
@delete="onDelete" @toggle-resolved="onToggle" @edit="onEdit" />
</div>
</div>
</template>


<script setup>
import ItemCard from './ItemCard.vue'
const props = defineProps({ items: Array })
const emit = defineEmits(['delete-item', 'toggle-resolved', 'edit-item'])


function onDelete(id) { emit('delete-item', id) }
function onToggle(id) { emit('toggle-resolved', id) }
function onEdit(payload) { emit('edit-item', payload) }
</script>