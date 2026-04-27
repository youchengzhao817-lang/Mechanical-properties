<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Material Explorer</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
/* 🌌 背景 */
body {
  margin: 0;
  font-family: "Segoe UI", sans-serif;
  background: linear-gradient(135deg, #1e3c72, #2a5298);
  color: white;
  text-align: center;
}

/* ✨ 標題 */
h1 {
  margin-top: 60px;
  font-size: 40px;
  letter-spacing: 1px;
}

/* 🔍 輸入框 */
input {
  margin-top: 30px;
  padding: 15px;
  width: 320px;
  border-radius: 30px;
  border: none;
  outline: none;
  font-size: 16px;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}

/* 🧊 Modal 背景 */
.modal {
  display: none;
  position: fixed;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  backdrop-filter: blur(8px);
  background: rgba(0,0,0,0.4);
  animation: fadeIn 0.3s;
}

/* 🧊 卡片 */
.modal-content {
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(15px);
  border-radius: 20px;
  padding: 30px;
  width: 60%;
  margin: 8% auto;
  box-shadow: 0 10px 40px rgba(0,0,0,0.4);
  animation: slideUp 0.4s ease;
}

/* ❌ 關閉 */
.close {
  float: right;
  font-size: 22px;
  cursor: pointer;
}

/* 📊 屬性卡片 */
.property {
  background: rgba(255,255,255,0.15);
  padding: 10px;
  margin: 10px;
  border-radius: 10px;
}

/* ✨ 動畫 */
@keyframes slideUp {
  from { transform: translateY(50px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>
</head>

<body>

<h1>Material Explorer</h1>
<input id="input" placeholder="Fe, SiO2, steel..." />

<!-- 📦 Modal 1 -->
<div id="modal1" class="modal">
  <div class="modal-content">
    <span class="close" onclick="closeModal(1)">×</span>
    <h2 id="title"></h2>
    <p id="type"></p>

    <div id="props"></div>
  </div>
</div>

<!-- 📈 Modal 2 -->
<div id="modal2" class="modal">
  <div class="modal-content">
    <span class="close" onclick="closeModal(2)">×</span>
    <h2>Stress-Strain Curve</h2>
    <canvas id="chart"></canvas>
  </div>
</div>

<script>
let step = 0;

const db = {
  fe:{name:"Iron",type:"Element",fracture:"50 MPa√m",tensile:"370 MPa",young:"211 GPa",poisson:"0.29",
  curve:{strain:[0,0.01,0.02,0.05],stress:[0,200,300,370]}},

  sio2:{name:"Silicon Dioxide",type:"Compound",fracture:"1 MPa√m",tensile:"50 MPa",young:"70 GPa",poisson:"0.17",
  curve:{strain:[0,0.002,0.004],stress:[0,30,50]}},

  steel:{name:"Steel",type:"Alloy",fracture:"50 MPa√m",tensile:"500 MPa",young:"200 GPa",poisson:"0.28",
  curve:{strain:[0,0.01,0.02,0.05],stress:[0,250,400,500]}}
};

document.getElementById("input").addEventListener("keydown", function(e){
  if(e.key==="Enter"){
    const key=this.value.toLowerCase().replace(/\s/g,"");
    const d=db[key];

    if(!d){ alert("Not found"); return; }

    if(step===0){
      showProperties(d);
      step=1;
    } else if(step===1){
      modal1.style.display="none";
      showChart(d);
      step=2;
    } else {
      step=0;
    }
  }
});

function showProperties(d){
  title.innerText=d.name;
  type.innerText=d.type;

  props.innerHTML=`
    <div class="property">Fracture Toughness: ${d.fracture}</div>
    <div class="property">Tensile Strength: ${d.tensile}</div>
    <div class="property">Young's Modulus: ${d.young}</div>
    <div class="property">Poisson Ratio: ${d.poisson}</div>
  `;

  modal1.style.display="block";
}

function showChart(d){
  modal2.style.display="block";

  new Chart(document.getElementById("chart"),{
    type:"line",
    data:{
      labels:d.curve.strain,
      datasets:[{
        label:"Stress (MPa)",
        data:d.curve.stress,
        borderWidth:2
      }]
    }
  });
}

function closeModal(n){
  document.getElementById("modal"+n).style.display="none";
  step=0;
}
</script>

</body>
</html>
