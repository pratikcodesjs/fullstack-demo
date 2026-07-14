<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const students = ref([]);
const name = ref("");
const course = ref("");

const API = "http://localhost:5000/students";

async function fetchStudents() {
  const res = await axios.get(API);
  students.value = res.data;
}

async function addStudent() {
  if (!name.value || !course.value) return;

  await axios.post(API, {
    name: name.value,
    course: course.value,
  });

  name.value = "";
  course.value = "";

  fetchStudents();
}

onMounted(fetchStudents);
</script>

<template>
  <div style="max-width: 600px; margin: 40px auto; font-family: Arial;">
    <h1>Student Management</h1>

    <input
      v-model="name"
      placeholder="Student Name"
      style="padding:8px;margin-right:10px;"
    />

    <input
      v-model="course"
      placeholder="Course"
      style="padding:8px;margin-right:10px;"
    />

    <button @click="addStudent">
      Add Student
    </button>

    <hr />

    <h3>Students</h3>

    <ul>
      <li v-for="student in students" :key="student._id">
        {{ student.name }} - {{ student.course }}
      </li>
    </ul>
  </div>
</template>

<style>
body {
  margin: 0;
}
</style>