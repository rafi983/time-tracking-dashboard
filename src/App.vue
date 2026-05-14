<template>
  <div class="dashboard">
    <div class="user-card">
      <div class="user-info">
        <img class="avatar" src="../images/image-jeremy.png" alt="Jeremy Robson" />
        <div class="user-text">
          <p>Report for</p>
          <h1>Jeremy Robson</h1>
        </div>
      </div>
      <div class="time-selectors">
        <button
          :class="{ active: timeframe === 'daily' }"
          @click="timeframe = 'daily'"
        >Daily</button>
        <button
          :class="{ active: timeframe === 'weekly' }"
          @click="timeframe = 'weekly'"
        >Weekly</button>
        <button
          :class="{ active: timeframe === 'monthly' }"
          @click="timeframe = 'monthly'"
        >Monthly</button>
      </div>
    </div>

    <div class="cards-grid">
      <TimeCard
        v-for="item in data"
        :key="item.title"
        :item="item"
        :timeframe="timeframe"
      />
    </div>
  </div>
</template>

<script>
import TimeCard from './components/TimeCard.vue'
import data from '../data.json'

export default {
  name: 'App',
  components: {
    TimeCard
  },
  data() {
    return {
      data,
      timeframe: 'weekly'
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  background-color: hsl(226, 43%, 10%);
  color: white;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Rubik', sans-serif;
}

#app {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  width: 100%;
  padding: 20px;
}

.dashboard {
  max-width: 1110px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 255px 1fr;
  gap: 30px;
}

.user-card {
  background-color: hsl(235, 46%, 20%);
  border-radius: 15px;
  display: flex;
  flex-direction: column;
}

.user-info {
  background-color: hsl(246, 80%, 60%);
  padding: 35px 30px;
  border-radius: 15px;
  flex: 1;
}

.avatar {
  width: 80px;
  border: 3px solid white;
  border-radius: 50%;
  margin-bottom: 40px;
}

.user-text p {
  color: hsl(236, 100%, 87%);
  font-size: 15px;
  margin: 0 0 5px 0;
}

.user-text h1 {
  font-size: 40px;
  font-weight: 300;
  margin: 0;
  line-height: 1.2;
}

.time-selectors {
  padding: 30px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.time-selectors button {
  background: none;
  border: none;
  color: hsl(235, 45%, 61%);
  font-size: 18px;
  text-align: left;
  cursor: pointer;
  padding: 0;
  transition: color 0.3s ease;
  font-family: inherit;
}

.time-selectors button:hover,
.time-selectors button.active {
  color: white;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

@media (max-width: 800px) {
  .dashboard {
    grid-template-columns: 1fr;
  }

  .user-info {
    display: flex;
    align-items: center;
    gap: 20px;
    padding: 30px;
  }

  .avatar {
    margin-bottom: 0;
    width: 70px;
  }

  .user-text h1 {
    font-size: 24px;
  }

  .time-selectors {
    flex-direction: row;
    justify-content: space-between;
    padding: 25px 30px;
  }

  .cards-grid {
    grid-template-columns: 1fr;
  }
}
</style>
