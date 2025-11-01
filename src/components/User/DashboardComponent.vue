<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard
          </h3>
          <p class="text-muted text-small">View and vote on active polls</p>
        </div>
      </div>
      
      <div v-if="error" class="alert alert-danger">
        {{ errorMessage }}
      </div>
      
      <div v-if="loading" class="loading-container">
        <div class="spinner"></div>
        <p class="text-secondary">Loading polls...</p>
      </div>
      
      <div v-else-if="data.length === 0" class="empty-state">
        <div class="empty-icon">📊</div>
        <p class="text-muted">No polls available at the moment.</p>
      </div>
      
      <div v-else class="polls-grid">
        <div 
          class="poll-card" 
          v-for="item in data" 
          :key="item.id"
          :class="{ 'expired': isPast(item.deadline) }"
          @click="show(item.id, isPast(item.deadline))"
        >
          <div class="poll-card-header">
            <h4 class="poll-title">{{ item.title }}</h4>
            <div class="poll-badges">
              <span :class="isPast(item.deadline) ? 'badge badge-danger' : 'badge badge-success'">
                {{ isPast(item.deadline) ? 'Expired' : 'Active' }}
              </span>
            </div>
          </div>
          
          <div class="poll-card-body">
            <p class="poll-description">{{ item.description }}</p>
            <div class="poll-meta">
              <span class="deadline-info">
                <strong>Deadline:</strong> {{ formatDate(item.deadline) }}
              </span>
            </div>
            
            <div v-if="getChoices(item).length > 0" class="poll-choices-preview">
              <p class="choices-label">Choices:</p>
              <ul class="choices-preview-list">
                <li v-for="(choice, idx) in getChoices(item).slice(0, 3)" :key="idx">
                  {{ choice.choice || choice }}
                </li>
                <li v-if="getChoices(item).length > 3" class="more-choices">
                  +{{ getChoices(item).length - 3 }} more
                </li>
              </ul>
            </div>
          </div>
          
          <div class="poll-card-footer">
            <button class="btn btn-primary btn-sm">
              {{ isPast(item.deadline) ? 'View Results' : 'Vote Now' }}
            </button>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script>
export default {
  name: 'UserDashboardComponent',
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
      error: false,
      errorMessage: '',
      loading: true
    };
  },
  methods: {
    loadPolls() {
      this.loading = true;
      this.error = false;
      
      this.$axios.get("/poll")
        .then((res) => {
          if (res.data.success) {
            this.data = res.data.data || [];
          }
          this.loading = false;
        })
        .catch((err) => {
          console.error('Error loading polls:', err);
          this.error = true;
          this.loading = false;
          this.errorMessage = err.response?.data?.message || 'Failed to load polls';
        });
    },
    getChoices(item) {
      if (item.choices && Array.isArray(item.choices)) {
        return item.choices;
      } else if (item.option && Array.isArray(item.option)) {
        return item.option;
      }
      return [];
    },
    isPast(deadline) {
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
        month: 'short', 
        day: 'numeric' 
      });
    },
    show(id, isPast) {
      if (isPast) {
        this.errorMessage = 'This poll has ended!';
        this.error = true;
        setTimeout(() => {
          this.error = false;
        }, 3000);
        return false;
      }

      return this.$router.push(`/user/poll/${id}`);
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
  margin: 0 0 0.5rem 0;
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
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.5rem;
  padding: 1.5rem;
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
}

.poll-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-xl);
  border-color: var(--primary-color);
}

.poll-card.expired {
  opacity: 0.7;
}

.poll-card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.poll-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-primary);
  margin: 0;
  flex: 1;
}

.poll-badges {
  display: flex;
  gap: 0.5rem;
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
}

.deadline-info {
  font-size: 0.875rem;
  color: var(--text-muted);
}

.choices-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-secondary);
  margin-bottom: 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.choices-preview-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.choices-preview-list li {
  font-size: 0.875rem;
  color: var(--text-secondary);
  padding: 0.25rem 0;
}

.choices-preview-list li:before {
  content: "• ";
  color: var(--primary-color);
  font-weight: bold;
  margin-right: 0.5rem;
}

.choices-preview-list li.more-choices {
  color: var(--text-muted);
  font-style: italic;
}

.poll-card-footer {
  padding-top: 1rem;
  border-top: 1px solid var(--border-light);
}

@media (max-width: 768px) {
  .polls-grid {
    grid-template-columns: 1fr;
    padding: 1rem;
  }
}
</style>
