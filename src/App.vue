<template>
  <div class="dashboard">

    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="logo">
        <h2>AdminPro</h2>
      </div>

      <nav>
        <ul>
          <li class="active">📊 Dashboard</li>
          <li>👥 Users</li>
          <li>📦 Products</li>
          <li>📈 Reports</li>
          <li>⚙️ Settings</li>
        </ul>
      </nav>
    </aside>

    <!-- Main Content -->
    <main class="main-content">

      <!-- Header -->
      <header class="header">
        <div>
          <h1>Dashboard</h1>
          <p>Welcome back, Admin 👋</p>
        </div>

        <div class="profile">
          <img
            src="https://i.pravatar.cc/100"
            alt="Profile"
          />
        </div>
      </header>

      <!-- Stats Cards -->
      <section class="stats">

        <div class="card">
          <h3>Total Users</h3>
          <h2>12,540</h2>
          <span class="success">+12%</span>
        </div>

        <div class="card">
          <h3>Total Sales</h3>
          <h2>$54,200</h2>
          <span class="success">+8%</span>
        </div>

        <div class="card">
          <h3>Orders</h3>
          <h2>1,250</h2>
          <span class="success">+15%</span>
        </div>

        <div class="card">
          <h3>Revenue</h3>
          <h2>$82,000</h2>
          <span class="danger">-2%</span>
        </div>

      </section>

      <!-- Table -->
      <section class="table-card">

        <div class="table-header">
          <h2>Recent Orders</h2>
        </div>

        <table>
          <thead>
            <tr>
              <th>Order ID</th>
              <th>Customer</th>
              <th>Status</th>
              <th>Total</th>
            </tr>
          </thead>

          <tbody>
            <tr
              v-for="order in orders"
              :key="order.id"
            >
              <td>{{ order.id }}</td>
              <td>{{ order.customer }}</td>
              <td>
                <span
                  :class="[
                    'badge',
                    order.status.toLowerCase()
                  ]"
                >
                  {{ order.status }}
                </span>
              </td>
              <td>${{ order.total }}</td>
            </tr>
          </tbody>
        </table>

      </section>

    </main>
  </div>
</template>

<script setup>
import { ref } from "vue";

const orders = ref([
  {
    id: "#ORD001",
    customer: "John Doe",
    status: "Completed",
    total: 120
  },
  {
    id: "#ORD002",
    customer: "Sarah Smith",
    status: "Pending",
    total: 80
  },
  {
    id: "#ORD003",
    customer: "Michael Lee",
    status: "Completed",
    total: 250
  },
  {
    id: "#ORD004",
    customer: "Emily Chen",
    status: "Cancelled",
    total: 40
  }
]);
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.dashboard {
  display: flex;
  min-height: 100vh;
  background: #f4f7fc;
}

/* Sidebar */

.sidebar {
  width: 260px;
  background: #111827;
  color: white;
  padding: 25px;
}

.logo {
  margin-bottom: 40px;
}

.logo h2 {
  color: #60a5fa;
}

.sidebar ul {
  list-style: none;
}

.sidebar li {
  padding: 15px;
  border-radius: 10px;
  margin-bottom: 8px;
  cursor: pointer;
  transition: 0.3s;
}

.sidebar li:hover,
.sidebar li.active {
  background: #2563eb;
}

/* Main */

.main-content {
  flex: 1;
  padding: 30px;
}

/* Header */

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.profile img {
  width: 50px;
  border-radius: 50%;
}

/* Cards */

.stats {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(220px, 1fr)
  );
  gap: 20px;
  margin-top: 30px;
}

.card {
  background: white;
  padding: 25px;
  border-radius: 16px;
  box-shadow: 0 2px 10px rgba(0,0,0,.08);
}

.card h3 {
  color: #666;
  margin-bottom: 10px;
}

.card h2 {
  margin-bottom: 10px;
}

.success {
  color: #16a34a;
  font-weight: bold;
}

.danger {
  color: #dc2626;
  font-weight: bold;
}

/* Table */

.table-card {
  background: white;
  margin-top: 30px;
  border-radius: 16px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,.08);
}

.table-header {
  margin-bottom: 20px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 15px;
  text-align: left;
}

th {
  background: #f9fafb;
}

tr {
  border-bottom: 1px solid #eee;
}

.badge {
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 13px;
}

.completed {
  background: #dcfce7;
  color: #166534;
}

.pending {
  background: #fef3c7;
  color: #92400e;
}

.cancelled {
  background: #fee2e2;
  color: #991b1b;
}

/* Mobile */

@media (max-width: 768px) {
  .dashboard {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
  }

  .header {
    flex-direction: column;
    gap: 20px;
  }
}
</style>