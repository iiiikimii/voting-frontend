<template>
  <div id="app">
    <header v-if="loggedIn === true">
      <nav :class="{ scrolled: isScrolled }">
        <router-link to="/dashboard" class="navbar-brand">KimChoice</router-link>
        <ul v-if="role === 'admin'">
          <router-link tag="li" active-class="active-nav" to="/dashboard" exact><a>Dashboard</a></router-link>
          <router-link tag="li" active-class="active-nav" to="/dashboard/division"><a>Division</a></router-link>
          <router-link tag="li" active-class="active-nav" to="/dashboard/poll"><a>Poll</a></router-link>
          <router-link tag="li" active-class="active-nav" to="/dashboard/usermanagement"><a>User Management</a></router-link>
          <router-link tag="li" active-class="active-nav" to="/dashboard/trash"><a>Trash</a></router-link>
          <li class="nav-logout">
            <a @click="logout" class="logout-btn">Sign Out</a>
          </li>
        </ul>

        <ul v-if="role === 'user'">
          <router-link tag="li" active-class="active-nav" to="/user" exact><a>Dashboard</a></router-link>
          <li class="nav-logout">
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
  watch: {
    $route() {
      this.checkAuth();
    }
  },
  mounted() {
    this.checkAuth();
    // Handle scroll for header
    window.addEventListener('scroll', this.handleScroll);
    // Listen for auth changes
    window.addEventListener('auth-changed', this.checkAuth);
  },
  beforeDestroy() {
    window.removeEventListener('scroll', this.handleScroll);
    window.removeEventListener('auth-changed', this.checkAuth);
  },
  methods: {
    checkAuth() {
      let token = localStorage.getItem("token");
      this.role = localStorage.getItem("role");
      this.loggedIn = !!token;
    },
    handleScroll() {
      this.isScrolled = window.scrollY > 10;
    },
    logout() {
      this.$axios
        .post("/auth/logout")
        .then(() => {
          localStorage.removeItem('token');
          localStorage.removeItem('role');
          this.loggedIn = false;
          this.role = null;
          window.dispatchEvent(new Event('auth-changed'));
          this.$router.push('/login');
        })
        .catch(() => {
          // Even if logout fails, clear local storage
          localStorage.removeItem('token');
          localStorage.removeItem('role');
          this.loggedIn = false;
          this.role = null;
          window.dispatchEvent(new Event('auth-changed'));
          this.$router.push('/login');
        });
    },
  },
};
</script>

<style scoped>
header nav {
  transition: all var(--transition-normal);
  backdrop-filter: blur(10px);
}

header nav.scrolled {
  background: rgba(255, 255, 255, 0.98);
  box-shadow: var(--shadow-md);
}

.navbar-brand {
  font-size: 1.5rem;
  font-weight: 700;
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-decoration: none;
  transition: all var(--transition-normal);
}

.navbar-brand:hover {
  transform: scale(1.05);
}

header nav ul {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  list-style: none;
  padding: 0;
  margin: 0;
}

header nav li {
  position: relative;
}

header nav li a {
  display: block;
  padding: 0.75rem 1.25rem;
  color: var(--text-secondary);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.875rem;
  border-radius: 8px;
  transition: all var(--transition-fast);
  position: relative;
}

header nav li a:hover {
  color: var(--primary-color);
  background: rgba(99, 102, 241, 0.08);
}

header nav li.active-nav a {
  color: var(--primary-color);
  background: rgba(99, 102, 241, 0.1);
  font-weight: 600;
}

header nav li.active-nav a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 60%;
  height: 3px;
  background: var(--gradient-primary);
  border-radius: 2px 2px 0 0;
}

.nav-logout {
  margin-left: auto;
  margin-right: 1rem;
}

.logout-btn {
  color: var(--danger-color) !important;
  cursor: pointer;
}

.logout-btn:hover {
  background: rgba(239, 68, 68, 0.1) !important;
  color: var(--danger-color) !important;
}

@media (max-width: 768px) {
  header nav ul {
    flex-wrap: wrap;
    gap: 0.5rem;
  }
  
  .nav-logout {
    margin-left: 0;
    width: 100%;
    text-align: right;
  }
}
</style>
