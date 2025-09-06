<template>
  <header class="app-header">
    <div class="header-content">
      <div class="header-left">
        <h1 class="app-logo" @click="navigateHome">SynergySphere</h1>
        <nav class="main-nav">
          <router-link to="/dashboard" class="nav-link">Dashboard</router-link>
          <router-link to="/projects" class="nav-link">Projects</router-link>
          <router-link to="/kanban" class="nav-link">Kanban</router-link>
          <router-link to="/team" class="nav-link">Team</router-link>
          <router-link to="/reports" class="nav-link">Reports</router-link>
        </nav>
      </div>
      
      <div class="header-right">
        <div class="user-menu" @click="toggleUserMenu">
          <div class="user-avatar">P</div>
          <span class="user-name">Prasanth K</span>
          <div v-if="showUserMenu" class="user-dropdown">
            <a href="#" class="dropdown-item">Profile</a>
            <a href="#" class="dropdown-item">Settings</a>
            <hr class="dropdown-divider">
            <a href="#" @click="logout" class="dropdown-item">Logout</a>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const showUserMenu = ref(false)

const navigateHome = () => {
  router.push('/dashboard')
}

const toggleUserMenu = () => {
  showUserMenu.value = !showUserMenu.value
}

const logout = () => {
  localStorage.removeItem('user')
  localStorage.removeItem('authToken')
  router.push('/login')
}
</script>

<style scoped>
.app-header {
  background: linear-gradient(135deg, #4f46e5, #9333ea);
  position: sticky;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  width: 100%;
  padding: 0;
  margin: 0;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2.5rem;
  width: 100%;
  box-sizing: border-box;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.app-logo {
  color: #fff;
  font-size: 1.8rem;
  font-weight: 800;
  margin: 0;
  cursor: pointer;
  letter-spacing: 1px;
  transition: transform 0.2s ease;
}

.app-logo:hover {
  transform: scale(1.05);
}

.main-nav {
  display: flex;
  gap: 1.25rem;
}

.nav-link {
  color: rgba(255, 255, 255, 0.85);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.95rem;
  padding: 0.6rem 1rem;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.nav-link:hover,
.nav-link.router-link-active {
  color: #fff;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(6px);
}

.user-menu {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  cursor: pointer;
  position: relative;
  padding: 0.5rem 1rem;
  border-radius: 10px;
  transition: background 0.25s ease;
}

.user-menu:hover {
  background: rgba(255, 255, 255, 0.15);
}

.user-avatar {
  width: 42px;
  height: 42px;
  background: linear-gradient(135deg, #a78bfa, #6366f1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 700;
  font-size: 1rem;
  border: 2px solid rgba(255, 255, 255, 0.4);
  box-shadow: 0 2px 6px rgba(0,0,0,0.2);
}

.user-name {
  color: #fff;
  font-weight: 500;
  font-size: 0.95rem;
}

.user-dropdown {
  position: absolute;
  top: 110%;
  right: 0;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.2);
  min-width: 170px;
  margin-top: 0.5rem;
  overflow: hidden;
  animation: fadeIn 0.2s ease-in-out;
}

.dropdown-item {
  display: block;
  padding: 0.9rem 1.2rem;
  color: #374151;
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 500;
  transition: background 0.2s ease, padding-left 0.2s ease;
}

.dropdown-item:hover {
  background: #f9fafb;
  padding-left: 1.5rem;
}

.dropdown-divider {
  margin: 0;
  border: none;
  height: 1px;
  background: #e5e7eb;
}

/* Dropdown Animation */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive */
@media (max-width: 768px) {
  .header-content {
    padding: 0.8rem 1rem;
  }
  
  .main-nav {
    display: none;
  }

  .app-logo {
    font-size: 1.5rem;
  }

  .user-name {
    display: none;
  }
}

</style>
