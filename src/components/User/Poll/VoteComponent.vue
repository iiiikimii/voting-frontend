<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Poll Details
          </h3>
        </div>
      </div>
      
      <div v-if="error" class="alert alert-danger">
        {{ errorMessage }}
      </div>
      
      <div v-if="loading" class="loading-container">
        <div class="spinner"></div>
        <p class="text-secondary">Loading poll...</p>
      </div>
      
      <div v-else-if="title" class="poll-vote-container">
        <div class="poll-header">
          <h2 class="poll-title">{{ title }}</h2>
          <div class="poll-meta">
            <span class="deadline-text">
              <strong>Deadline:</strong> {{ formatDate(deadline) }}
            </span>
            <div class="badges">
              <span :class="is_past ? 'badge badge-danger' : 'badge badge-success'">
                {{ is_past ? 'Expired' : 'Active' }}
              </span>
              <span :class="is_voted ? 'badge badge-success' : 'badge badge-warning'">
                {{ is_voted ? 'Voted ✓' : 'Not Voted' }}
              </span>
            </div>
          </div>
        </div>
        
        <div class="choices-section">
          <h3 class="choices-title">Select your choice:</h3>
          <div class="choices-list">
            <div 
              v-for="choice in choices" 
              :key="choice.choice_id || choice.id"
              class="choice-card"
              :class="{ 'disabled': is_past || is_voted }"
            >
              <button 
                type="button" 
                class="choice-button"
                :class="{ 
                  'btn-primary': !is_voted && !is_past,
                  'btn-secondary': is_past || is_voted 
                }"
                @click="vote(choice.choice_id || choice.id)"
                :disabled="is_past || is_voted"
              >
                <span class="choice-text">{{ choice.choice }}</span>
                <span v-if="choice.votes !== undefined" class="vote-count">
                  {{ choice.votes }} {{ choice.votes === 1 ? 'vote' : 'votes' }}
                </span>
              </button>
            </div>
          </div>
        </div>
        
        <div class="action-footer">
          <router-link to="/user" class="btn btn-secondary">
            ← Back to Dashboard
          </router-link>
        </div>
      </div>
      
      <div v-else class="empty-state">
        <p class="text-muted">Poll not found</p>
      </div>
    </section>
  </main>
</template>

<script>
export default {
  name: 'VoteComponent',
  mounted() {
    let token = localStorage.getItem("token");

    if (!token) {
      return this.$router.push("/login");
    }
    
    const id = this.$route.params.id;
    this.loadPoll(id);
  },
  data() {
    return {
      title: '',
      description: '',
      deadline: '',
      is_past: false,
      is_voted: false,
      choices: [],
      error: false,
      errorMessage: '',
      loading: true
    };
  },
  methods: {
    loadPoll(id) {
      this.loading = true;
      this.error = false;
      
      this.$axios.get(`/poll/${id}`)
        .then((res) => {
          if (res.data.success && res.data.data) {
            const poll = res.data.data;
            this.title = poll.title;
            this.description = poll.description;
            this.deadline = poll.deadline;
            this.is_past = poll.is_past !== undefined ? poll.is_past : this.checkIfPast(poll.deadline);
            this.is_voted = poll.is_voted !== undefined ? poll.is_voted : false;
            
            // Handle both results format and choices format
            if (poll.results && Array.isArray(poll.results)) {
              this.choices = poll.results;
            } else if (poll.choices && Array.isArray(poll.choices)) {
              this.choices = poll.choices.map(c => ({
                choice_id: c.id,
                choice: c.choice,
                votes: 0
              }));
            }
          }
          this.loading = false;
        })
        .catch((err) => {
          console.error('Error loading poll:', err);
          this.error = true;
          this.loading = false;
          this.errorMessage = err.response?.data?.message || 'Failed to load poll';
        });
    },
    checkIfPast(deadline) {
      if (!deadline) return false;
      const now = new Date();
      const deadlineDate = new Date(deadline);
      return now > deadlineDate;
    },
    formatDate(dateString) {
      if (!dateString) return 'N/A';
      const date = new Date(dateString);
      return date.toLocaleDateString('en-US', { 
        year: 'numeric', 
        month: 'long', 
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    },
    vote(choice_id) {
      if (this.is_past || this.is_voted) return;
      
      const poll_id = this.$route.params.id;
      
      this.$axios.post(`/poll/${poll_id}/vote/${choice_id}`)
        .then((res) => {
          if (res.data.success) {
            this.is_voted = true;
            // Reload poll to get updated vote counts
            this.loadPoll(poll_id);
            
            // Show success message
            setTimeout(() => {
              this.$router.push('/user');
            }, 2000);
          }
        })
        .catch(err => {
          this.error = true;
          this.errorMessage = err.response?.data?.message || 'Failed to submit vote';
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

.loading-container {
  text-align: center;
  padding: 3rem;
}

.poll-vote-container {
  padding: 2rem;
}

.poll-header {
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 2px solid var(--border-light);
}

.poll-title {
  font-size: 2rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 1rem;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.poll-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.deadline-text {
  color: var(--text-secondary);
  font-size: 0.875rem;
}

.badges {
  display: flex;
  gap: 0.5rem;
}

.choices-section {
  margin: 2rem 0;
}

.choices-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 1.5rem;
}

.choices-list {
  display: grid;
  gap: 1rem;
}

.choice-card {
  transition: all var(--transition-normal);
}

.choice-card.disabled {
  opacity: 0.6;
}

.choice-button {
  width: 100%;
  padding: 1.25rem 1.5rem;
  border: 2px solid var(--border-light);
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-fast);
  display: flex;
  justify-content: space-between;
  align-items: center;
  text-align: left;
}

.choice-button:not(:disabled):hover {
  transform: translateX(8px);
  box-shadow: var(--shadow-lg);
}

.choice-button:disabled {
  cursor: not-allowed;
}

.choice-text {
  flex: 1;
}

.vote-count {
  font-size: 0.875rem;
  font-weight: 500;
  opacity: 0.8;
  margin-left: 1rem;
}

.action-footer {
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border-light);
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: var(--text-muted);
}

@media (max-width: 768px) {
  .poll-meta {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .choice-button {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .vote-count {
    margin-left: 0;
    margin-top: 0.5rem;
  }
}
</style>
