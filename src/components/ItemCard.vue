<template>
<div class="ms-2 me-auto">
<div class="fw-bold">
<span :class="[{ 'text-decoration-line-through': item.resolved }, item.type === 'lost' ? 'text-danger' : 'text-success']">{{ item.title }}</span>
<small class="ms-2 badge bg-secondary">{{ item.type }}</small>
</div>
<div class="small">{{ item.description }}</div>
<div class="small">Contact: {{ item.contact }}</div>
</div>


<div class="btn-group">
<button class="btn btn-sm btn-outline-success" @click="toggleResolved">{{ item.resolved ? 'Unresolve' : 'Resolve' }}</button>
<button class="btn btn-sm btn-outline-primary" @click="startEdit">Edit</button>
<button class="btn btn-sm btn-outline-danger" @click="remove">Delete</button>
</div>


<div v-if="editing" class="position-absolute bg-white border p-2" style="right: 1rem; top: 3rem; z-index: 10; width: 260px;">
<input v-model="local.title" class="form-control mb-1" />
<input v-model="local.contact" class="form-control mb-1" />
<div class="d-flex gap-1 justify-content-end">
<button class="btn btn-sm btn-success" @click="saveEdit">Save</button>
<button class="btn btn-sm btn-secondary" @click="cancelEdit">Cancel</button>
</div>
</div>
</template>


<script setup>
import { reactive, ref } from 'vue'
const props = defineProps({ item: Object })
const emit = defineEmits(['delete', 'toggle-resolved', 'edit'])


const editing = ref(false)
const local = reactive({ title: '', contact: '' })


function toggleResolved() { emit('toggle-resolved', props.item.id) }
function remove() { emit('delete', props.item.id) }


function startEdit() {
local.title = props.item.title
local.contact = props.item.contact
editing.value = true
}


function saveEdit() {
editing.value = false
emit('edit', { id: props.item.id, title: local.title, contact: local.contact })
}
function cancelEdit() { editing.value = false }
</script>