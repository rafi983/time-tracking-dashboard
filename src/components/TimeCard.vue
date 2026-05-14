<template>
  <div class="time-card" :class="slug">
    <div class="card-background">
      <img :src="require(`../../images/icon-${slug}.svg`)" alt="icon" />
    </div>
    <div class="card-content">
      <div class="card-header">
        <h2 class="title">{{ item.title }}</h2>
        <button class="menu-btn">
          <img src="../../images/icon-ellipsis.svg" alt="menu" />
        </button>
      </div>
      <div class="card-body">
        <div class="current-time">{{ currentTime }}hrs</div>
        <div class="previous-time">Last {{ timeframeLabel }} - {{ previousTime }}hrs</div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TimeCard',
  props: {
    item: Object,
    timeframe: String
  },
  computed: {
    slug() {
      return this.item.title.toLowerCase().replace(' ', '-');
    },
    currentTime() {
      return this.item.timeframes[this.timeframe].current;
    },
    previousTime() {
      return this.item.timeframes[this.timeframe].previous;
    },
    timeframeLabel() {
      if (this.timeframe === 'daily') return 'Day';
      if (this.timeframe === 'weekly') return 'Week';
      if (this.timeframe === 'monthly') return 'Month';
      return '';
    }
  }
}
</script>

<style scoped>
.time-card {
  border-radius: 15px;
  overflow: hidden;
  position: relative;
  display: flex;
  flex-direction: column;
  padding-top: 40px;
}

.card-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 60px;
  overflow: hidden;
  display: flex;
  justify-content: flex-end;
  padding-right: 20px;
  z-index: 0;
}

.card-background img {
  position: relative;
  top: -10px;
}

.work { background-color: hsl(15, 100%, 70%); }
.play { background-color: hsl(195, 74%, 62%); }
.study { background-color: hsl(348, 100%, 68%); }
.exercise { background-color: hsl(145, 58%, 55%); }
.social { background-color: hsl(264, 64%, 52%); }
.self-care { background-color: hsl(43, 84%, 65%); }

.card-content {
  background-color: hsl(235, 46%, 20%);
  border-radius: 15px;
  padding: 30px;
  position: relative;
  z-index: 1;
  flex: 1;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.card-content:hover {
  background-color: hsl(235, 45%, 35%); /* hover state */
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.title {
  font-size: 18px;
  font-weight: 500;
  margin: 0;
}

.menu-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
}
.menu-btn img:hover {
  filter: brightness(2);
}

.card-body {
  display: flex;
  flex-direction: column;
}

.current-time {
  font-size: 56px;
  font-weight: 300;
  margin-bottom: 10px;
}

.previous-time {
  color: hsl(236, 100%, 87%);
  font-size: 15px;
}

@media (max-width: 600px) {
  .card-body {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
  }
  .current-time {
    font-size: 32px;
    margin-bottom: 0;
  }
}
</style>

