<template>
  <main class="container">
    <section class="fade-in">
      <div class="section-header">
        <div class="header-left">
          <h3 class="section-title">
            <span class="title-accent"></span>
            Dashboard > Poll > Show
          </h3>
        </div>
      </div>
      <div class="form-container">
        <div class="form-display">
          <div class="form-field">
            <label>Polling Title / Question</label>
            <input type="text" v-model="title" readonly />
          </div>

          <div class="form-field">
            <label>Description</label>
            <textarea v-model="description" readonly rows="3"></textarea>
          </div>

          <div class="form-field">
            <label>Deadline</label>
            <input
              type="datetime-local"
              :value="formatDateTimeLocal(deadline)"
              readonly
            />
          </div>

          <div class="form-field">
            <label>Vote Results</label>
            <div v-if="loading" class="chart-loading">
              <div class="spinner"></div>
              <p>Loading chart data...</p>
            </div>
            <div v-else-if="error" class="chart-error">
              <p class="text-danger">{{ errorMessage }}</p>
            </div>
            <div v-else-if="chartData.labels.length === 0" class="chart-empty">
              <p class="text-muted">No vote data available</p>
            </div>
            <div v-else class="chart-container">
              <Doughnut
                :chart-options="chartOptions"
                :chart-data="chartData"
                :chart-id="chartId"
                :dataset-id-key="datasetIdKey"
                :plugins="plugins"
                :css-classes="cssClasses"
                :styles="styles"
                :width="width"
                :height="height"
              />
            </div>
          </div>

          <div class="form-actions">
            <router-link to="/dashboard/poll" class="btn btn-secondary">
              Back
            </router-link>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script>
import { Doughnut } from "vue-chartjs";
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  ArcElement,
} from "chart.js";

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  ArcElement
);

export default {
  components: { Doughnut },
  props: {
    chartId: {
      type: String,
      default: "doughnut-chart",
    },
    datasetIdKey: {
      type: String,
      default: "label",
    },
    width: {
      type: Number,
      default: 400,
    },
    height: {
      type: Number,
      default: 400,
    },
    cssClasses: {
      default: "",
      type: String,
    },
    styles: {
      type: Object,
      default: () => {},
    },
    plugins: {
      type: Object,
      default: () => {},
    },
  },
  mounted() {
    let token = localStorage.getItem("token");

    if (!token) {
      return this.$router.push("/login");
    }

    let id = this.$route.params.id;
    this.$axios.defaults.headers.common = { Authorization: `Bearer ${token}` };
    this.loadPoll(id);
  },
  data() {
    return {
      title: "",
      description: "",
      deadline: "",
      loading: true,
      error: false,
      errorMessage: "",
      chartData: {
        labels: [],
        datasets: [{
          label: 'Votes',
          data: [],
          backgroundColor: [
            'rgba(99, 102, 241, 0.9)',
            'rgba(6, 182, 212, 0.9)',
            'rgba(16, 185, 129, 0.9)',
            'rgba(245, 158, 11, 0.9)',
            'rgba(239, 68, 68, 0.9)',
            'rgba(139, 92, 246, 0.9)',
            'rgba(236, 72, 153, 0.9)',
            'rgba(14, 165, 233, 0.9)',
            'rgba(34, 197, 94, 0.9)',
            'rgba(251, 191, 36, 0.9)',
          ],
          borderColor: [
            'rgba(99, 102, 241, 1)',
            'rgba(6, 182, 212, 1)',
            'rgba(16, 185, 129, 1)',
            'rgba(245, 158, 11, 1)',
            'rgba(239, 68, 68, 1)',
            'rgba(139, 92, 246, 1)',
            'rgba(236, 72, 153, 1)',
            'rgba(14, 165, 233, 1)',
            'rgba(34, 197, 94, 1)',
            'rgba(251, 191, 36, 1)',
          ],
          borderWidth: 3,
          hoverBorderWidth: 4,
          hoverOffset: 8,
        }],
      },
      chartOptions: {
        responsive: true,
        maintainAspectRatio: false,
        cutout: '60%',
        plugins: {
          legend: {
            display: true,
            position: 'bottom',
            align: 'center',
            labels: {
              padding: 20,
              font: {
                size: 10,
                family: "'Sora', sans-serif",
                weight: '500'
              },
              color: 'var(--text-primary)',
              usePointStyle: true,
              pointStyle: 'circle',
              boxWidth: 12,
              boxHeight: 12,
              generateLabels: function(chart) {
                const data = chart.data;
                if (data.labels.length && data.datasets.length) {
                  const dataset = data.datasets[0];
                  const total = dataset.data.reduce((a, b) => a + b, 0);
                  return data.labels.map((label, i) => {
                    const value = dataset.data[i] || 0;
                    const percentage = total > 0 ? ((value / total) * 100).toFixed(1) : 0;
                    return {
                      text: `${label}: ${value} votes (${percentage}%)`,
                      fillStyle: dataset.backgroundColor[i],
                      strokeStyle: dataset.borderColor[i],
                      lineWidth: dataset.borderWidth,
                      hidden: false,
                      index: i
                    };
                  });
                }
                return [];
              }
            }
          },
          title: {
            display: true,
            text: 'Vote Results',
            font: {
              size: 20,
              weight: 'bold',
            },
            color: 'var(--text-primary)',
            padding: {
              top: 10,
              bottom: 20
            }
          },
          tooltip: {
            backgroundColor: 'rgba(0, 0, 0, 0.85)',
            titleColor: '#fff',
            bodyColor: '#fff',
            borderColor: 'rgba(99, 102, 241, 1)',
            borderWidth: 2,
            padding: 14,
            cornerRadius: 10,
            displayColors: true,
            titleFont: {
              size: 14,
              weight: 'bold'
            },
            bodyFont: {
              size: 13
            },
            callbacks: {
              label: function(context) {
                const label = context.label || '';
                const value = context.parsed || 0;
                const total = context.dataset.data.reduce((a, b) => a + b, 0);
                const percentage = total > 0 ? ((value / total) * 100).toFixed(1) : 0;
                return `${label}: ${value} votes (${percentage}%)`;
              },
              footer: function(tooltipItems) {
                const total = tooltipItems.reduce((sum, item) => {
                  return sum + (item.parsed || 0);
                }, 0);
                return `Total: ${total} votes`;
              }
            }
          }
        },
        animation: {
          animateRotate: true,
          animateScale: true,
          duration: 1000,
          easing: 'easeOutQuart'
        },
        elements: {
          arc: {
            borderWidth: 3,
            borderAlign: 'center'
          }
        }
      },
    };
  },
  methods: {
    formatDateTimeLocal(dateString) {
      if (!dateString) return '';
      const date = new Date(dateString);
      date.setMinutes(date.getMinutes() - date.getTimezoneOffset());
      return date.toISOString().slice(0, 16);
    },
    loadPoll(id) {
      this.loading = true;
      this.error = false;
      
      this.$axios
        .get(`/poll/${id}`)
        .then((res) => {
          if (res.data.success && res.data.data) {
            const poll = res.data.data;
            this.title = poll.title;
            this.description = poll.description;
            this.deadline = poll.deadline;

            // Initialize chart data
            const labels = [];
            const data = [];

            // Handle results array
            if (poll.results && Array.isArray(poll.results) && poll.results.length > 0) {
              poll.results.forEach(result => {
                labels.push(result.choice || result.choice_name || 'Unknown');
                data.push(result.votes || result.count || 0);
              });
            } else if (poll.choices && Array.isArray(poll.choices)) {
              // Fallback to choices if results not available
              poll.choices.forEach(choice => {
                labels.push(choice.choice || 'Unknown');
                data.push(0); // No vote count available
              });
            }

            // Update chart data
            this.chartData = {
              ...this.chartData,
              labels: labels,
              datasets: [{
                ...this.chartData.datasets[0],
                data: data,
              }],
            };

            this.loading = false;
          }
        })
        .catch((err) => {
          console.error('Error loading poll:', err);
          this.error = true;
          this.errorMessage = err.response?.data?.message || 'Failed to load poll data';
          this.loading = false;
        });
    },
  },
};
</script>

