<template>
  <div class="profile-container p-6">
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <!-- Profile Card -->
      <div class="lg:col-span-1">
        <div class="bg-white rounded-2xl shadow p-6 flex flex-col items-center">
          <img
            src="https://i.pravatar.cc/150?img=3"
            alt="Profile"
            class="w-28 h-28 rounded-full border-4 border-indigo-500 mb-4"
          />
          <h2 class="text-xl font-semibold text-gray-800">John Doe</h2>
          <p class="text-gray-500 text-sm">Full Stack Developer</p>

          <div class="mt-4 flex gap-4">
            <button
              class="px-4 py-2 bg-indigo-600 text-white rounded-xl hover:bg-indigo-700 transition"
            >
              Edit Profile
            </button>
            <button
              class="px-4 py-2 bg-gray-200 text-gray-700 rounded-xl hover:bg-gray-300 transition"
            >
              Settings
            </button>
          </div>
        </div>
      </div>

      <!-- Profile Details -->
      <div class="lg:col-span-2">
        <div class="bg-white rounded-2xl shadow p-6 mb-6">
          <h3 class="text-lg font-semibold text-gray-800 mb-4">Personal Information</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <p class="text-sm text-gray-500">Email</p>
              <p class="text-gray-800 font-medium">john.doe@example.com</p>
            </div>
            <div>
              <p class="text-sm text-gray-500">Phone</p>
              <p class="text-gray-800 font-medium">+91 98765 43210</p>
            </div>
            <div>
              <p class="text-sm text-gray-500">Location</p>
              <p class="text-gray-800 font-medium">Bengaluru, India</p>
            </div>
            <div>
              <p class="text-sm text-gray-500">Member Since</p>
              <p class="text-gray-800 font-medium">January 2024</p>
            </div>
          </div>
        </div>

        <!-- Skills -->
        <div class="bg-white rounded-2xl shadow p-6">
          <h3 class="text-lg font-semibold text-gray-800 mb-4">Skills</h3>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1 bg-indigo-100 text-indigo-700 rounded-full text-sm">Vue.js</span>
            <span class="px-3 py-1 bg-indigo-100 text-indigo-700 rounded-full text-sm">React</span>
            <span class="px-3 py-1 bg-indigo-100 text-indigo-700 rounded-full text-sm">Node.js</span>
            <span class="px-3 py-1 bg-indigo-100 text-indigo-700 rounded-full text-sm">MySQL</span>
            <span class="px-3 py-1 bg-indigo-100 text-indigo-700 rounded-full text-sm">Tailwind CSS</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// You can later fetch user data from your backend / store
</script>

<style scoped>
.profile-container {
  min-height: calc(100vh - 100px);
}
</style>
