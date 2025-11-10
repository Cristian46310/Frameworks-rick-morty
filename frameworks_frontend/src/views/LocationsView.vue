<template>
  <div class="locations-view">
    <h1>🌍 Locaciones</h1>

    <!-- Filtros -->
    <input v-model="searchTerm" placeholder="Buscar locación...">
    <select v-model="typeFilter">
      <option value="">Todos los tipos</option>
      <option value="Planet">Planeta</option>
      <option value="Space station">Estación espacial</option>
    </select>

    <!-- Grid de locaciones -->
    <div class="locations-grid">
      <LocationCard
        v-for="location in filteredLocations"
        :key="location.id"
        :location="location"
      />
    </div>

    <!-- Paginación -->
    <div class="pagination">
      <button :disabled="!info.prev" @click="fetchLocations(info.prev)">Anterior</button>
      <button :disabled="!info.next" @click="fetchLocations(info.next)">Siguiente</button>
    </div>
  </div>
</template>

<script>
import LocationCard from '../components/LocationCard.vue';

export default {
  name: 'LocationsView',
  components: { LocationCard },
  data() {
    return {
      locations: [],
      info: {},
      searchTerm: '',
      typeFilter: '',
      loading: false
    }
  },
  computed: {
    filteredLocations() {
      return this.locations.filter(loc => {
        const matchesName = loc.name.toLowerCase().includes(this.searchTerm.toLowerCase());
        const matchesType = this.typeFilter ? loc.type === this.typeFilter : true;
        return matchesName && matchesType;
      });
    }
  },
  created() {
    this.fetchLocations('https://rickandmortyapi.com/api/location');
  },
  methods: {
    async fetchLocations(url) {
      this.loading = true;
      const res = await fetch(url);
      const data = await res.json();
      this.locations = data.results;
      this.info = data.info;
      this.loading = false;
    }
  }
}
</script>

<style scoped>
.locations-view {
  padding: 40px;
}
.locations-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 30px;
}
input, select {
  margin-right: 10px;
  padding: 8px;
  border-radius: 6px;
  border: 1px solid #ccc;
  margin-bottom: 20px;
}
.pagination {
  margin-top: 30px;
  display: flex;
  gap: 10px;
}
.pagination button {
  padding: 8px 16px;
  border-radius: 6px;
  border: none;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  cursor: pointer;
  font-weight: bold;
}
.pagination button:disabled {
  background: #ccc;
  cursor: not-allowed;
}
</style>
