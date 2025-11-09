<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard > Poll > Create
          </h3>
        </div>
      </div>
      
      <div class="form-container">
        <form @submit.prevent="store()">
          <div class="alert alert-danger" v-if="error">
            {{ errorMessage }}
          </div>
          
          <div class="alert alert-success" v-if="success">
            Poll created successfully! Redirecting...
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
              rows="3"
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
              <span v-if="!loading">Create Poll</span>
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
  name: 'StorePollComponent',
  mounted() {
    let token = localStorage.getItem("token");

    if (!token) {
      return this.$router.push("/login");
    }

    // Initialize with 2 choices
    if (this.choices.length === 0) {
      this.addChoice();
      this.addChoice();
    }
  },
  data() {
    return {
      title: "",
      description: "",
      deadline: "",
      choices: [],
      error: false,
      errorMessage: "",
      success: false,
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
    addChoice() {
      this.choices.push({ value: "" });
    },
    removeChoice(index) {
      if (this.choices.length > 2) {
        this.choices.splice(index, 1);
      }
    },
    store() {
      this.error = false;
      this.success = false;
      this.loading = true;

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

      const data = {
        title: this.title,
        description: this.description,
        deadline: deadlineDate,
        choices: validChoices
      };

      this.$axios
        .post("/poll", data)
        .then((res) => {
          if (res.data.success) {
            this.success = true;
            setTimeout(() => {
              this.$router.push("/dashboard/poll");
            }, 1500);
          }
        })
        .catch((err) => {
          this.error = true;
          this.loading = false;
          this.errorMessage = err.response?.data?.message || 'Failed to create poll';
        });
    }
  }
};
</script>

<style scoped>
.section-header {
  padding: 1.5rem;
  border-bottom: 1px solid var(--border-light);
}

.section-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--text-primary);
  margin: 0;
}

.title-accent {
  width: 4px;
  height: 24px;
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
  min-height: 80px;
}

input:disabled,
button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
