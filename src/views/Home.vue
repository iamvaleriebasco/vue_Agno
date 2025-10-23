<template>
  <div>
    <h2>Welcome to the Lost & Found System</h2>
    <ReportForm />
  </div>
</template>

<script>
import ReportForm from '../components/ReportForm.vue'

export default {
  name: 'HomeView',
  components: { ReportForm }
}
</script>
