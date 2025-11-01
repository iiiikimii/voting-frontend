<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard > Poll
          </h3>
        </div>
        <div class="header-right">
          <router-link to="/dashboard/poll/create" class="btn btn-primary">
            <span>+</span> Create New Poll
          </router-link>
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
        <p class="text-muted">No polls available. Create your first poll!</p>
      </div>
      
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>No</th>
              <th>Question / Poll</th>
              <th>Choices</th>
              <th>Deadline</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, i) in data" :key="item.id" class="table-row">
              <td>{{ i + 1 }}</td>
              <td class="poll-title-cell">
                <strong>{{ item.title }}</strong>
                <p class="text-muted text-small">{{ item.description }}</p>
              </td>
              <td class="choices-cell text-start">
                <ul class="choices-list">
                  <li v-for="choice in getChoices(item)" :key="choice.id || choice">
                    {{ choice.choice || choice }}
                  </li>
                </ul>
              </td>
              <td>
                <span :class="getDeadlineClass(item.deadline)">
                  {{ formatDate(item.deadline) }}
                </span>
              </td>
              <td>
                <div class="action-buttons">
                  <button 
                    type="button" 
                    class="btn btn-primary btn-sm" 
                    @click="show(item.id)"
                    title="View Details"
                  >
                    Detail
                  </button>
                  <button 
                    type="button" 
                    class="btn btn-danger btn-sm" 
                    @click="confirmDelete(item)"
                    title="Delete Poll"
                  >
                    Delete
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      
      <!-- Delete Confirmation Modal -->
      <div v-if="showDeleteModal" class="modal-overlay" @click="cancelDelete">
        <div class="modal-content" @click.stop>
          <h3>Confirm Delete</h3>
          <p>Are you sure you want to delete "{{ itemToDelete?.title }}"?</p>
          <p class="text-muted text-small">This will move the poll to trash.</p>
          <div class="modal-actions">
            <button class="btn btn-secondary" @click="cancelDelete">Cancel</button>
            <button class="btn btn-danger" @click="remove">Delete</button>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script>
export default {
  name: 'PollComponent',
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
      loading: true,
      error: false,
      errorMessage: '',
      showDeleteModal: false,
      itemToDelete: null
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
      // Handle both old format (option array) and new format (choices array)
      if (item.choices && Array.isArray(item.choices)) {
        return item.choices;
      } else if (item.option && Array.isArray(item.option)) {
        return item.option;
      }
      return [];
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
    getDeadlineClass(deadline) {
      if (!deadline) return 'deadline-badge';
      const now = new Date();
      const deadlineDate = new Date(deadline);
      const daysUntil = Math.ceil((deadlineDate - now) / (1000 * 60 * 60 * 24));
      
      if (daysUntil < 0) {
        return 'deadline-badge expired';
      } else if (daysUntil < 3) {
        return 'deadline-badge urgent';
      } else {
        return 'deadline-badge';
      }
    },
    show(id) {
      this.$router.push(`/dashboard/poll/show/${id}`);
    },
    confirmDelete(item) {
      this.itemToDelete = item;
      this.showDeleteModal = true;
    },
    cancelDelete() {
      this.showDeleteModal = false;
      this.itemToDelete = null;
    },
    remove() {
      if (!this.itemToDelete) return;
      
      const id = this.itemToDelete.id;
      this.$axios.delete(`/poll/${id}`)
        .then(() => {
          this.showDeleteModal = false;
          this.itemToDelete = null;
          this.loadPolls(); // Reload polls
        })
        .catch(err => {
          this.error = true;
          this.errorMessage = err.response?.data?.message || 'Failed to delete poll';
          this.showDeleteModal = false;
        });
    }
  }
};
</script>

<style scoped>
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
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

.empty-state {
  text-align: center;
  padding: 3rem;
  color: var(--text-muted);
}

.table-container {
  overflow-x: auto;
}

.table-row {
  transition: all var(--transition-fast);
}

.poll-title-cell {
  max-width: 300px;
}

.poll-title-cell strong {
  display: block;
  margin-bottom: 0.25rem;
}

.text-small {
  font-size: 0.75rem;
}

.choices-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.choices-list li {
  padding: 0.25rem 0;
  color: var(--text-secondary);
  font-size: 0.875rem;
}

.choices-list li:before {
  content: "• ";
  color: var(--primary-color);
  font-weight: bold;
  margin-right: 0.5rem;
}

.deadline-badge {
  padding: 0.25rem 0.75rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 500;
  background: var(--bg-secondary);
  color: var(--text-secondary);
}

.deadline-badge.urgent {
  background: rgba(245, 158, 11, 0.1);
  color: var(--warning-color);
}

.deadline-badge.expired {
  background: rgba(239, 68, 68, 0.1);
  color: var(--danger-color);
}

.action-buttons {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.2s ease;
}

.modal-content {
  background: var(--bg-primary);
  border-radius: 16px;
  padding: 2rem;
  max-width: 400px;
  width: 90%;
  box-shadow: var(--shadow-2xl);
  animation: slideInUp 0.3s ease;
}

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-content h3 {
  margin-bottom: 1rem;
  color: var(--text-primary);
}

.modal-content p {
  margin-bottom: 0.5rem;
  color: var(--text-secondary);
}

.modal-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 1.5rem;
}
</style>
