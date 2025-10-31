<template>
    <div class="container">
        <div class="row align-tiems-center">
            <div>
                <img src="../assets/avatar.svg" alt="May" class="rounded-circle"/>
            </div>
            <div>
                <span class="title">Hi,</span>
            </div>
            <div>
                <p v-html="description"></p>
            </div>
            <div class="text-center pb-4">
                <button 
                    class="btn btn-outline-secondary" 
                    @click="open('linkedin')">
                    <i class="fab fa-linkedin"></i>
                </button>
                <button
                    class="btn btn-outline-secondary"
                    @click="open('github')">
                    <i class="fab fa-github"></i>
                </button>
            </div>
        </div>
    </div>
</template>

<script>
import Info from "../Info"

export default{
    name: "About",
    data() {
        return{
            name: Info.name,
            description: Info.description,
            linkedin: Info.links.linkedin,
            github: Info.links.github,        
        }
    },
    methods:{
        open(link){
            switch(link){
                case "linkedin":
                    window.open(this.linkedin,"_blank");
                    break;
                case "github":
                    window.open(this.github,"_blank");
                    break;                
            }
        },
    },
};
</script>
<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  gap: 2rem;
  padding: 80px 20px;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #fff5f6 0%, #ffe8eb 100%);
}

.container > * {
  margin-left: auto;
  margin-right: auto;
}

.container::before,
.container::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  background: rgba(164, 31, 57, 0.08);
  z-index: 0;
}
.container::before {
  width: 180px;
  height: 180px;
  top: -60px;
  left: -60px;
}
.container::after {
  width: 250px;
  height: 250px;
  bottom: -100px;
  right: -80px;
}

img {
  width: 250px;
  height: 250px;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  border: 5px solid #fff;
  z-index: 1;
  transition: transform 0.4s ease, box-shadow 0.4s ease;
}
img:hover {
  transform: scale(1.05);
  box-shadow: 0 10px 30px rgba(164, 31, 57, 0.3);
}

.title {
  font-size: 2.4rem;
  font-weight: 600;
  color: #a41f39;
  z-index: 1;
  margin-bottom: 1rem;
}

p {
  font-size: 1.1rem;
  color: #444;
  line-height: 1.8;
  max-width: 800px;
  margin: 0 auto 1rem;
  text-align: center;
  z-index: 1;
}

.text-center {
  text-align: center;
  z-index: 1;
}

.btn {
  border: 2px solid #a41f39;
  color: #a41f39;
  background-color: transparent;
  border-radius: 12px;
  padding: 10px 14px;
  margin: 0 10px;
  transition: all 0.3s ease;
}

.btn i {
  font-size: 1.4rem;
  color: #a41f39;
}

.btn:hover {
  background-color: #a41f39;
  color: #fff;
  transform: translateY(-3px);
}

.btn:hover i {
  color: #fff;
}
</style>