<style scoped>
.section-header {
  padding: 2rem;
  border-bottom: 1px solid var(--border-light);
}

.section-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-primary);
  margin: 0;
}

.title-accent {
  width: 4px;
  height: 28px;
  background: var(--gradient-primary);
  border-radius: 2px;
}

.form-container {
  padding: 2rem;
  display: flex;
  justify-content: center;
}

.form-display {
  width: 100%;
  max-width: 900px;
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

.form-field input,
.form-field textarea {
  width: 100%;
  padding: 0.875rem 1rem;
  border: 2px solid var(--border-color);
  border-radius: 10px;
  font-family: 'Sora', sans-serif;
  font-size: 0.875rem;
  background: var(--bg-secondary);
  color: var(--text-primary);
}

.form-field input[readonly],
.form-field textarea[readonly] {
  cursor: default;
  opacity: 0.8;
}

.form-actions {
  display: flex;
  justify-content: flex-start;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border-light);
}

.chart-container {
  min-height: 500px;
  padding: 2rem;
  background: var(--bg-secondary);
  border-radius: 16px;
  border: 1px solid var(--border-light);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
}

.chart-container canvas {
  max-width: 300px;
  height: auto !important;
}

.chart-loading,
.chart-error,
.chart-empty {
  min-height: 500px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  background: var(--bg-secondary);
  border-radius: 16px;
  border: 1px solid var(--border-light);
}

.spinner {
  border: 3px solid var(--border-light);
  border-top: 3px solid var(--primary-color);
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
  margin-bottom: 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

@media (max-width: 768px) {
  .chart-container {
    min-height: 400px;
    padding: 1rem;
  }
  
  .chart-container canvas {
    max-width: 100%;
  }
  
  .chart-loading,
  .chart-error,
  .chart-empty {
    min-height: 300px;
    padding: 1.5rem;
  }
  
  .form-display {
    padding: 1.5rem;
  }
  
  .form-field {
    margin-bottom: 1rem;
  }
  
  .form-container {
    padding: 1rem;
  }
}
</style>
