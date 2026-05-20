<template>
  <div class="container">
    <h1>Todo App</h1>

    <div class="input-box">
      <input
        v-model="newTask"
        type="text"
        placeholder="Add a task"
        @keyup.enter="addTask"
      />
      <button type="button" @click="addTask">Add</button>
    </div>

    <div class="filters">
      <button type="button" :class="{ active: filter === 'all' }" @click="setFilter('all')">
        All
      </button>
      <button type="button" :class="{ active: filter === 'active' }" @click="setFilter('active')">
        Active
      </button>
      <button type="button" :class="{ active: filter === 'completed' }" @click="setFilter('completed')">
        Completed
      </button>
    </div>

    <ul>
      <li v-for="task in filteredTasks" :key="task.id">
        <label>
          <input v-model="task.completed" type="checkbox" />
          <span :class="{ completed: task.completed }">{{ task.text }}</span>
        </label>
        <button type="button" @click="removeTask(task.id)">Delete</button>
      </li>
    </ul>

    <p v-if="!filteredTasks.length">No tasks yet.</p>
  </div>
</template>

<script setup>
import { computed, ref } from "vue";

const newTask = ref("");
const tasks = ref([]);
const filter = ref("all");

const addTask = () => {
  const text = newTask.value.trim();
  if (!text) return;

  tasks.value.push({
    id: `${Date.now()}-${Math.random().toString(36).slice(2, 8)}`,
    text,
    completed: false,
  });

  newTask.value = "";
};

const removeTask = (id) => {
  tasks.value = tasks.value.filter((task) => task.id !== id);
};

const setFilter = (value) => {
  filter.value = value;
};

const filteredTasks = computed(() => {
  if (filter.value === "active") {
    return tasks.value.filter((task) => !task.completed);
  }
  if (filter.value === "completed") {
    return tasks.value.filter((task) => task.completed);
  }
  return tasks.value;
});
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f4f4f4;
  color: #222;
}

.container {
  max-width: 500px;
  margin: 50px auto;
  padding: 20px;
  background: white;
  border-radius: 10px;
  text-align: center;
  color: #333;
}

.input-box {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input[type="text"] {
  flex: 1;
  padding: 8px;
  color: blue;
}

button {
  padding: 8px 12px;
}

.filters {
  margin-bottom: 20px;
}

.filters button {
  margin: 0 5px;
  padding: 8px 12px;   /* spacing inside buttons */
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 10px 0;
  padding: 10px;   /* spacing inside each task */
}

li label {
  display: flex;
  align-items: center;
  flex: 1;
}

li input[type="checkbox"] {
  margin-right: 8px;
}

li span {
  color: green;
  padding: 0 10px;   /* space around task text */
}

.completed {
  text-decoration: line-through;
  color: red;
}

.filters button.active {
  border: 2px solid #444;
}
</style>