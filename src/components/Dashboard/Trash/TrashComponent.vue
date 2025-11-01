<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard > Trash
          </h3>
          <p class="text-muted text-small">Deleted polls can be restored or permanently removed</p>
        </div>
      </div>
      
      <div v-if="error" class="alert alert-danger">
        {{ errorMessage }}
      </div>
      
      <div v-if="loading" class="loading-container">
        <div class="spinner"></div>
        <p class="text-secondary">Loading deleted polls...</p>
      </div>
      
      <div v-else-if="data.length === 0" class="empty-state">
        <div class="empty-icon">🗑️</div>
        <p class="text-muted">Trash is empty. No deleted polls found.</p>
      </div>
      
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>No</th>
              <th>Question / Poll</th>
              <th>Choices</th>
              <th>Deleted Date</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, i) in data" :key="item.id" class="table-row deleted-row">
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
                <span class="deleted-date">
                  {{ formatDate(item.deleted_at) }}
                </span>
              </td>
              <td>
                <div class="action-buttons">
                  <button 
                    type="button" 
                    class="btn btn-success btn-sm" 
                    @click="confirmRestore(item)"
                    title="Restore Poll"
                  >
                    Restore
                  </button>
                  <button 
                    type="button" 
                    class="btn btn-danger btn-sm" 
                    @click="confirmForceDelete(item)"
                    title="Permanently Delete"
                  >
                    Force Delete
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      
      <!-- Restore Confirmation Modal -->
      <div v-if="showRestoreModal" class="modal-overlay" @click="cancelRestore">
        <div class="modal-content" @click.stop>
          <h3>Restore Poll</h3>
          <p>Are you sure you want to restore "{{ itemToRestore?.title }}"?</p>
          <div class="modal-actions">
            <button class="btn btn-secondary" @click="cancelRestore">Cancel</button>
            <button class="btn btn-success" @click="restore">Restore</button>
          </div>
        </div>
      </div>
      
      <!-- Force Delete Confirmation Modal -->
      <div v-if="showForceDeleteModal" class="modal-overlay" @click="cancelForceDelete">
        <div class="modal-content danger-modal" @click.stop>
          <h3>⚠️ Permanently Delete</h3>
          <p>Are you sure you want to <strong>permanently delete</strong> "{{ itemToForceDelete?.title }}"?</p>
          <p class="text-danger text-small">This action cannot be undone!</p>
          <div class="modal-actions">
            <button class="btn btn-secondary" @click="cancelForceDelete">Cancel</button>
            <button class="btn btn-danger" @click="forceDelete">Delete Forever</button>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script>
export default {
  name: 'TrashComponent',
  mounted() {
    let token = localStorage.getItem("token");
    
    if (!token) {
      return this.$router.push("/login");
    }
    
    this.loadTrash();
  },
  data() {
    return {
      data: [],
      loading: true,
      error: false,
      errorMessage: '',
      showRestoreModal: false,
      showForceDeleteModal: false,
      itemToRestore: null,
      itemToForceDelete: null
    };
  },
  methods: {
    loadTrash() {
      this.loading = true;
      this.error = false;
      
      this.$axios.get("/poll/trash")
        .then((res) => {
          if (res.data.success) {
            this.data = res.data.data || [];
          }
          this.loading = false;
        })
        .catch((err) => {
          console.error('Error loading trash:', err);
          this.error = true;
          this.loading = false;
          this.errorMessage = err.response?.data?.message || 'Failed to load deleted polls';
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
    formatDate(dateString) {
      if (!dateString) return 'N/A';
      const date = new Date(dateString);
      return date.toLocaleDateString('en-US', { 
        year: 'numeric', 
        month: 'short', 
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    },
    confirmRestore(item) {
      this.itemToRestore = item;
      this.showRestoreModal = true;
    },
    cancelRestore() {
      this.showRestoreModal = false;
      this.itemToRestore = null;
    },
    restore() {
      if (!this.itemToRestore) return;
      
      const id = this.itemToRestore.id;
      this.$axios.post(`/poll/restore/${id}`)
        .then(() => {
          this.showRestoreModal = false;
          this.itemToRestore = null;
          this.loadTrash(); // Reload trash
        })
        .catch(err => {
          this.error = true;
          this.errorMessage = err.response?.data?.message || 'Failed to restore poll';
          this.showRestoreModal = false;
        });
    },
    confirmForceDelete(item) {
      this.itemToForceDelete = item;
      this.showForceDeleteModal = true;
    },
    cancelForceDelete() {
      this.showForceDeleteModal = false;
      this.itemToForceDelete = null;
    },
    forceDelete() {
      if (!this.itemToForceDelete) return;
      
      const id = this.itemToForceDelete.id;
      this.$axios.post(`/poll/force/${id}`)
        .then(() => {
          this.showForceDeleteModal = false;
          this.itemToForceDelete = null;
          this.loadTrash(); // Reload trash
        })
        .catch(err => {
          this.error = true;
          this.errorMessage = err.response?.data?.message || 'Failed to permanently delete poll';
          this.showForceDeleteModal = false;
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
  margin: 0 0 0.5rem 0;
}

.title-accent {
  width: 4px;
  height: 24px;
  background: var(--gradient-secondary);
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

.table-container {
  overflow-x: auto;
}

.deleted-row {
  opacity: 0.7;
}

.deleted-row:hover {
  opacity: 1;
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

.deleted-date {
  font-size: 0.875rem;
  color: var(--text-muted);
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
  backdrop-filter: blur(4px);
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

.modal-content.danger-modal {
  border: 2px solid var(--danger-color);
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
</style>
