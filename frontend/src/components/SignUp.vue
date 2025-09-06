<template>
  <div class="signup-container">
    <div class="signup-card">
      <div class="signup-header">
        <h1 class="signup-title">Create Account</h1>
        <p class="signup-subtitle">Sign up for your project management account</p>
      </div>

      <form @submit.prevent="handleSignUp" class="signup-form">
        <div class="form-group">
          <label for="name" class="form-label">Name : </label>
          <input
            id="name"
            v-model="signUpForm.name"
            type="text"
            class="form-input"
            placeholder="Enter your name"
            required
          />
        </div>

         <div class="form-group">
          <label for="role" class="form-label">Role : </label>
          <input
            id="role"
            v-model="signUpForm.role"
            type="text"
            class="form-input"
            placeholder="Enter your Assigned Role "
            required
          />
        </div>


        <div class="form-group">
          <label for="email" class="form-label">Email : </label>
          <input
            id="email"
            v-model="signUpForm.email"
            type="email"
            class="form-input"
            placeholder="Enter your email"
            required
          />
        </div>

        <div class="form-group">
          <label for="password" class="form-label">Password :   </label>
          <input
            id="password"
            v-model="signUpForm.password"
            type="password"
            class="form-input"
            placeholder="Create a password"
            required
          />
        </div>

        

        <button type="submit" class="signup-btn" :disabled="isLoading">
          <span v-if="isLoading" class="loading-spinner"></span>
          {{ isLoading ? 'Signing up...' : 'Sign Up' }}
        </button>
      </form>

      <div class="signup-footer">
        <p>Already have an account? <a href="#" @click="switchToLogin">Sign in</a></p>
      </div>
    </div>

    <div class="signup-illustration">
      <img src="/assets/login-illustration.png" alt="Project Management" />
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const isLoading = ref(false)

const signUpForm = reactive({
  name: '',
  email: '',
  password: ''
})

const handleSignUp = async () => {
  isLoading.value = true
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1000))

    if (signUpForm.name && signUpForm.email && signUpForm.password) {
      // Store user session (for demo)
      localStorage.setItem('user', JSON.stringify({
        email: signUpForm.email,
        name: signUpForm.name,
        id: Date.now()
      }))
      // Redirect to dashboard
      router.push('/dashboard')
    } else {
      alert('Please fill all fields')
    }
  } catch (error) {
    console.error('Sign up error:', error)
    alert('Sign up failed. Please try again.')
  } finally {
    isLoading.value = false
  }
}

const switchToLogin = () => {
  // Navigate to login page or show login form
  router.push('/login')
}
</script>

<style scoped>


.signup-container {
     
  display: flex;
  flex-direction : row-reverse ;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.signup-card {
    border-radius : 10px ; 
  flex: 1;
  max-width: 500px;
  background: white;
  padding: 3rem 2rem;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.1);
}

.signup-header {
  text-align: center;
  margin-bottom: 2rem;
}

.signup-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 0.5rem;
}

.signup-subtitle {
  color: #6b7280;
  font-size: 1.1rem;
}

.signup-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-label {
  font-weight: 600;
  color: #374151;
  font-size: 0.9rem;
}

.form-input {
  padding: 0.875rem 1rem;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.2s ease;
}

.form-input:focus {
  outline: none;
  border-color: #4f46e5;
  box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.1);
}

.signup-btn {
  background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
  color: white;
  border: none;
  padding: 1rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.signup-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(79, 70, 229, 0.3);
}

.signup-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.loading-spinner {
  width: 1rem;
  height: 1rem;
  border: 2px solid transparent;
  border-top: 2px solid white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.signup-footer {
  text-align: center;
  margin-top: 2rem;
  color: #6b7280;
}

.signup-footer a {
  color: #4f46e5;
  text-decoration: none;
  font-weight: 500;
}

.signup-footer a:hover {
  text-decoration: underline;
}

.signup-illustration {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.signup-illustration img {
  max-width: 100%;
  height: auto;
  max-height: 600px;
}

@media (max-width: 768px) {
  .signup-container {
    flex-direction: column;
  }
  
  .signup-card {
    max-width: 100%;

    padding: 2rem 1rem;
  }
  
  .signup-illustration {
    display: none;
  }
  
  .signup-title {
    font-size: 2rem;
  }
}
</style scoped> 