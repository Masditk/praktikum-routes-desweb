<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <nav class="bg-white shadow fixed top-0 left-0 right-0 z-50">
    <div class="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
      <h1 class="text-xl font-bold text-blue-600">Web Tugas</h1>

      <div class="space-x-6">
        <RouterLink to="/" class="hover:text-blue-600">Home</RouterLink>
        <RouterLink to="/contact" class="hover:text-blue-600">Contact</RouterLink>
      </div>
    </div>
  </nav>
</template>
