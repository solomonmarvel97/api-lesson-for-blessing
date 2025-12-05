<script>
import axios from "axios";
export default {
  data() {
    return {
      imageUrls: [],
    };
  },
  methods: {
    async fetch_dogs() {
      // fetch five dogs in a loop and put it in the imageUrls array
      this.imageUrls = [];
      for (let i = 0; i < 5; i++) {
        const response = await axios.get(
          "https://dog.ceo/api/breeds/image/random"
        );
        this.imageUrls.push(response.data.message);
      }
    },
  },
  mounted() {
    this.fetch_dogs();
  },
};
</script>

<template>
  <div>
    <button @click="fetch_dogs">Fetch New Dog Image</button>
    <div class="grid">
      <div v-for="imageUrl in imageUrls" :key="imageUrl">
        <img
          style="object-fit: cover;"
          v-if="imageUrl"
          :src="imageUrl"
          alt="Random Dog Image"
          class="logo"
          loading="lazy"
        />
    </div>
    </div>
  </div>
</template>

<style scoped>
.grid {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 24px;
  margin-top: 16px;
}


img {
  height: 500px !important;
  width: 100%;
}
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
