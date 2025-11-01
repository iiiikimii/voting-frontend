<template>
  <div id="app">
    <header v-if="loggedIn === true">
      <nav :class="{ scrolled: isScrolled }">
        <a href="#" class="navbar-brand">KimChoice</a>
        <ul v-if="role === 'admin'">
          <router-link tag="li" active-class="active" to="/dashboard" exact><a>Dashboard</a></router-link>
          <router-link tag="li" active-class="active" to="/dashboard/division"><a>Division</a></router-link>
          <router-link tag="li" active-class="active" to="/dashboard/poll"><a>Poll</a></router-link>
          <router-link tag="li" active-class="active" to="/dashboard/usermanagement"><a>User Management</a></router-link>
          <router-link tag="li" active-class="active" to="/dashboard/trash"><a>Trash</a></router-link>
          <li style="float: right; margin-right: 20px">
            <a @click="logout" class="logout-btn">Sign Out</a>
          </li>
        </ul>

        <ul v-if="role === 'user'">
          <router-link tag="li" active-class="active" to="/user" exact><a>Dashboard</a></router-link>
          <li style="float: right; margin-right: 20px">
            <a @click="logout" class="logout-btn">Sign Out</a>
          </li>
        </ul>
      </nav>
    </header>
    <router-view />
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      role: null,
      loggedIn: false,
      isScrolled: false
    };
  },
  mounted() {
    let token = localStorage.getItem("token");
    this.role = localStorage.getItem("role");

    if (!token) {
      return this.$router.push("/login");
    }
    this.loggedIn = true;
    
    // Handle scroll for header
    window.addEventListener('scroll', this.handleScroll);
  },
  beforeDestroy() {
    window.removeEventListener('scroll', this.handleScroll);
  },
  methods: {
    handleScroll() {
      this.isScrolled = window.scrollY > 10;
    },
    logout() {
      this.$axios
        .post("/auth/logout")
        .then(() => {
          localStorage.removeItem('token');
          localStorage.removeItem('role');
          this.$router.push('/login');
        })
        .catch(() => {
          // Even if logout fails, clear local storage
          localStorage.removeItem('token');
          localStorage.removeItem('role');
          this.$router.push('/login');
        });
    },
  },
};
</script>

<style scoped>
.logout-btn {
  color: var(--danger-color) !important;
}

.logout-btn:hover {
  background: rgba(239, 68, 68, 0.1) !important;
  color: var(--danger-color) !important;
}

header nav ul {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

header nav li[style*="float: right"] {
  margin-left: auto;
}
</style>
