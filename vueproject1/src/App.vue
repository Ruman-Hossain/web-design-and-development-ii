<script>
export default {
  data() {
    const StudentName = "Riya Diya Hiya"
    const Roll = 2344
    return {
      StudentName,
      Roll
    }
  },
  methods: {
    AssignmentDate() {
      return "10th December, 2023"
    }
  }
}
</script>

<template>
  <h1>Student Name: {{ StudentName }}</h1>
  <h2>Student Roll: {{ Roll }}</h2>
  <h3>Assignment Submission Date: {{ AssignmentDate() }}</h3>
</template>

<style scoped>
</style>