<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const users = ref([])

const fetchUsers = async () => {
  try {
    const response = await axios.get(
      'https://reqres.in/api/users?page=1',
      {
        headers: {
          'x-api-key': 'reqres_08f1febd21a948fda1ced362c1650588'
        }
      }
    )

    users.value = response.data.data
    console.log('Usuarios obtenidos:', users.value)

  } catch (error) {
    console.error('Error al obtener los usuarios:', error)
  }
}

onMounted(() => {
  fetchUsers()
})
</script>

<template>
  <div>
    <h2>Lista de Usuarios</h2>

    <div v-if="users.length">
      <ul>
        <li v-for="user in users" :key="user.id">
          <strong>{{ user.first_name }} {{ user.last_name }}</strong>
          <br />
          {{ user.email }}
        </li>
      </ul>
    </div>

    <div v-else>
      <p>Cargando usuarios...</p>
    </div>
  </div>
</template>

