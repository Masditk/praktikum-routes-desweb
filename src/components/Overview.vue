<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <section class="max-w-6xl mx-auto px-4 py-20">
    <h2 class="text-3xl font-bold text-center mb-12">Overview Fitur</h2>

    <div class="grid md:grid-cols-3 gap-8">
      <div
        v-for="box in 3"
        :key="box"
        class="bg-white rounded-2xl shadow-md p-8 transform transition-all duration-300 hover:-translate-y-2 hover:shadow-xl border border-gray-100"
      >
        <!-- Icon -->
        <div
          class="w-14 h-14 rounded-xl bg-linear-to-br from-blue-500 to-blue-700 flex items-center justify-center text-white text-xl font-bold mb-5"
        >
          {{ box }}
        </div>

        <!-- Title -->
        <h3 class="text-2xl font-semibold mb-3 text-gray-800">Fitur {{ box }}</h3>

        <!-- Description -->
        <p class="text-gray-600 leading-relaxed">
          Contoh teks singkat sebagai overview fitur website. Anda bisa menambahkan penjelasan
          sesuai kebutuhan.
        </p>
      </div>
    </div>
  </section>
</template>
