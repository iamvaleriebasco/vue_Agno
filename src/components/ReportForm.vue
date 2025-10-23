<template>
  <div class="card p-4 shadow-sm">
    <h3 class="mb-3 text-center">Report Lost or Found Item</h3>

    <form @submit.prevent="handleSubmit">

      <!-- reporter Name -->
      <div class="mb-3">
        <label class="form-label">Your Name</label>
        <input type="text" v-model="report.name" class="form-control" required />
      </div>

      <!-- item description -->
      <div class="mb-3">
        <label class="form-label">Item Description</label>
        <input type="text" v-model="report.item" class="form-control" required />
      </div>

      <!-- location -->
      <div class="mb-3">
        <label class="form-label">Location</label>
        <input type="text" v-model="report.location" class="form-control" required />
      </div>

      <!-- date -->
      <div class="mb-3">
        <label class="form-label">Date</label>
        <input type="date" v-model="report.date" class="form-control" required />
      </div>

      <!-- Type: Lost or Found -->
      <div class="mb-3">
        <label class="form-label">Type</label>
        <select v-model="report.type" class="form-select" required>
          <option disabled value="">Select type</option>
          <option value="Lost">Lost</option>
          <option value="Found">Found</option>
        </select>
      </div>

      <!-- submit Button -->
      <div class="text-center">
        <button type="submit" class="btn btn-primary w-100">Submit Report</button>
      </div>
    </form>

    <hr class="my-4" />

    <!-- report List -->
    <div v-if="reports.length > 0">
      <h4 class="text-center mb-3">Submitted Reports</h4>
      <ul class="list-group">
        <li v-for="(r, index) in reports" :key="index" class="list-group-item">
          <strong>{{ r.type }}:</strong> {{ r.item }} <br />
          <small>by {{ r.name }} — {{ r.location }} ({{ r.date }})</small>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ReportForm',
  data() {
    return {
      report: {
        name: '',
        item: '',
        location: '',
        date: '',
        type: ''
      },
      reports: JSON.parse(localStorage.getItem('reports') || '[]')
    }
  },
  methods: {
    handleSubmit() {
      // Save to localStorage
      this.reports.push({ ...this.report })
      localStorage.setItem('reports', JSON.stringify(this.reports))
      alert('Report submitted successfully!')
      // Clear the form
      this.report = { name: '', item: '', location: '', date: '', type: '' }
    }
  }
}
</script>

<style scoped>
.card {
  max-width: 500px;
  margin: 0 auto;
}
</style>
