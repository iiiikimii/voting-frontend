<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard > User Management
          </h3>
          <p class="text-muted text-small">Manage users and their roles</p>
        </div>
        <div class="header-right">
          <button @click="openCreateModal" class="btn btn-primary">
            <span>+</span> Create New User
          </button>
        </div>
      </div>
      
      <div v-if="error" class="alert alert-danger">
        {{ errorMessage }}
      </div>
      
      <div v-if="success" class="alert alert-success">
        {{ successMessage }}
      </div>
      
      <div v-if="loading" class="loading-container">
        <div class="spinner"></div>
        <p class="text-secondary">Loading users...</p>
      </div>
      
      <div v-else-if="users.length === 0" class="empty-state">
        <div class="empty-icon">👥</div>
        <p class="text-muted">No users found. Create your first user!</p>
      </div>
      
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>No</th>
              <th>Username</th>
              <th>Role</th>
              <th>Division</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(user, i) in users" :key="user.id" class="table-row">
              <td>{{ i + 1 }}</td>
              <td class="username-cell">
                <strong>{{ user.username }}</strong>
              </td>
              <td>
                <span :class="getRoleClass(user.role)" class="role-badge">
                  {{ user.role }}
                </span>
              </td>
              <td>{{ user.division ? user.division.name : 'N/A' }}</td>
              <td>
                <div class="action-buttons">
                  <button 
                    type="button" 
                    class="btn btn-primary btn-sm" 
                    @click="openEditModal(user)"
                    title="Edit User"
                  >
                    Edit
                  </button>
                  <button 
                    type="button" 
                    class="btn btn-danger btn-sm" 
                    @click="confirmDelete(user)"
                    title="Delete User"
                  >
                    Delete
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      
      <!-- Create/Edit Modal -->
      <div v-if="showModal" class="modal-overlay" @click="closeModal">
        <div class="modal-content" @click.stop>
          <div class="modal-header">
            <h3>{{ editingUser ? 'Edit User' : 'Create New User' }}</h3>
            <button @click="closeModal" class="modal-close">×</button>
          </div>
          
          <form @submit.prevent="saveUser">
            <div class="alert alert-danger mt-1" v-if="modalError">
              {{ modalErrorMessage }}
            </div>
            
            <div class="form-field">
              <label>Username</label>
              <input 
                type="text" 
                v-model="formData.username" 
                placeholder="Enter username"
                required
              />
            </div>

            <div class="form-field">
              <label>{{ editingUser ? 'New Password (leave blank to keep current)' : 'Password' }}</label>
              <input 
                :type="editingUser ? 'password' : 'text'" 
                v-model="formData.password" 
                :placeholder="editingUser ? 'Enter new password (optional)' : 'Enter password'"
                :required="!editingUser"
              />
            </div>

            <div class="form-field">
              <label>Role</label>
              <select v-model="formData.role" required>
                <option value="">Choose Role</option>
                <option value="admin">Admin</option>
                <option value="user">User</option>
              </select>
            </div>

            <div class="form-field">
              <label>Division</label>
              <select v-model="formData.division_id" required>
                <option value="">Choose Division</option>
                <option v-for="division in divisions" :key="division.id" :value="division.id">
                  {{ division.name }}
                </option>
              </select>
            </div>

            <div class="modal-actions">
              <button type="button" class="btn btn-secondary" @click="closeModal">Cancel</button>
              <button type="submit" class="btn btn-primary" :disabled="loading">
                <span v-if="!loading">{{ editingUser ? 'Update' : 'Create' }}</span>
                <span v-else class="spinner-small"></span>
              </button>
            </div>
          </form>
        </div>
      </div>
      
      <!-- Delete Confirmation Modal -->
      <div v-if="showDeleteModal" class="modal-overlay" @click="cancelDelete">
        <div class="modal-content danger-modal" @click.stop>
          <h3>Confirm Delete</h3>
          <p>Are you sure you want to delete user <strong>"{{ userToDelete?.username }}"</strong>?</p>
          <p class="text-danger text-small">This action cannot be undone!</p>
          <div class="modal-actions">
            <button class="btn btn-secondary" @click="cancelDelete">Cancel</button>
            <button class="btn btn-danger" @click="deleteUser">Delete</button>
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

    this.loadUsers();
    this.loadDivisions();
  },
  data() {
    return {
      users: [],
      divisions: [],
      loading: true,
      error: false,
      errorMessage: '',
      success: false,
      successMessage: '',
      showModal: false,
      showDeleteModal: false,
      editingUser: null,
      userToDelete: null,
      modalError: false,
      modalErrorMessage: '',
      formData: {
        username: '',
        password: '',
        role: '',
        division_id: ''
      }
    };
  },
  methods: {
    loadUsers() {
      this.loading = true;
      this.error = false;
      this.success = false;
      
      this.$axios.defaults.headers.common = { 
        Authorization: `Bearer ${localStorage.getItem("token")}` 
      };
      
      this.$axios
        .get("/user")
        .then((res) => {
          if (res.data.success) {
            this.users = res.data.data || [];
          }
          this.loading = false;
        })
        .catch((err) => {
          console.error('Error loading users:', err);
          this.error = true;
          this.loading = false;
          this.errorMessage = err.response?.data?.message || 'Failed to load users';
        });
    },
    loadDivisions() {
      this.$axios.defaults.headers.common = { 
        Authorization: `Bearer ${localStorage.getItem("token")}` 
      };
      
      this.$axios
        .get("/v1/division")
        .then((res) => {
          if (res.data.success) {
            this.divisions = res.data.data || [];
          }
        })
        .catch((err) => {
          console.error('Error loading divisions:', err);
        });
    },
    openCreateModal() {
      this.editingUser = null;
      this.formData = {
        username: '',
        password: '',
        role: '',
        division_id: ''
      };
      this.modalError = false;
      this.showModal = true;
    },
    openEditModal(user) {
      this.editingUser = user;
      this.formData = {
        username: user.username,
        password: '',
        role: user.role,
        division_id: user.division_id
      };
      this.modalError = false;
      this.showModal = true;
    },
    closeModal() {
      this.showModal = false;
      this.editingUser = null;
      this.modalError = false;
      this.formData = {
        username: '',
        password: '',
        role: '',
        division_id: ''
      };
    },
    saveUser() {
      this.modalError = false;
      this.loading = true;
      
      const data = { ...this.formData };
      // If editing and password is empty, don't send it
      if (this.editingUser && !data.password) {
        delete data.password;
      }
      
      const url = this.editingUser ? `/user/${this.editingUser.id}` : '/user';
      const method = this.editingUser ? 'put' : 'post';
      
      this.$axios[method](url, data)
        .then((res) => {
          if (res.data.success) {
            this.success = true;
            this.successMessage = this.editingUser 
              ? 'User updated successfully!' 
              : 'User created successfully!';
            this.closeModal();
            this.loadUsers();
            setTimeout(() => {
              this.success = false;
            }, 3000);
          }
          this.loading = false;
        })
        .catch((err) => {
          this.modalError = true;
          this.loading = false;
          this.modalErrorMessage = err.response?.data?.message || 'Failed to save user';
        });
    },
    confirmDelete(user) {
      this.userToDelete = user;
      this.showDeleteModal = true;
    },
    cancelDelete() {
      this.showDeleteModal = false;
      this.userToDelete = null;
    },
    deleteUser() {
      if (!this.userToDelete) return;
      
      this.$axios.delete(`/user/${this.userToDelete.id}`)
        .then((res) => {
          if (res.data.success) {
            this.success = true;
            this.successMessage = 'User deleted successfully!';
            this.showDeleteModal = false;
            this.userToDelete = null;
            this.loadUsers();
            setTimeout(() => {
              this.success = false;
            }, 3000);
          }
        })
        .catch((err) => {
          this.error = true;
          this.errorMessage = err.response?.data?.message || 'Failed to delete user';
          this.showDeleteModal = false;
        });
    },
    getRoleClass(role) {
      return role === 'admin' ? 'badge-success' : 'badge-info';
    }
  },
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

