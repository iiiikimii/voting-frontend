<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard > Poll > Edit
          </h3>
        </div>
      </div>
      
      <div class="form-container">
        <form @submit.prevent="store()">
          <div class="alert alert-danger" v-if="error">
            {{ errorMessage }}
          </div>
          
          <div class="form-field">
            <label>Polling Title / Question</label>
            <input 
              type="text" 
              v-model="title" 
              placeholder="Enter poll title"
              required
            />
          </div>

          <div class="form-field">
            <label>Description</label>
            <textarea 
              v-model="description" 
              placeholder="Enter poll description"
              rows="4"
              required
            ></textarea>
          </div>

          <div class="form-field">
            <label>Deadline</label>
            <input 
              type="datetime-local" 
              v-model="deadline" 
              required
              :min="minDate"
            />
          </div>

          <div class="form-field">
            <label>Choices</label>
            <div class="choices-container">
              <div 
                v-for="(choice, index) in choices" 
                :key="index"
                class="choice-input-group"
              >
                <input
                  type="text"
                  v-model="choice.value"
                  :placeholder="`Choice ${index + 1}`"
                  required
                />
                <button 
                  type="button" 
                  class="btn btn-danger btn-sm remove-btn"
                  @click="removeChoice(index)"
                  v-if="choices.length > 2"
                  title="Remove choice"
                >
                  ×
                </button>
              </div>
              <button 
                type="button" 
                class="btn btn-secondary btn-sm add-choice-btn"
                @click="addChoice"
              >
                + Add Choice
              </button>
            </div>
          </div>

          <div class="form-actions">
            <router-link to="/dashboard/poll" class="btn btn-secondary">
              Back
            </router-link>
            <button 
              type="submit" 
              class="btn btn-primary"
              :disabled="loading"
            >
              <span v-if="!loading">Update Poll</span>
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
      .get(`/poll/${id}`)
      .then((res) => {
        if (res.data.success && res.data.data) {
          const poll = res.data.data;
          this.title = poll.title;
          this.description = poll.description;
          this.deadline = this.formatDateTimeLocal(poll.deadline);
          
          // Load choices
          if (poll.choices && Array.isArray(poll.choices)) {
            this.choices = poll.choices.map(choice => ({
              value: choice.choice || choice
            }));
          }
        }
      })
      .catch((err) => {
        console.error('Error loading poll:', err);
        this.error = true;
        this.errorMessage = 'Failed to load poll data';
      });
  },
  data() {
    return {
      title: "",
      description: "",
      deadline: "",
      choices: [],
      error: false,
      errorMessage: "",
      loading: false
    };
  },
  computed: {
    minDate() {
      const now = new Date();
      now.setMinutes(now.getMinutes() - now.getTimezoneOffset());
      return now.toISOString().slice(0, 16);
    }
  },
  methods: {
    formatDateTimeLocal(dateString) {
      if (!dateString) return '';
      const date = new Date(dateString);
      date.setMinutes(date.getMinutes() - date.getTimezoneOffset());
      return date.toISOString().slice(0, 16);
    },
    addChoice() {
      this.choices.push({ value: "" });
    },
    removeChoice(index) {
      if (this.choices.length > 2) {
        this.choices.splice(index, 1);
      }
    },
    store() {
      this.loading = true;
      this.error = false;

      // Validate choices
      const validChoices = this.choices
        .map(c => c.value.trim())
        .filter(c => c !== '');

      if (validChoices.length < 2) {
        this.error = true;
        this.errorMessage = "Please provide at least 2 choices";
        this.loading = false;
        return;
      }

      // Format deadline for backend
      let deadlineDate = this.deadline;
      if (deadlineDate && !deadlineDate.includes('T')) {
        deadlineDate = new Date(deadlineDate).toISOString();
      }

      let token = localStorage.getItem("token");
      this.$axios.defaults.headers.common = {
        Authorization: `Bearer ${token}`,
      };

      this.$axios
        .put(`/v1/poll/${this.$route.params.id}`, {
          title: this.title,
          description: this.description,
          deadline: deadlineDate
        })
        .then((res) => {
          if (res.data.success) {
            this.$router.push("/dashboard/poll");
          }
        })
        .catch((err) => {
          this.error = true;
          this.loading = false;
          this.errorMessage = err.response?.data?.message || 'Failed to update poll';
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
  max-width: 800px;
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

.choices-container {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.choice-input-group {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.choice-input-group input {
  flex: 1;
}

.remove-btn {
  width: 40px;
  height: 40px;
  padding: 0;
  font-size: 1.5rem;
  line-height: 1;
  border-radius: 8px;
  flex-shrink: 0;
}

.add-choice-btn {
  align-self: flex-start;
  margin-top: 0.5rem;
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

textarea {
  resize: vertical;
  min-height: 100px;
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
