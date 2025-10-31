<template>
    <div class="container">
        <div class="text-center">
            <span class="title text-center">
                Education & Experience
            </span>
        </div>
        <div class="row">
            <div class="col">
                <Helper :data="education"/>
            </div>
            <div class="col">
                <Helper :data="experience"/>
            </div>
        </div>
    </div>
</template>

<script>
import Info from "../Info"
import Helper from "./Helper.vue"

export default{
    name:"Experience",
    components:{
        Helper,
    },
    data(){
        return{
            education:{
                title:"Education",
                data: Info.education,
            },
            experience:{
                title:"Experience",
                data: Info.experience,
            },
        };
    },
};
</script>
<style scoped>
.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 60px 20px;
}

.row {
  display: flex;
  flex-wrap: wrap;
  gap: 3rem;
  justify-content: space-between;
}

.col {
  flex: 1;
  min-width: 300px;
}

/* ul.dot {
  list-style: none;
  padding-left: 30px;
  border-left: 2px solid #d4d9df;
  position: relative;
}

ul.dot > li {
  position: relative;
  margin-bottom: 2rem;
}

ul.dot > li::before {
  content: "";
  position: absolute;
  left: -11px;
  top: 6px;
  width: 14px;
  height: 14px;
  background-color: #a41f39;
  border: 3px solid #fff;
  border-radius: 50%;
  box-shadow: 0 0 0 2px #a41f39;
} */

 ul.helper {
  margin-top: 1rem;
  padding-left: 45px;
  list-style: none;
  position: relative;
}

ul.helper::before {
  content: "";
  position: absolute;
  left: 28px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: #d4d9df;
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
  box-shadow: 0 0 0 2px #a41f39;
}
</style>
