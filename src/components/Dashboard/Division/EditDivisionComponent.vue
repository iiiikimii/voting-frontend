<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard > Division > Edit
          </h3>
        </div>
      </div>
      
      <div class="form-container">
        <form @submit.prevent="update()">
          <div class="alert alert-danger" v-if="error">
            {{ errorMessage }}
          </div>
          
          <div class="form-field">
            <label>Division Name</label>
            <input 
              type="text" 
              v-model="divisionName" 
              placeholder="Enter division name"
              required
            />
          </div>

          <div class="form-actions">
            <router-link to="/dashboard/division" class="btn btn-secondary">
              Back
            </router-link>
            <button 
              type="submit" 
              class="btn btn-primary"
              :disabled="loading"
            >
              <span v-if="!loading">Update Division</span>
              <span v-else class="spinner-small"></span>
            </button>
          </div>
        </form>
      </div>
    </section>
  </main>
</template>
    
<script>
export default {
  mounted() {
    let token = localStorage.getItem("token");

    if (!token) {
      return this.$router.push("/login");
    }

    let id = this.$route.params.id;
    this.$axios.defaults.headers.common = { Authorization: `Bearer ${token}` };
    this.$axios
      .get(`/v1/division/${id}`)
      .then((res) => {
        this.divisionName = res.data.data.name;
      })
      .catch((err) => {
        console.log(err);
        this.error = true;
        this.errorMessage = 'Failed to load division';
      });
  },
  data() {
    return {
      divisionName: '',
      error: false,
      errorMessage: '',
      loading: false
    };
  },
  methods: {
    update() {
      this.loading = true;
      this.error = false;
      
      let token = localStorage.getItem("token");
      let id = this.$route.params.id;
      this.$axios.defaults.headers.common = { Authorization: `Bearer ${token}` };

      this.$axios.put('/v1/division/'+ id, {
          name: this.divisionName,
      }).then(() => {
          this.$router.push('/dashboard/division')
      }).catch(err => {
          this.error = true;
          this.loading = false;
          this.errorMessage = err.response?.data?.message || 'Failed to update division';
      });
    },
  },
};
</script>

<style scoped>
.section-header {
  padding: 2rem;
  border-bottom: 1px solid var(--border-light);
}

.section-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-primary);
  margin: 0;
}

.title-accent {
  width: 4px;
  height: 28px;
  background: var(--gradient-primary);
  border-radius: 2px;
}

.form-container {
  padding: 2rem;
  display: flex;
  justify-content: center;
}

form {
  width: 100%;
  max-width: 600px;
  background: var(--bg-primary);
  border-radius: 16px;
  padding: 2rem;
  box-shadow: var(--shadow-md);
  border: 1px solid var(--border-light);
}

.form-field {
  margin-bottom: 1.5rem;
}

.form-field label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: var(--text-primary);
  font-size: 0.875rem;
}

.form-field input,
.form-field select,
.form-field textarea {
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

.form-field input:focus,
.form-field select:focus,
.form-field textarea:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.form-actions {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border-light);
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

@media (max-width: 768px) {
  .form-container {
    padding: 1rem;
  }
  
  form {
    padding: 1.5rem;
  }
  
  .form-actions {
    flex-direction: column-reverse;
  }
  
  .form-actions .btn {
    width: 100%;
  }
}
</style>
