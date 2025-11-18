<template>
  <div class="app">
    <header>
      <h1>{{ title }}</h1>
      <p class="subtitle">Пример приложения на Vue 3</p>
    </header>

    <main>
      <div class="counter-section">
        <h2>Счётчик</h2>
        <div class="counter">
          <button @click="decrement" class="btn">−</button>
          <span class="count">{{ count }}</span>
          <button @click="increment" class="btn">+</button>
        </div>
        <button @click="reset" class="btn-reset">Сброс</button>
      </div>

      <div class="input-section">
        <h2>Ввод текста</h2>
        <input
          v-model="message"
          type="text"
          placeholder="Введите сообщение..."
          class="input"
        />
        <p class="message">{{ message || 'Здесь появится ваше сообщение' }}</p>
      </div>

      <div class="list-section">
        <h2>Список задач</h2>
        <div class="add-task">
          <input
            v-model="newTask"
            @keyup.enter="addTask"
            type="text"
            placeholder="Новая задача..."
            class="input"
          />
          <button @click="addTask" class="btn-add">Добавить</button>
        </div>
        <ul class="task-list">
          <li
            v-for="(task, index) in tasks"
            :key="index"
            class="task-item"
            :class="{ completed: task.completed }"
          >
            <input
              type="checkbox"
              v-model="task.completed"
              class="checkbox"
            />
            <span>{{ task.text }}</span>
            <button @click="removeTask(index)" class="btn-remove">✕</button>
          </li>
        </ul>
        <p v-if="tasks.length === 0" class="empty">Нет задач</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const title = ref('Добро пожаловать в Vue 3!')
const count = ref(0)
const message = ref('')
const newTask = ref('')
const tasks = ref([
  { text: 'Изучить Vue 3', completed: false },
  { text: 'Создать проект', completed: true },
  { text: 'Деплой на Vercel', completed: false }
])

const increment = () => {
  count.value++
}

const decrement = () => {
  count.value--
}

const reset = () => {
  count.value = 0
}

const addTask = () => {
  if (newTask.value.trim()) {
    tasks.value.push({
      text: newTask.value,
      completed: false
    })
    newTask.value = ''
  }
}

const removeTask = (index) => {
  tasks.value.splice(index, 1)
}
</script>

<style scoped>
.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

header {
  text-align: center;
  margin-bottom: 40px;
  padding: 30px;
  background: linear-gradient(135deg, #42b883 0%, #35495e 100%);
  border-radius: 12px;
  color: white;
}

h1 {
  margin: 0;
  font-size: 2.5rem;
}

.subtitle {
  margin: 10px 0 0 0;
  opacity: 0.9;
}

main {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.counter-section,
.input-section,
.list-section {
  background: white;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

h2 {
  margin-top: 0;
  color: #35495e;
  font-size: 1.5rem;
}

.counter {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin: 20px 0;
}

.count {
  font-size: 3rem;
  font-weight: bold;
  color: #42b883;
  min-width: 80px;
  text-align: center;
}

.btn {
  width: 50px;
  height: 50px;
  font-size: 1.5rem;
  border: none;
  border-radius: 50%;
  background: #42b883;
  color: white;
  cursor: pointer;
  transition: all 0.3s;
}

.btn:hover {
  background: #35495e;
  transform: scale(1.1);
}

.btn-reset {
  display: block;
  margin: 0 auto;
  padding: 10px 30px;
  border: none;
  border-radius: 6px;
  background: #e74c3c;
  color: white;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-reset:hover {
  background: #c0392b;
}

.input {
  width: 100%;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.3s;
  box-sizing: border-box;
}

.input:focus {
  outline: none;
  border-color: #42b883;
}

.message {
  margin-top: 15px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 6px;
  min-height: 24px;
  color: #35495e;
}

.add-task {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.btn-add {
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  background: #42b883;
  color: white;
  cursor: pointer;
  white-space: nowrap;
  transition: background 0.3s;
}

.btn-add:hover {
  background: #35495e;
}

.task-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px;
  margin-bottom: 8px;
  background: #f8f9fa;
  border-radius: 6px;
  transition: background 0.3s;
}

.task-item:hover {
  background: #e9ecef;
}

.task-item.completed span {
  text-decoration: line-through;
  opacity: 0.6;
}

.checkbox {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.task-item span {
  flex: 1;
}

.btn-remove {
  padding: 4px 8px;
  border: none;
  border-radius: 4px;
  background: #e74c3c;
  color: white;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-remove:hover {
  background: #c0392b;
}

.empty {
  text-align: center;
  color: #999;
  font-style: italic;
}
</style>
