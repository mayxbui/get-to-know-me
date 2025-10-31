<template>
  <div class="row">
    <div class="col">
      <p class="title1">
        {{ data.title }}
      </p>
      <ul 
        class="dot"
        v-for="(t, idx) in data.data"
        :key="t.name"
      >
        <li>
          <div>
            <div class="title2">
              {{ t.name }} - {{ t.place }}
            </div>
            <div class="title3">
              {{ t.degree || t.position }}
            </div>
            <div class="date">{{ t.date }}</div>
            <div style="text-align: justify;">
              {{ t.description }}
            </div>
            <span
              class="badge"
              v-for="s in t.skills"
              :key="s"
            >
              {{ s }}
            </span>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: "Helper",
  props: {
    data: {
      type: Object,
      required: true,
    },
  },
};
</script>

<style scoped>
.title1 {
  font-size: 1.4rem;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 1rem;
}

.title2 {
  font-size: 1.1rem;
  font-weight: 500;
  color: #a41f39;
}

.title3 {
  font-size: 1rem;
  font-weight: 400;
  color: #555;
}

.date {
  font-size: 0.9rem;
  color: #777;
  margin-bottom: 0.5rem;
}

.badge {
  display: inline-block;
  background-color: #f5e4e8;
  color: #a41f39;
  border-radius: 6px;
  padding: 4px 10px;
  font-size: 0.85rem;
  font-weight: 500;
  margin: 3px 4px 0 0;
}

ul.helper {
  position: relative;
  list-style: none;
  margin: 0;
  padding-left: 45px;
}

ul.helper::before {
  content: "";
  position: absolute;
  left: 28px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: #d4d9df;
  z-index: 1;
}

ul.helper > li {
  position: relative;
  margin: 25px 0;
  padding-left: 15px;
}

ul.helper > li::before {
  content: "";
  position: absolute;
  left: 20px;
  top: 6px;
  width: 14px;
  height: 14px;
  background-color: #a41f39;
  border: 3px solid #fff;
  border-radius: 50%;
  z-index: 2;
  box-shadow: 0 0 0 2px #a41f39;
}
</style>
