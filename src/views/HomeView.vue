<script setup lang="ts">
import { ref } from 'vue'
import { useTodosStore, type Filter } from '@/stores/todos'

const store = useTodosStore()
const newTodo = ref('')

const filters: Filter[] = ['all', 'active', 'completed']

function submit() {
  store.addTodo(newTodo.value)
  newTodo.value = ''
}
</script>

<template>
  <main>
    <h1>My Todo List</h1>

    <form @submit.prevent="submit">
      <input v-model="newTodo" placeholder="What needs to be done?" />
      <button type="submit">Add Task</button>
    </form>

    <ul>
      <li v-for="todo in store.filteredTodos" :key="todo.id">
        <input type="checkbox" :checked="todo.done" @change="store.toggleTodo(todo.id)" />
        <span :style="{ textDecoration: todo.done ? 'line-through' : 'none' }">
          {{ todo.text }}
        </span>
        <button @click="store.removeTodo(todo.id)">✕</button>
      </li>
    </ul>

    <footer v-if="store.todos.length > 0">
      <span>{{ store.remainingCount }} item{{ store.remainingCount === 1 ? '' : 's' }} left</span>

      <button
        v-for="f in filters"
        :key="f"
        :style="{ fontWeight: store.filter === f ? 'bold' : 'normal' }"
        @click="store.filter = f"
      >
        {{ f }}
      </button>

      <button @click="store.clearCompleted()">Clear completed</button>
    </footer>
  </main>
</template>
