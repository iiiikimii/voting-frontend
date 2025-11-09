<template>
  <div class="landing-page">
    <div class="hero-section">
      <div class="hero-content fade-in">
        <h1 class="hero-title">
          <span class="gradient-text">KimChoice</span>
        </h1>
        <p class="hero-subtitle">Modern Voting System for Better Decisions</p>
        <p class="hero-description">
          Create polls, gather votes, and make informed decisions with our intuitive voting platform.
          Built for teams and organizations who value democratic participation.
        </p>
        <div class="hero-actions">
          <router-link to="/login" class="btn btn-primary btn-large">
            Get Started
            <span class="btn-arrow">→</span>
          </router-link>
          <button @click="scrollToFeatures" class="btn btn-secondary btn-large">
            Learn More
          </button>
        </div>
      </div>
      
      <div class="hero-visual fade-in-delay">
        <div class="floating-card card-1">
          <div class="card-icon">📊</div>
          <div class="card-text">Polls</div>
        </div>
        <div class="floating-card card-2">
          <div class="card-icon">🗳️</div>
          <div class="card-text">Votes</div>
        </div>
        <div class="floating-card card-3">
          <div class="card-icon">✅</div>
          <div class="card-text">Results</div>
        </div>
      </div>
    </div>
    
    <div class="features-section" id="features">
      <div class="container">
        <h2 class="section-title">Why Choose KimChoice?</h2>
        <div class="features-grid">
          <div class="feature-card" v-for="(feature, index) in features" :key="index">
            <div class="feature-icon">{{ feature.icon }}</div>
            <h3 class="feature-title">{{ feature.title }}</h3>
            <p class="feature-description">{{ feature.description }}</p>
          </div>
        </div>
      </div>
    </div>
    
    <div class="cta-section">
      <div class="container">
        <div class="cta-content">
          <h2 class="cta-title">Ready to Start Voting?</h2>
          <p class="cta-description">Join thousands of organizations making better decisions with KimChoice</p>
          <router-link to="/login" class="btn btn-primary btn-large">
            Start Now
            <span class="btn-arrow">→</span>
          </router-link>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LandingPage',
  data() {
    return {
      features: [
        {
          icon: '🚀',
          title: 'Fast & Easy',
          description: 'Create polls in seconds and collect votes in real-time. No complicated setup required.'
        },
        {
          icon: '🔒',
          title: 'Secure & Private',
          description: 'Your data is protected with industry-standard security measures and encryption.'
        },
        {
          icon: '📈',
          title: 'Real-time Results',
          description: 'See voting results as they happen with beautiful visualizations and analytics.'
        },
        {
          icon: '👥',
          title: 'Team Management',
          description: 'Organize users by divisions, manage roles, and control access with ease.'
        },
        {
          icon: '⏰',
          title: 'Deadline Management',
          description: 'Set poll deadlines and automatically close voting when time expires.'
        },
        {
          icon: '🎨',
          title: 'Beautiful UI',
          description: 'Enjoy a modern, clean interface designed for the best user experience.'
        }
      ]
    };
  },
  methods: {
    scrollToFeatures() {
      const element = document.getElementById('features');
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' });
      }
    }
  }
};
</script>

<style scoped>
.landing-page {
  min-height: 100vh;
  background: var(--page-bg);
}

.hero-section {
  min-height: 90vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4rem 2rem;
  position: relative;
  overflow: hidden;
}

.hero-section::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.1) 0%, transparent 70%);
  animation: pulse 8s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
    opacity: 0.5;
  }
  50% {
    transform: scale(1.1);
    opacity: 0.8;
  }
}

.hero-content {
  max-width: 800px;
  text-align: center;
  z-index: 1;
  position: relative;
  animation: fadeInUp 0.8s ease;
}

.hero-title {
  font-size: 5rem;
  font-weight: 800;
  margin-bottom: 1rem;
  line-height: 1.1;
}

.gradient-text {
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  display: inline-block;
}

.hero-subtitle {
  font-size: 1.75rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 1rem;
}

.hero-description {
  font-size: 1.125rem;
  color: var(--text-secondary);
  line-height: 1.8;
  margin-bottom: 2.5rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.btn-large {
  padding: 1rem 2rem;
  font-size: 1rem;
  font-weight: 600;
}

.btn-arrow {
  margin-left: 0.5rem;
  transition: transform 0.3s ease;
}

.btn:hover .btn-arrow {
  transform: translateX(4px);
}

.hero-visual {
  position: absolute;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.floating-card {
  position: absolute;
  background: var(--bg-primary);
  border: 1px solid var(--border-light);
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: var(--shadow-xl);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  animation: float 6s ease-in-out infinite;
}

.card-icon {
  font-size: 2.5rem;
}

.card-text {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--text-primary);
}

.card-1 {
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}

.card-2 {
  top: 50%;
  right: 15%;
  animation-delay: 2s;
}

.card-3 {
  bottom: 20%;
  left: 20%;
  animation-delay: 4s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-20px);
  }
}

.fade-in {
  animation: fadeIn 0.8s ease;
}

.fade-in-delay {
  animation: fadeIn 1.2s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.features-section {
  padding: 6rem 2rem;
  background: var(--bg-primary);
}

.section-title {
  text-align: center;
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 3rem;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.feature-card {
  background: var(--bg-primary);
  border: 1px solid var(--border-light);
  border-radius: 16px;
  padding: 2rem;
  text-align: center;
  transition: all var(--transition-normal);
  box-shadow: var(--shadow-md);
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-xl);
  border-color: var(--primary-color);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.75rem;
}

.feature-description {
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.6;
}

.cta-section {
  padding: 6rem 2rem;
  background: var(--gradient-primary);
  text-align: center;
}

.cta-content {
  max-width: 600px;
  margin: 0 auto;
}

.cta-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: white;
  margin-bottom: 1rem;
}

.cta-description {
  font-size: 1.125rem;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 2rem;
  line-height: 1.6;
}

.cta-section .btn-primary {
  background: white;
  color: var(--primary-color);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}

.cta-section .btn-primary:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.3);
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 3rem;
  }
  
  .hero-subtitle {
    font-size: 1.5rem;
  }
  
  .hero-description {
    font-size: 1rem;
  }
  
  .floating-card {
    display: none;
  }
  
  .features-grid {
    grid-template-columns: 1fr;
  }
  
  .section-title {
    font-size: 2rem;
  }
}
</style>

