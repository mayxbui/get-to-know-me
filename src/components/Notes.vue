<template>
  <div class="section">
    <div class="container text-center">
      <h2 class="title">Notes</h2>
      <p class="text">
        I look forward to learning how to make the website responsive and build the back-end.
      </p>
      <p class="text">
        I'm a bit worried about the tight deadline for Project 1, I think we can only develop one page. But I’m excited to give it my best and see how much I can grow through this challenge.
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: "Notes",
};
</script>

<style scoped>
.section {
  background: linear-gradient(135deg, #fff5f6 0%, #ffe8eb 100%);
  padding: 80px 20px;
  position: relative;
  overflow: hidden;
}

.section::before,
.section::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  background: rgba(164, 31, 57, 0.08);
  z-index: 0;
}

.section::before {
  width: 180px;
  height: 180px;
  top: -60px;
  left: -60px;
}

.section::after {
  width: 250px;
  height: 250px;
  bottom: -100px;
  right: -80px;
}


.text {
  max-width: 750px;
  margin: 0 auto 1.2rem auto;
  color: #444;
  font-size: 1.05rem;
  line-height: 1.7;
  text-align: center;
  position: relative;
  z-index: 1;
}
</style>
