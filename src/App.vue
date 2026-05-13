<template>
  <div class="container">
    <div class="card">
      <h1>L3SOD C Timetable</h1>

      <!-- Day Buttons -->
      <div class="days">
        <button
          v-for="day in timetable"
          :key="day.name"
          @click="selectedDay = day"
          :class="{ active: selectedDay.name === day.name }"
        >
          {{ day.name }}
        </button>
      </div>

      <!-- Table -->
      <div class="table-container">
        <table>
          <thead>
            <tr>
              <th>Time</th>
              <th>Lesson</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="(lesson, i) in selectedDay.lessons" :key="i">
              <td :class="getClass(headers[i])">
                {{ headers[i] }}
              </td>

              <td :class="getClass(lesson)">
                {{ lesson }}
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      selectedDay: {
        name: "",
        lessons: []
      },

      headers: [
        "08:00",
        "09:00",
        "10:00",
        "11:00",
        "Break",
        "11:30",
        "12:30",
        "Lunch",
        "14:00",
        "15:00",
        "Break",
        "15:30",
        "16:30"
      ],

      timetable: [
        {
          name: "Monday",
          lessons: [
            "UIUX",
            "UIUX",
            "DJF",
            "DGV",
            "Break",
            "MATH",
            "DJF",
            "Lunch",
            "UIUX",
            "GD",
            "Break",
            "DGV",
            "DJF"
          ]
        },

        {
          name: "Tuesday",
          lessons: [
            "DJF",
            "DJF",
            "DJF",
            "DJF",
            "Break",
            "CL",
            "UIUX",
            "Lunch",
            "DGV",
            "VC Prac",
            "Break",
            "UIUX",
            "DJF"
          ]
        },

        {
          name: "Wednesday",
          lessons: [
            "VC",
            "UIUX",
            "DGV",
            "DJF",
            "Break",
            "UIUX",
            "DGV",
            "Lunch",
            "DJF",
            "MATH",
            "Break",
            "UIUX",
            "DGV"
          ]
        },

        {
          name: "Thursday",
          lessons: [
            "UIUX",
            "DGV",
            "DJF",
            "DJF",
            "Break",
            "PHY",
            "UIUX",
            "Lunch",
            "DGV",
            "DJF",
            "Break",
            "UIUX",
            "DGV"
          ]
        },

        {
          name: "Friday",
          lessons: [
            "DGV",
            "UIUX",
            "FR",
            "DJF",
            "Break",
            "UIUX",
            "DGV",
            "Lunch",
            "DJF",
            "UIUX",
            "Break",
            "DGV",
            "DJF"
          ]
        }
      ]
    };
  },

  created() {
    this.selectedDay = this.timetable[0];
  },

  methods: {
    getClass(item) {
      if (item === "Break") return "break";
      if (item === "Lunch") return "lunch";
      return "";
    }
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", sans-serif;
  background: linear-gradient(135deg, #0f172a, #1e3a8a);
  min-height: 100vh;
  padding: 40px 20px;
  color: white;
}

/* Main Container */
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Glass Card */
.card {
  width: 100%;
  max-width: 1200px;
  background: rgba(255,255,255,0.12);
  backdrop-filter: blur(15px);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 25px;
  padding: 35px;
  box-shadow: 0 8px 30px rgba(0,0,0,0.3);
}

/* Title */
h1 {
  text-align: center;
  margin-bottom: 30px;
  font-size: 42px;
  font-weight: bold;
  letter-spacing: 1px;
}

/* Buttons */
.days {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-bottom: 30px;
}

button {
  padding: 14px 28px;
  border: none;
  border-radius: 14px;
  background: rgba(255,255,255,0.15);
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s ease;
  backdrop-filter: blur(8px);
}

button:hover {
  transform: translateY(-4px);
  background: #2563eb;
  box-shadow: 0 6px 20px rgba(37,99,235,0.5);
}

button.active {
  background: #38bdf8;
  color: #0f172a;
  box-shadow: 0 6px 20px rgba(56,189,248,0.5);
}

/* Table Container */
.table-container {
  overflow-x: auto;
}

/* Table */
table {
  width: 100%;
  border-collapse: collapse;
  overflow: hidden;
  border-radius: 20px;
}

/* Header */
th {
  background: rgba(15,23,42,0.9);
  color: white;
  padding: 20px;
  font-size: 18px;
  letter-spacing: 1px;
}

/* Table Cells */
td {
  padding: 18px;
  text-align: center;
  font-size: 17px;
  font-weight: 600;
  background: rgba(255,255,255,0.9);
  color: #0f172a;
  border-bottom: 1px solid rgba(0,0,0,0.08);
  transition: 0.3s;
}

/* Hover Effect */
tr:hover td {
  background: #dbeafe;
  transform: scale(1.01);
}

/* Break Styling */
.break {
  background: #facc15 !important;
  color: #000 !important;
  font-weight: bold;
}

/* Lunch Styling */
.lunch {
  background: #22c55e !important;
  color: white !important;
  font-weight: bold;
}

/* Responsive */
@media (max-width: 768px) {
  h1 {
    font-size: 28px;
  }

  button {
    width: 100%;
  }

  th,
  td {
    padding: 14px;
    font-size: 14px;
  }

  .card {
    padding: 20px;
  }
}
</style>