.table-container {
  overflow-x: auto;
  padding: 0 2rem 2rem 2rem;
}

.table-row {
  transition: all var(--transition-fast);
}

.table-row:hover {
  background: var(--bg-secondary);
}

.username-cell strong {
  color: var(--text-primary);
  font-weight: 600;
}

.role-badge {
  padding: 0.375rem 0.75rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.role-badge.badge-success {
  background: rgba(16, 185, 129, 0.1);
  color: var(--success-color);
}

.role-badge.badge-info {
  background: rgba(59, 130, 246, 0.1);
  color: var(--info-color);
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
  max-width: 600px;
  padding: 20px 20px;
  width: 90%;
  box-shadow: var(--shadow-2xl);
  animation: slideInUp 0.3s ease;
  max-height: 90vh;
  overflow-y: auto;
}

.modal-content.danger-modal {
  border: 2px solid var(--danger-color);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid var(--border-light);
}

.modal-header h3 {
  margin: 0;
  color: var(--text-primary);
  font-size: 1.5rem;
  font-weight: 600;
}

.modal-close {
  background: none;
  border: none;
  font-size: 2rem;
  color: var(--text-secondary);
  cursor: pointer;
  padding: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  transition: all var(--transition-fast);
}

.modal-close:hover {
  background: var(--bg-secondary);
  color: var(--text-primary);
}

.modal-content form {
  padding: 2rem;
  background: transparent;
  box-shadow: none;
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
.form-field select {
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
.form-field select:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.modal-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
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

@media (max-width: 768px) {
  .section-header {
    flex-direction: column;
    gap: 1rem;
  }
  
  .table-container {
    padding: 0 1rem 1rem 1rem;
  }
}
</style>
