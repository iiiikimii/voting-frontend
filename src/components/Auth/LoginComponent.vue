<template>
  <div class="login-container">
    <form class="login-form fade-in" @submit.prevent="login()">
      <div class="login-header">
        <h1 class="text-primary">KimChoice</h1>
        <p class="text-secondary">Sign In to continue</p>
      </div>
      
      <div class="alert alert-danger slide-in-right" v-if="error === true">
        {{ errorMessage }}
      </div>
      
      <div class="form-field">
        <input 
          type="text" 
          v-model="username" 
          placeholder="Username" 
          required
          autocomplete="username"
        >
      </div>
      
      <div class="form-field">
        <input 
          type="password" 
          v-model="password" 
          placeholder="Password" 
          required
          autocomplete="current-password"
        >
      </div>
      
      <div class="form-field">
        <button type="submit" class="btn btn-primary w-100" :disabled="loading">
          <span v-if="!loading">Sign In</span>
          <span v-else class="spinner-small"></span>
        </button>
      </div>
      
      <div class="form-footer">
        <span class="text-muted">- or -</span>
        <a href="#" class="text-primary">Forgot Password?</a>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'LoginComponent',
  mounted() {
    let token = localStorage.getItem('token');
    if (token) {
      return this.$router.push('/dashboard');
    }
  },
  data() {
    return {
      username: '',
      password: '',
      error: false,
      errorMessage: '',
      loading: false
    }
  },
  methods: {
    login() {
      this.loading = true;
      this.error = false;
      
      this.$axios.post('/auth/login', {
        username: this.username,
        password: this.password
      })
      .then(res => {
        if (res.data.success && res.data.data.token) {
          const token = res.data.data.token;
          localStorage.setItem('token', token);
          localStorage.setItem('role', res.data.data.user.role);
          
          // Get user profile
          this.$axios.post('/auth/me')
            .then((meRes) => {
              if (meRes.data.success) {
                localStorage.setItem('role', meRes.data.data.role);
              }
              // Force navbar refresh
              window.dispatchEvent(new Event('auth-changed'));
              // Navigate based on role
              const role = res.data.data.user.role;
              if (role === 'admin') {
                this.$router.push('/dashboard');
              } else {
                this.$router.push('/user');
              }
            })
            .catch((err) => {
              console.error('Error getting user profile:', err);
              // Still proceed with navigation
              window.dispatchEvent(new Event('auth-changed'));
              const role = res.data.data.user.role;
              if (role === 'admin') {
                this.$router.push('/dashboard');
              } else {
                this.$router.push('/user');
              }
            });
        }
      })
      .catch(err => {
        this.error = true;
        this.loading = false;
        this.errorMessage = err.response && err.response.data 
          ? err.response.data.message 
          : 'Login failed. Please try again.';
      });
    }
  }
}
</script>

<style scoped>
.login-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  background: var(--page-bg);
}

.login-form {
  width: 100%;
  max-width: 450px;
  background: var(--bg-primary);
  border-radius: 16px;
  padding: 2.5rem;
  box-shadow: var(--shadow-xl);
  border: 1px solid var(--border-light);
  animation: fadeInUp 0.6s ease;
}

.login-header {
  text-align: center;
  margin-bottom: 2rem;
}

.login-header h1 {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.login-header p {
  font-size: 0.875rem;
  color: var(--text-secondary);
}

.form-footer {
  text-align: center;
  margin-top: 1.5rem;
}

.form-footer a {
  display: block;
  margin-top: 0.5rem;
  text-decoration: none;
  transition: color var(--transition-fast);
}

.form-footer a:hover {
  color: var(--primary-dark);
}

.form-field {
  margin-bottom: 1.5rem;
}

.form-field input {
  width: 100%;
  padding: 0.875rem 1rem;
  border: 2px solid var(--border-color);
  border-radius: 10px;
  font-family: 'Sora', sans-serif;
  font-size: 0.875rem;
  transition: all var(--transition-fast);
  background: var(--bg-primary);
  color: var(--text-primary);
}

.form-field input:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.form-field input::placeholder {
  color: var(--text-muted);
}

.spinner-small {
  display: inline-block;
  width: 16px;
  height: 16px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top: 2px solid white;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

input:disabled,
button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
