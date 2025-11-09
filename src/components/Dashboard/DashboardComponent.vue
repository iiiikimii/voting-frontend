<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard
          </h3>
          <p class="text-muted text-small">Overview of all active polls</p>
        </div>
        <div class="header-right">
          <router-link to="/dashboard/poll/create" class="btn btn-primary">
            <span>+</span> Create New Poll
          </router-link>
        </div>
      </div>
      
      <div v-if="loading" class="loading-container">
        <div class="spinner"></div>
        <p class="text-secondary">Loading polls...</p>
      </div>
      
      <div v-else-if="data.length === 0" class="empty-state">
        <div class="empty-icon">📊</div>
        <p class="text-muted">No polls available. Create your first poll!</p>
        <router-link to="/dashboard/poll/create" class="btn btn-primary mt-3">
          Create New Poll
        </router-link>
      </div>
      
      <div v-else class="polls-grid">
        <div 
          class="poll-card fade-in-up" 
          v-for="(item, index) in data" 
          :key="item.id"
          :style="{ animationDelay: `${index * 0.1}s` }"
          @click="show(item.id)"
        >
          <div class="poll-card-header">
            <h4 class="poll-title">{{ item.title }}</h4>
            <span :class="getStatusClass(item.deadline)" class="status-badge">
              {{ getStatus(item.deadline) }}
            </span>
          </div>
          
          <div class="poll-card-body">
            <p class="poll-description">{{ item.description }}</p>
            
            <div class="poll-meta">
              <span class="deadline-info">
                <strong>Deadline:</strong> {{ formatDate(item.deadline) }}
              </span>
            </div>
            
            <div v-if="item.results && item.results.length > 0" class="poll-results">
              <div 
                class="result-item"
                v-for="result in item.results.slice(0, 3)" 
                :key="result.choice_id || result.id"
              >
                <div class="result-header">
                  <span class="choice-name">{{ result.choice || result.choice_name }}</span>
                  <span class="vote-count">{{ result.count || result.votes || 0 }} votes</span>
                </div>
                <div class="progress-wrapper">
                  <div class="progress-bar">
                    <div 
                      class="progress-fill" 
                      :style="{ width: `${result.point || 0}%` }"
                    ></div>
                  </div>
                  <span class="progress-percent">{{ (result.point || 0).toFixed(1) }}%</span>
                </div>
              </div>
            </div>
          </div>
          
          <div class="poll-card-footer">
            <button class="btn btn-primary btn-sm">
              View Details →
            </button>
          </div>
        </div>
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

    this.loadPolls();
  },
  data() {
    return {
      data: [],
      loading: true
    };
  },
  methods: {
    loadPolls() {
      this.loading = true;
      this.$axios.defaults.headers.common = { 
        Authorization: `Bearer ${localStorage.getItem("token")}` 
      };
      
      this.$axios
        .get("/poll")
        .then((res) => {
          if (res.data.success) {
            this.data = res.data.data || [];
            // Process results - calculate percentages if needed
            this.data.forEach(poll => {
              if (poll.results && Array.isArray(poll.results) && poll.results.length > 0) {
                // Calculate total votes
                const totalVotes = poll.results.reduce((sum, result) => {
                  return sum + (result.count || result.votes || 0);
                }, 0);

                // Update percentages if not already calculated
                poll.results.forEach(result => {
                  if (!result.point && totalVotes > 0) {
                    const votes = result.count || result.votes || 0;
                    result.point = parseFloat(((votes / totalVotes) * 100).toFixed(1));
                  } else if (!result.point) {
                    result.point = 0;
                  }
                  // Ensure count is set
                  if (!result.count && result.votes !== undefined) {
                    result.count = result.votes;
                  }
                });
              } else if (poll.choices && Array.isArray(poll.choices) && poll.choices.length > 0) {
                // If no results, create empty results array
                poll.results = poll.choices.map(choice => ({
                  choice_id: choice.id,
                  choice: choice.choice || choice.name,
                  count: 0,
                  votes: 0,
                  point: 0
                }));
              }
            });
          }
          this.loading = false;
        })
        .catch((err) => {
          console.error('Error loading polls:', err);
          this.loading = false;
        });
    },
    show(id) {
      this.$router.push(`/dashboard/poll/show/${id}`);
    },
    formatDate(dateString) {
      if (!dateString) return 'N/A';
      const date = new Date(dateString);
      return date.toLocaleDateString('en-US', { 
        year: 'numeric', 
        month: 'short', 
        day: 'numeric' 
      });
    },
    getStatus(deadline) {
      if (!deadline) return 'Unknown';
      const now = new Date();
      const deadlineDate = new Date(deadline);
      return now > deadlineDate ? 'Expired' : 'Active';
    },
    getStatusClass(deadline) {
      if (!deadline) return 'badge';
      const now = new Date();
      const deadlineDate = new Date(deadline);
      return now > deadlineDate ? 'badge-danger' : 'badge-success';
    }
  }
};
</script>

<style scoped>
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 2rem;
  border-bottom: 1px solid var(--border-light);
  margin-bottom: 2rem;
}

.section-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-primary);
  margin: 0 0 0.5rem 0;
}

.title-accent {
  width: 4px;
  height: 28px;
  background: var(--gradient-primary);
  border-radius: 2px;
}

.text-small {
  font-size: 0.875rem;
  color: var(--text-secondary);
  margin: 0;
}

.header-right {
  margin-top: 0.5rem;
}

.loading-container {
  text-align: center;
  padding: 4rem 2rem;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  opacity: 0.5;
}

.polls-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 1.5rem;
  padding: 0 2rem 2rem 2rem;
}

.poll-card {
  background: var(--bg-primary);
  border: 1px solid var(--border-light);
  border-radius: 16px;
  padding: 1.5rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  display: flex;
  flex-direction: column;
  box-shadow: var(--shadow-md);
  animation: fadeInUp 0.5s ease backwards;
}

.poll-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-xl);
  border-color: var(--primary-color);
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.poll-card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
  gap: 1rem;
}

.poll-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-primary);
  margin: 0;
  flex: 1;
  line-height: 1.4;
}

.status-badge {
  flex-shrink: 0;
  padding: 0.25rem 0.75rem;
  border-radius: 12px;
}

.poll-card-body {
  flex: 1;
  margin-bottom: 1rem;
}

.poll-description {
  color: var(--text-secondary);
  font-size: 0.875rem;
  margin-bottom: 1rem;
  line-height: 1.6;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.poll-meta {
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid var(--border-light);
}

.deadline-info {
  font-size: 0.875rem;
  color: var(--text-secondary);
}

.deadline-info strong {
  color: var(--text-primary);
  font-weight: 600;
}

.poll-results {
  margin-top: 1rem;
}

.result-item {
  margin-bottom: 1rem;
}

.result-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
}

.choice-name {
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-primary);
}

.vote-count {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.progress-wrapper {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.progress-bar {
  flex: 1;
  height: 8px;
  background: var(--bg-secondary);
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: var(--gradient-primary);
  border-radius: 4px;
  transition: width 0.5s ease;
}

.progress-percent {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--primary-color);
  min-width: 40px;
  text-align: right;
}

.poll-card-footer {
  padding-top: 1rem;
  border-top: 1px solid var(--border-light);
  margin-top: auto;
}

@media (max-width: 768px) {
  .polls-grid {
    grid-template-columns: 1fr;
    padding: 0 1rem 1rem 1rem;
  }
  
  .section-header {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>