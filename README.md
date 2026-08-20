[safeschool.html](https://github.com/user-attachments/files/31244658/safeschool.html)
<!DOCTYPE html>
<html lang="es">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SafeSchool - Monitor Escolar</title>

<style>

*{
    box-sizing:border-box;
    margin:0;
    padding:0;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#eef3f8;
    color:#172033;
}

/* ================= HEADER ================= */

header{
    background:#102a43;
    color:white;
    padding:18px 30px;

    display:flex;
    justify-content:space-between;
    align-items:center;

    box-shadow:0 3px 12px rgba(0,0,0,.15);
}

.logo{
    display:flex;
    align-items:center;
    gap:12px;
}

.logo-icon{
    width:48px;
    height:48px;

    background:#1e88e5;

    border-radius:12px;

    display:flex;
    justify-content:center;
    align-items:center;

    font-size:25px;
}

.logo h1{
    font-size:25px;
}

.logo p{
    font-size:12px;
    opacity:.8;
}

.connection{
    display:flex;
    align-items:center;
    gap:8px;
    font-size:13px;
}

.online{
    width:10px;
    height:10px;

    background:#2ecc71;

    border-radius:50%;

    box-shadow:0 0 8px #2ecc71;
}

/* ================= MAIN ================= */

main{
    max-width:1500px;
    margin:auto;
    padding:22px;
}

.card{
    background:white;
    border-radius:16px;
    padding:20px;

    box-shadow:0 3px 15px rgba(0,0,0,.07);
}

.card-title{
    font-size:19px;
    font-weight:bold;
    margin-bottom:15px;
}

/* ================= DASHBOARD ================= */

.dashboard{
    display:grid;
    grid-template-columns:1.5fr 1fr;

    gap:20px;

    margin-bottom:20px;
}

.status{
    min-height:150px;

    display:flex;
    justify-content:space-between;
    align-items:center;
}

.status h2{
    font-size:29px;
    margin-bottom:8px;
}

.status p{
    color:#68758a;
}

.status-normal{
    color:#20a05a;
}

.status-warning{
    color:#d58b00;
}

.status-danger{
    color:#d63031;
}

.risk-circle{
    width:120px;
    height:120px;

    border-radius:50%;

    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;

    border:9px solid #2ecc71;
}

.risk-circle span{
    font-size:29px;
    font-weight:bold;
}

.risk-circle small{
    color:#68758a;
}

.risk-green{
    border-color:#2ecc71;
}

.risk-yellow{
    border-color:#f1b500;
}

.risk-red{
    border-color:#e74c3c;
}

/* ================= BUTTONS ================= */

.controls{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:9px;
}

button{
    border:none;
    padding:11px;

    border-radius:9px;

    cursor:pointer;

    font-weight:bold;

    transition:.2s;
}

button:hover{
    transform:translateY(-2px);
}

.btn-normal{
    background:#dff7e8;
    color:#167a42;
}

.btn-sim{
    background:#e6edff;
    color:#304d9a;
}

.btn-danger{
    background:#ffe0e0;
    color:#b42323;
}

.btn-auto{
    background:#7b2cbf;
    color:white;
}

/* ================= BREADCRUMB ================= */

.breadcrumb{
    display:flex;
    align-items:center;
    gap:8px;

    margin-bottom:15px;

    font-size:13px;
    color:#68758a;
}

.breadcrumb span{
    cursor:pointer;
    color:#1e70c9;
}

/* ================= PABELLONES ================= */

.pavilions{
    display:grid;

    grid-template-columns:
    repeat(3,1fr);

    gap:18px;
}

.pavilion{
    background:white;

    border-radius:16px;

    padding:22px;

    cursor:pointer;

    border:3px solid transparent;

    box-shadow:0 3px 15px rgba(0,0,0,.07);

    transition:.25s;
}

.pavilion:hover{
    transform:translateY(-4px);

    box-shadow:
    0 8px 25px rgba(0,0,0,.13);
}

.pavilion-header{
    display:flex;
    justify-content:space-between;
    align-items:center;

    margin-bottom:15px;
}

.pavilion-letter{
    width:52px;
    height:52px;

    border-radius:13px;

    background:#e6f0ff;

    display:flex;
    justify-content:center;
    align-items:center;

    font-size:24px;
    font-weight:bold;

    color:#1769aa;
}

.pavilion h2{
    font-size:22px;
}

.pavilion p{
    color:#68758a;
    font-size:13px;

    line-height:1.5;
}

.pavilion-risk{
    margin-top:18px;

    height:8px;

    background:#e8edf2;

    border-radius:20px;

    overflow:hidden;
}

.pavilion-risk-bar{
    height:100%;

    width:20%;

    background:#2ecc71;
}

/* ================= PABELLON DETALLE ================= */

.detail-layout{
    display:grid;

    grid-template-columns:1.7fr 1fr;

    gap:20px;
}

.rooms-grid{
    display:grid;

    grid-template-columns:
    repeat(5,1fr);

    gap:10px;
}

.room{
    min-height:105px;

    padding:12px;

    border-radius:12px;

    cursor:pointer;

    border:3px solid transparent;

    transition:.2s;

    display:flex;
    flex-direction:column;
    justify-content:space-between;
}

.room:hover{
    transform:scale(1.03);
}

.room h3{
    font-size:13px;
}

.room p{
    font-size:10px;
    color:#68758a;
}

.room-risk{
    font-size:20px;
    font-weight:bold;
}

.zone-green{
    background:#e2f7e9;
    border-color:#75d79a;
}

.zone-yellow{
    background:#fff4d1;
    border-color:#efc74d;
}

.zone-red{
    background:#ffe3e3;
    border-color:#ed8888;
}

/* ================= SPECIAL AREAS ================= */

.special{
    margin-top:20px;

    border-top:1px solid #e5e9ef;

    padding-top:20px;
}

.special-title{
    font-size:16px;
    font-weight:bold;

    margin-bottom:12px;
}

.special-grid{
    display:grid;

    grid-template-columns:
    repeat(3,1fr);

    gap:10px;
}

.special-room{
    padding:15px;

    border-radius:12px;

    cursor:pointer;

    border:3px solid transparent;

    transition:.2s;
}

.special-room:hover{
    transform:translateY(-2px);
}

.special-room h3{
    font-size:14px;
}

.special-room p{
    margin-top:6px;

    font-size:11px;

    color:#68758a;
}

/* ================= PANEL DE MONITOREO ================= */

.monitor-panel{
    min-height:500px;
}

.monitor-icon{
    font-size:45px;

    text-align:center;

    margin:10px 0;
}

.monitor-name{
    text-align:center;

    font-size:23px;

    margin-bottom:5px;
}

.monitor-location{
    text-align:center;

    color:#68758a;

    margin-bottom:18px;
}

.big-risk{
    width:135px;
    height:135px;

    margin:0 auto 20px;

    border-radius:50%;

    border:10px solid #2ecc71;

    display:flex;

    flex-direction:column;

    justify-content:center;

    align-items:center;
}

.big-risk span{
    font-size:33px;
    font-weight:bold;
}

.big-risk small{
    color:#68758a;
}

.sensor-grid{
    display:grid;

    grid-template-columns:
    repeat(2,1fr);

    gap:10px;
}

.sensor{
    background:#f4f7fa;

    border-radius:10px;

    padding:13px;
}

.sensor-title{
    font-size:11px;
    color:#68758a;
}

.sensor-value{
    font-size:20px;
    font-weight:bold;

    margin-top:4px;
}

.recommendation{
    margin-top:15px;

    padding:14px;

    border-left:4px solid #1e88e5;

    background:#eef5ff;

    border-radius:8px;

    font-size:13px;

    line-height:1.5;
}

/* ================= MANUAL CONTROLS ================= */

.manual{
    margin-top:20px;
}

.manual-grid{
    display:grid;

    grid-template-columns:
    repeat(5,1fr);

    gap:15px;
}

.slider-box{
    background:#f4f7fa;

    padding:14px;

    border-radius:10px;
}

.slider-box label{
    font-size:12px;

    color:#68758a;
}

.slider-value{
    font-size:20px;

    font-weight:bold;

    margin-top:5px;
}

input[type=range]{
    width:100%;

    margin-top:8px;
}

/* ================= HISTORIAL ================= */

.history{
    margin-top:20px;

    max-height:230px;

    overflow-y:auto;
}

.history-item{
    display:flex;

    justify-content:space-between;

    padding:10px 0;

    border-bottom:1px solid #e5e9ef;

    font-size:12px;
}

.badge{
    padding:4px 8px;

    border-radius:12px;

    font-size:9px;

    font-weight:bold;
}

.badge-green{
    background:#dff7e8;

    color:#167a42;
}

.badge-yellow{
    background:#fff0c7;

    color:#966800;
}

.badge-red{
    background:#ffe0e0;

    color:#b42323;
}

/* ================= IA ================= */

.ai-box{
    margin-top:20px;

    background:#111827;

    color:white;

    border-radius:15px;

    padding:20px;
}

.ai-title{
    font-size:20px;

    font-weight:bold;

    margin-bottom:15px;
}

.ai-data{
    background:#182235;

    padding:15px;

    border-radius:10px;

    line-height:1.8;

    font-family:monospace;

    font-size:13px;
}

.ai-result{
    background:#263449;

    padding:15px;

    border-radius:10px;

    margin-top:10px;

    line-height:1.5;
}

/* ================= FOOTER ================= */

footer{
    text-align:center;

    padding:25px;

    color:#7b8794;

    font-size:12px;
}

/* ================= RESPONSIVE ================= */

@media(max-width:1100px){

    .dashboard,
    .detail-layout{
        grid-template-columns:1fr;
    }

    .pavilions{
        grid-template-columns:
        repeat(2,1fr);
    }

    .rooms-grid{
        grid-template-columns:
        repeat(4,1fr);
    }

    .manual-grid{
        grid-template-columns:
        repeat(2,1fr);
    }

}

@media(max-width:700px){

    .pavilions{
        grid-template-columns:1fr;
    }

    .rooms-grid{
        grid-template-columns:
        repeat(2,1fr);
    }

    .special-grid{
        grid-template-columns:1fr;
    }

}

</style>

</head>

<body>

<header>

<div class="logo">

<div class="logo-icon">
🛡️
</div>

<div>

<h1>SafeSchool</h1>

<p>
Sistema Inteligente de Prevención y Gestión de Riesgos
</p>

</div>

</div>

<div class="connection">

<div class="online"></div>

Sistema conectado

</div>

</header>


<main>


<!-- ================= DASHBOARD ================= -->

<div class="dashboard">

<div class="card status">

<div>

<div class="card-title">
Estado general del colegio
</div>

<h2 id="globalStatus"
class="status-normal">

🟢 SISTEMA NORMAL

</h2>

<p id="globalDescription">

Todas las zonas se encuentran dentro de los parámetros esperados.

</p>

</div>

<div id="globalCircle"
class="risk-circle risk-green">

<span id="globalRisk">
12%
</span>

<small>
riesgo
</small>

</div>

</div>


<div class="card">

<div class="card-title">
Simulación rápida
</div>

<div class="controls">

<button
class="btn-normal"
onclick="resetSchool()">

🟢 Restablecer

</button>

<button
class="btn-sim"
onclick="temperatureScenario()">

🌡️ Temperatura

</button>

<button
class="btn-sim"
onclick="humidityScenario()">

💧 Humedad

</button>

<button
class="btn-danger"
onclick="smokeScenario()">

💨 Humo

</button>

<button
class="btn-sim"
onclick="crowdScenario()">

👥 Ocupación

</button>

<button
class="btn-danger"
onclick="emergencyScenario()">

🚨 Emergencia

</button>

<button
class="btn-auto"
onclick="automaticSimulation()">

🤖 Simulación automática

</button>

</div>

</div>

</div>


<!-- ================= NAVEGACIÓN ================= -->

<div class="breadcrumb">

<span onclick="showPavilions()">
🏫 Colegio
</span>

<span id="breadcrumbArrow">
</span>

<span id="breadcrumbPavilion">
</span>

</div>


<!-- ================= VISTA PABELLONES ================= -->

<section id="pavilionView">

<div class="card">

<div class="card-title">

🗺️ Mapa general del colegio

</div>

<p style="color:#68758a;margin-bottom:20px">

Selecciona un pabellón para entrar y consultar sus aulas y áreas especiales.

</p>


<div class="pavilions">


<!-- A -->

<div class="pavilion"
onclick="openPavilion('A')">

<div class="pavilion-header">

<div>

<div class="pavilion-letter">
A
</div>

</div>

<div id="riskPavilionA">
🟢
</div>

</div>

<h2>
Pabellón A
</h2>

<p>
20 aulas<br>
Dirección del colegio
</p>

<div class="pavilion-risk">

<div
id="barA"
class="pavilion-risk-bar">
</div>

</div>

</div>


<!-- B -->

<div class="pavilion"
onclick="openPavilion('B')">

<div class="pavilion-header">

<div class="pavilion-letter">
B
</div>

<div id="riskPavilionB">
🟢
</div>

</div>

<h2>
Pabellón B
</h2>

<p>
30 aulas<br>
Biblioteca
</p>

<div class="pavilion-risk">

<div
id="barB"
class="pavilion-risk-bar">
</div>

</div>

</div>


<!-- C -->

<div class="pavilion"
onclick="openPavilion('C')">

<div class="pavilion-header">

<div class="pavilion-letter">
C
</div>

<div id="riskPavilionC">
🟢
</div>

</div>

<h2>
Pabellón C
</h2>

<p>
15 aulas<br>
Laboratorio de Biología<br>
Laboratorio de Química
</p>

<div class="pavilion-risk">

<div
id="barC"
class="pavilion-risk-bar">
</div>

</div>

</div>


<!-- D -->

<div class="pavilion"
onclick="openPavilion('D')">

<div class="pavilion-header">

<div class="pavilion-letter">
D
</div>

<div id="riskPavilionD">
🟢
</div>

</div>

<h2>
Pabellón D
</h2>

<p>
20 aulas
</p>

<div class="pavilion-risk">

<div
id="barD"
class="pavilion-risk-bar">
</div>

</div>

</div>


<!-- E -->

<div class="pavilion"
onclick="openPavilion('E')">

<div class="pavilion-header">

<div class="pavilion-letter">
E
</div>

<div id="riskPavilionE">
🟢
</div>

</div>

<h2>
Pabellón E
</h2>

<p>
25 aulas<br>
2 Biología<br>
2 Química
</p>

<div class="pavilion-risk">

<div
id="barE"
class="pavilion-risk-bar">
</div>

</div>

</div>


<!-- F -->

<div class="pavilion"
onclick="openPavilion('F')">

<div class="pavilion-header">

<div class="pavilion-letter">
F
</div>

<div id="riskPavilionF">
🟢
</div>

</div>

<h2>
Pabellón F
</h2>

<p>
30 aulas<br>
Laboratorio<br>
Bellas Artes<br>
Aula de Bellas Artes
</p>

<div class="pavilion-risk">

<div
id="barF"
class="pavilion-risk-bar">
</div>

</div>

</div>

</div>

</div>

</section>


<!-- ================= VISTA PABELLÓN ================= -->

<section
id="pavilionDetail"
style="display:none">


<div class="detail-layout">


<div class="card">

<div class="card-title"
id="pavilionTitle">

Pabellón A

</div>

<p
id="pavilionDescription"
style="color:#68758a;margin-bottom:20px">

20 aulas + Dirección

</p>


<div
id="roomsGrid"
class="rooms-grid">
</div>


<div
id="specialSection"
class="special">

<div class="special-title">

Áreas especiales

</div>

<div
id="specialGrid"
class="special-grid">
</div>

</div>

</div>


<!-- ================= MONITOR ================= -->

<div class="card monitor-panel">

<div class="card-title">

🔎 Monitor de zona

</div>


<div
id="monitorIcon"
class="monitor-icon">

🏫

</div>


<h2
id="monitorName"
class="monitor-name">

Selecciona un aula

</h2>


<p
id="monitorLocation"
class="monitor-location">

Haz clic en una zona del pabellón.

</p>


<div
id="monitorRiskCircle"
class="big-risk">

<span id="monitorRisk">
--
</span>

<small>
riesgo
</small>

</div>


<div class="sensor-grid">


<div class="sensor">

<div class="sensor-title">
🌡️ Temperatura
</div>

<div
id="monitorTemp"
class="sensor-value">

--

</div>

</div>


<div class="sensor">

<div class="sensor-title">
💧 Humedad
</div>

<div
id="monitorHumidity"
class="sensor-value">

--

</div>

</div>


<div class="sensor">

<div class="sensor-title">
💨 Humo / gases
</div>

<div
id="monitorSmoke"
class="sensor-value">

--

</div>

</div>


<div class="sensor">

<div class="sensor-title">
👥 Ocupación
</div>

<div
id="monitorOccupancy"
class="sensor-value">

--

</div>

</div>


<div class="sensor">

<div class="sensor-title">
🚶 Movimiento
</div>

<div
id="monitorMovement"
class="sensor-value">

--

</div>

</div>


<div class="sensor">

<div class="sensor-title">
🚨 Emergencia
</div>

<div
id="monitorEmergency"
class="sensor-value">

--

</div>

</div>

</div>


<div class="recommendation">

<strong>
🤖 Análisis SafeSchool
</strong>

<br><br>

<span id="recommendation">

Seleccione una zona para analizarla.

</span>

</div>

</div>

</div>


<!-- ================= CONTROLES ================= -->

<div
id="manualControls"
class="card manual"
style="display:none">


<div class="card-title">

🎛️ Control de sensores

</div>

<p style="color:#68758a;font-size:13px;margin-bottom:15px">

Modifica las variables para simular diferentes situaciones.

</p>


<div class="manual-grid">


<div class="slider-box">

<label>
Temperatura
</label>

<div
id="tempValue"
class="slider-value">

24 °C

</div>

<input
id="tempSlider"
type="range"
min="15"
max="45"
value="24"
oninput="manualUpdate()">

</div>


<div class="slider-box">

<label>
Humedad
</label>

<div
id="humidityValue"
class="slider-value">

55%

</div>

<input
id="humiditySlider"
type="range"
min="20"
max="100"
value="55"
oninput="manualUpdate()">

</div>


<div class="slider-box">

<label>
Humo / gases
</label>

<div
id="smokeValue"
class="slider-value">

0

</div>

<input
id="smokeSlider"
type="range"
min="0"
max="100"
value="0"
oninput="manualUpdate()">

</div>


<div class="slider-box">

<label>
Ocupación
</label>

<div
id="occupancyValue"
class="slider-value">

30

</div>

<input
id="occupancySlider"
type="range"
min="0"
max="150"
value="30"
oninput="manualUpdate()">

</div>


<div class="slider-box">

<label>
Movimiento
</label>

<div
id="movementValue"
class="slider-value">

Normal

</div>

<input
id="movementSlider"
type="range"
min="0"
max="100"
value="0"
oninput="manualUpdate()">

</div>

</div>

</div>


<!-- ================= IA ================= -->

<div
id="aiBox"
class="ai-box"
style="display:none">

<div class="ai-title">

🤖 Inteligencia Artificial SafeSchool

</div>


<div class="ai-data">

Pabellón:

<span id="aiPavilion">
--
</span>

<br>

Zona:

<span id="aiZone">
--
</span>

<br>

Temperatura:

<span id="aiTemp">
--
</span>

<br>

Humedad:

<span id="aiHumidity">
--
</span>

<br>

Humo:

<span id="aiSmoke">
--
</span>

<br>

Ocupación:

<span id="aiOccupancy">
--
</span>

</div>


<div class="ai-result">

<strong>
Resultado del análisis
</strong>

<br><br>

<span id="aiResult">

Esperando datos...

</span>

</div>

</div>


<!-- ================= HISTORIAL ================= -->

<div class="card history">

<div class="card-title">

📊 Historial de eventos

</div>

<div id="historyList">

<div class="history-item">

<span>
Sistema iniciado
</span>

<span class="badge badge-green">
NORMAL
</span>

</div>

</div>

</div>


</section>

</main>


<footer>

SafeSchool — Simulación académica

<br>

Mapa inteligente de riesgos escolares

</footer>


<script>

/* ======================================================
   CONFIGURACIÓN DE PABELLONES
====================================================== */

const pavilionInfo={

A:{
    name:"Pabellón A",
    description:"20 aulas + Dirección del colegio",
    classrooms:20,
    special:[
        {
            id:"direccion",
            name:"Dirección",
            icon:"🏢"
        }
    ]
},

B:{
    name:"Pabellón B",
    description:"30 aulas + Biblioteca",
    classrooms:30,
    special:[
        {
            id:"biblioteca",
            name:"Biblioteca",
            icon:"📚"
        }
    ]
},

C:{
    name:"Pabellón C",
    description:"15 aulas + Laboratorio de Biología + Laboratorio de Química",
    classrooms:15,
    special:[
        {
            id:"bio1",
            name:"Laboratorio de Biología",
            icon:"🧬"
        },
        {
            id:"quimica1",
            name:"Laboratorio de Química",
            icon:"⚗️"
        }
    ]
},

D:{
    name:"Pabellón D",
    description:"20 aulas",
    classrooms:20,
    special:[]
},

E:{
    name:"Pabellón E",
    description:"25 aulas + 2 laboratorios de Biología + 2 laboratorios de Química",
    classrooms:25,
    special:[
        {
            id:"bio1",
            name:"Laboratorio de Biología 1",
            icon:"🧬"
        },
        {
            id:"bio2",
            name:"Laboratorio de Biología 2",
            icon:"🧬"
        },
        {
            id:"quimica1",
            name:"Laboratorio de Química 1",
            icon:"⚗️"
        },
        {
            id:"quimica2",
            name:"Laboratorio de Química 2",
            icon:"⚗️"
        }
    ]
},

F:{
    name:"Pabellón F",
    description:"30 aulas + Laboratorio + Bellas Artes + Aula de Bellas Artes",
    classrooms:30,
    special:[
        {
            id:"laboratorio",
            name:"Laboratorio",
            icon:"🔬"
        },
        {
            id:"bellas",
            name:"Zona de Bellas Artes",
            icon:"🎨"
        },
        {
            id:"aulaBellas",
            name:"Aula de Bellas Artes",
            icon:"🖌️"
        }
    ]
}

};


/* ======================================================
   DATOS DE TODAS LAS ZONAS
====================================================== */

const zones={};


/* Crear automáticamente todas las aulas */

Object.keys(pavilionInfo).forEach(p=>{

    for(let i=1;i<=pavilionInfo[p].classrooms;i++){

        const id=
            p+"_AULA_"+i;

        zones[id]={

            pavilion:p,

            name:"Aula "+i,

            icon:"🏫",

            temp:24,

            humidity:55,

            smoke:0,

            occupancy:
                20+Math.floor(Math.random()*20),

            movement:0,

            emergency:false

        };

    }


    pavilionInfo[p].special.forEach(area=>{

        const id=
            p+"_"+area.id;

        zones[id]={

            pavilion:p,

            name:area.name,

            icon:area.icon,

            temp:24,

            humidity:55,

            smoke:0,

            occupancy:20,

            movement:0,

            emergency:false

        };

    });

});


/* ======================================================
   VARIABLES
====================================================== */

let currentPavilion=null;

let currentZone=null;

let automatic=false;


/* ======================================================
   CALCULAR RIESGO
====================================================== */

function calculateRisk(z){

    let risk=5;


    if(z.temp>=30)
        risk+=20;


    if(z.temp>=35)
        risk+=15;


    if(z.humidity>=75)
        risk+=15;


    if(z.smoke>=30)
        risk+=25;


    if(z.smoke>=70)
        risk+=20;


    if(z.occupancy>=70)
        risk+=15;


    if(z.occupancy>=100)
        risk+=15;


    if(z.movement>=60)
        risk+=15;


    if(z.emergency)
        risk=100;


    return Math.min(
        risk,
        100
    );

}


/* ======================================================
   COLOR DE RIESGO
====================================================== */

function riskClass(risk){

    if(risk<40)
        return "zone-green";

    if(risk<70)
        return "zone-yellow";

    return "zone-red";

}


/* ======================================================
   MOSTRAR PABELLONES
====================================================== */

function showPavilions(){

    currentPavilion=null;

    currentZone=null;


    document.getElementById(
        "pavilionView"
    ).style.display="block";


    document.getElementById(
        "pavilionDetail"
    ).style.display="none";


    document.getElementById(
        "breadcrumbArrow"
    ).textContent="";


    document.getElementById(
        "breadcrumbPavilion"
    ).textContent="";


    updatePavilionOverview();

}


/* ======================================================
   ABRIR PABELLÓN
====================================================== */

function openPavilion(letter){

    currentPavilion=letter;


    document.getElementById(
        "pavilionView"
    ).style.display="none";


    document.getElementById(
        "pavilionDetail"
    ).style.display="block";


    document.getElementById(
        "breadcrumbArrow"
    ).textContent="›";


    document.getElementById(
        "breadcrumbPavilion"
    ).textContent=
        pavilionInfo[letter].name;


    document.getElementById(
        "pavilionTitle"
    ).textContent=
        pavilionInfo[letter].name;


    document.getElementById(
        "pavilionDescription"
    ).textContent=
        pavilionInfo[letter].description;


    createRooms(letter);


    createSpecialAreas(letter);


    document.getElementById(
        "manualControls"
    ).style.display="none";


    document.getElementById(
        "aiBox"
    ).style.display="none";


    currentZone=null;

}


/* ======================================================
   CREAR AULAS
====================================================== */

function createRooms(letter){

    const container=
        document.getElementById(
            "roomsGrid"
        );


    container.innerHTML="";


    const total=
        pavilionInfo[
            letter
        ].classrooms;


    for(let i=1;i<=total;i++){

        const id=
            letter+"_AULA_"+i;


        const z=zones[id];

        const risk=
            calculateRisk(z);


        const div=
            document.createElement("div");


        div.className=
            "room "+
            riskClass(risk);


        div.innerHTML=`

            <h3>🏫 Aula ${i}</h3>

            <p>
            Monitoreada
            </p>

            <div class="room-risk">
            ${risk}%
            </div>

        `;


        div.onclick=()=>{

            selectZone(id);

        };


        container.appendChild(div);

    }

}


/* ======================================================
   CREAR ÁREAS ESPECIALES
====================================================== */

function createSpecialAreas(letter){

    const container=
        document.getElementById(
            "specialGrid"
        );


    container.innerHTML="";


    const special=
        pavilionInfo[
            letter
        ].special;


    const section=
        document.getElementById(
            "specialSection"
        );


    if(special.length===0){

        section.style.display="none";

        return;

    }


    section.style.display="block";


    special.forEach(area=>{

        const id=
            letter+"_"+area.id;


        const z=zones[id];


        const risk=
            calculateRisk(z);


        const div=
            document.createElement("div");


        div.className=
            "special-room "+
            riskClass(risk);


        div.innerHTML=`

            <h3>
            ${area.icon}
            ${area.name}
            </h3>

            <p>
            Riesgo actual:
            <strong>${risk}%</strong>
            </p>

        `;


        div.onclick=()=>{

            selectZone(id);

        };


        container.appendChild(div);

    });

}


/* ======================================================
   SELECCIONAR ZONA
====================================================== */

function selectZone(id){

    currentZone=id;


    const z=zones[id];


    document.getElementById(
        "manualControls"
    ).style.display="block";


    document.getElementById(
        "aiBox"
    ).style.display="block";


    updateMonitor();


    addHistory(

        z.name+
        " seleccionada en "+
        pavilionInfo[
            z.pavilion
        ].name,

        "normal"

    );

}


/* ======================================================
   ACTUALIZAR MONITOR
====================================================== */

function updateMonitor(){

    if(!currentZone)
        return;


    const z=
        zones[currentZone];


    const risk=
        calculateRisk(z);


    document.getElementById(
        "monitorIcon"
    ).textContent=z.icon;


    document.getElementById(
        "monitorName"
    ).textContent=z.name;


    document.getElementById(
        "monitorLocation"
    ).textContent=
        pavilionInfo[
            z.pavilion
        ].name;


    document.getElementById(
        "monitorRisk"
    ).textContent=
        risk+"%";


    document.getElementById(
        "monitorTemp"
    ).textContent=
        z.temp+" °C";


    document.getElementById(
        "monitorHumidity"
    ).textContent=
        z.humidity+"%";


    document.getElementById(
        "monitorSmoke"
    ).textContent=
        z.smoke>=70
        ?"ALTO"
        :z.smoke>=30
        ?"MODERADO"
        :"Normal";


    document.getElementById(
        "monitorOccupancy"
    ).textContent=
        z.occupancy+
        " personas";


    document.getElementById(
        "monitorMovement"
    ).textContent=
        z.movement>=60
        ?"ALTO"
        :z.movement>0
        ?"ACTIVO"
        :"Normal";


    document.getElementById(
        "monitorEmergency"
    ).textContent=
        z.emergency
        ?"🚨 SÍ"
        :"No";


    const circle=
        document.getElementById(
            "monitorRiskCircle"
        );


    if(risk<40){

        circle.style.borderColor=
            "#2ecc71";

    }

    else if(risk<70){

        circle.style.borderColor=
            "#f1b500";

    }

    else{

        circle.style.borderColor=
            "#e74c3c";

    }


    updateRecommendation(z,risk);


    updateSliders(z);


    updateAI(z,risk);


    createRooms(z.pavilion);

    createSpecialAreas(z.pavilion);

}


/* ======================================================
   RECOMENDACIÓN
====================================================== */

function updateRecommendation(z,risk){

    let text=
        "Las condiciones actuales son normales.";


    if(risk>=40 && risk<70){

        text=
        "Se recomienda mantener vigilancia y verificar las condiciones del área.";

    }


    if(risk>=70){

        text=
        "RIESGO ALTO: se recomienda verificar inmediatamente el área y aplicar el protocolo correspondiente.";

    }


    if(z.temp>=30){

        text=
        "Temperatura elevada detectada. Se recomienda revisar ventilación y condiciones ambientales.";

    }


    if(z.smoke>=70){

        text=
        "Nivel elevado de humo/gases detectado. Requiere verificación inmediata.";

    }


    if(z.occupancy>=100){

        text=
        "Posible sobreocupación. Se recomienda controlar el flujo de personas.";

    }


    if(z.emergency){

        text=
        "🚨 EMERGENCIA: verificar la situación y aplicar el protocolo de emergencia.";

    }


    document.getElementById(
        "recommendation"
    ).textContent=text;

}


/* ======================================================
   SLIDERS
====================================================== */

function updateSliders(z){

    document.getElementById(
        "tempSlider"
    ).value=z.temp;


    document.getElementById(
        "humiditySlider"
    ).value=z.humidity;


    document.getElementById(
        "smokeSlider"
    ).value=z.smoke;


    document.getElementById(
        "occupancySlider"
    ).value=z.occupancy;


    document.getElementById(
        "movementSlider"
    ).value=z.movement;


    document.getElementById(
        "tempValue"
    ).textContent=
        z.temp+" °C";


    document.getElementById(
        "humidityValue"
    ).textContent=
        z.humidity+"%";


    document.getElementById(
        "smokeValue"
    ).textContent=
        z.smoke;


    document.getElementById(
        "occupancyValue"
    ).textContent=
        z.occupancy;


    document.getElementById(
        "movementValue"
    ).textContent=
        z.movement>0
        ?"Actividad"
        :"Normal";

}


/* ======================================================
   ACTUALIZAR MANUALMENTE
====================================================== */

function manualUpdate(){

    if(!currentZone)
        return;


    const z=
        zones[currentZone];


    z.temp=
        Number(
            document.getElementById(
                "tempSlider"
            ).value
        );


    z.humidity=
        Number(
            document.getElementById(
                "humiditySlider"
            ).value
        );


    z.smoke=
        Number(
            document.getElementById(
                "smokeSlider"
            ).value
        );


    z.occupancy=
        Number(
            document.getElementById(
                "occupancySlider"
            ).value
        );


    z.movement=
        Number(
            document.getElementById(
                "movementSlider"
            ).value
        );


    z.emergency=false;


    updateMonitor();


    updatePavilionOverview();


}


/* ======================================================
   IA
====================================================== */

function updateAI(z,risk){

    document.getElementById(
        "aiPavilion"
    ).textContent=
        pavilionInfo[
            z.pavilion
        ].name;


    document.getElementById(
        "aiZone"
    ).textContent=
        z.name;


    document.getElementById(
        "aiTemp"
    ).textContent=
        z.temp+" °C";


    document.getElementById(
        "aiHumidity"
    ).textContent=
        z.humidity+"%";


    document.getElementById(
        "aiSmoke"
    ).textContent=
        z.smoke;


    document.getElementById(
        "aiOccupancy"
    ).textContent=
        z.occupancy;


    let result=
        "La IA no detecta condiciones anormales.";

    if(risk>=40){

        result=
        "La IA detectó variables anormales y aumentó el índice de riesgo.";

    }


    if(
        z.temp>=30 &&
        z.humidity>=75
    ){

        result=
        "Patrón ambiental detectado: temperatura y humedad elevadas.";

    }


    if(z.smoke>=30){

        result=
        "Se detectó una concentración anormal de humo o gases.";

    }


    if(z.occupancy>=70){

        result=
        "Se detecta una posible concentración elevada de personas.";

    }


    if(
        z.smoke>=50 &&
        z.temp>=30
    ){

        result=
        "Patrón combinado detectado: humo + temperatura elevada.";

    }


    if(z.emergency){

        result=
        "🚨 ALERTA: emergencia activada.";

    }


    document.getElementById(
        "aiResult"
    ).textContent=result;

}


/* ======================================================
   RIESGO DE PABELLONES
====================================================== */

function pavilionRisk(letter){

    const ids=
        Object.keys(zones)
        .filter(
            id=>
            zones[id].pavilion===letter
        );


    const risks=
        ids.map(
            id=>
            calculateRisk(
                zones[id]
            )
        );


    return Math.round(

        risks.reduce(
            (a,b)=>a+b,
            0
        )/risks.length

    );

}


/* ======================================================
   ACTUALIZAR MAPA GENERAL
====================================================== */

function updatePavilionOverview(){

    ["A","B","C","D","E","F"]
    .forEach(letter=>{

        const risk=
            pavilionRisk(letter);


        const icon=
            document.getElementById(
                "riskPavilion"+letter
            );


        const bar=
            document.getElementById(
                "bar"+letter
            );


        if(risk<40){

            icon.textContent="🟢";

        }

        else if(risk<70){

            icon.textContent="🟡";

        }

        else{

            icon.textContent="🔴";

        }


        bar.style.width=
            risk+"%";


        if(risk<40){

            bar.style.background=
                "#2ecc71";

        }

        else if(risk<70){

            bar.style.background=
                "#f1b500";

        }

        else{

            bar.style.background=
                "#e74c3c";

        }

    });


    updateGlobal();

}


/* ======================================================
   RIESGO GENERAL
====================================================== */

function updateGlobal(){

    const risks=
        ["A","B","C","D","E","F"]
        .map(
            p=>pavilionRisk(p)
        );


    const average=
        Math.round(

            risks.reduce(
                (a,b)=>a+b,
                0
            )/risks.length

        );


    document.getElementById(
        "globalRisk"
    ).textContent=
        average+"%";


    const circle=
        document.getElementById(
            "globalCircle"
        );


    if(average<40){

        circle.className=
            "risk-circle risk-green";

    }

    else if(average<70){

        circle.className=
            "risk-circle risk-yellow";

    }

    else{

        circle.className=
            "risk-circle risk-red";

    }


    const status=
        document.getElementById(
            "globalStatus"
        );


    const description=
        document.getElementById(
            "globalDescription"
        );


    if(average<40){

        status.textContent=
            "🟢 SISTEMA NORMAL";

        status.className=
            "status-normal";

        description.textContent=
            "Todas las zonas se encuentran dentro de los parámetros esperados.";

    }

    else if(average<70){

        status.textContent=
            "🟡 ATENCIÓN REQUERIDA";

        status.className=
            "status-warning";

        description.textContent=
            "Se detectaron condiciones que requieren monitoreo.";

    }

    else{

        status.textContent=
            "🔴 RIESGO ALTO";

        status.className=
            "status-danger";

        description.textContent=
            "Se detectaron condiciones de riesgo elevado.";

    }

}


/* ======================================================
   ESCENARIOS
====================================================== */

function temperatureScenario(){

    const z=
        zones["C_AULA_7"];

    z.temp=36;

    z.humidity=82;


    openPavilion("C");

    selectZone("C_AULA_7");


    addHistory(
        "Temperatura elevada en Pabellón C - Aula 7",
        "warning"
    );

}


function humidityScenario(){

    const z=
        zones["B_AULA_15"];

    z.temp=31;

    z.humidity=90;


    openPavilion("B");

    selectZone("B_AULA_15");


    addHistory(
        "Humedad elevada en Pabellón B - Aula 15",
        "warning"
    );

}


function smokeScenario(){

    const z=
        zones["E_bio1"];

    z.smoke=90;

    z.temp=35;


    openPavilion("E");

    selectZone("E_bio1");


    addHistory(
        "Humo detectado en Laboratorio de Biología 1 - Pabellón E",
        "danger"
    );

}


function crowdScenario(){

    const z=
        zones["F_AULA_25"];

    z.occupancy=140;


    openPavilion("F");

    selectZone("F_AULA_25");


    addHistory(
        "Posible sobreocupación en Pabellón F",
        "danger"
    );

}


function emergencyScenario(){

    const z=
        zones["A_AULA_10"];

    z.emergency=true;

    z.movement=90;


    openPavilion("A");

    selectZone("A_AULA_10");


    addHistory(
        "🚨 Emergencia en Pabellón A - Aula 10",
        "danger"
    );

}


/* ======================================================
   RESTABLECER
====================================================== */

function resetSchool(){

    Object.values(zones)
    .forEach(z=>{

        z.temp=24;

        z.humidity=55;

        z.smoke=0;

        z.movement=0;

        z.emergency=false;

    });


    updatePavilionOverview();


    if(currentZone){

        updateMonitor();

    }


    addHistory(
        "Sistema restablecido",
        "normal"
    );

}


/* ======================================================
   SIMULACIÓN AUTOMÁTICA
====================================================== */

function automaticSimulation(){

    if(automatic)
        return;


    automatic=true;


    const scenarios=[

        temperatureScenario,

        humidityScenario,

        smokeScenario,

        crowdScenario,

        emergencyScenario,

        resetSchool

    ];


    let index=0;


    const timer=
        setInterval(()=>{

            scenarios[index]();

            index++;


            if(index>=scenarios.length){

                clearInterval(timer);

                automatic=false;

            }

        },3000);

}


/* ======================================================
   HISTORIAL
====================================================== */

function addHistory(text,type){

    const container=
        document.getElementById(
            "historyList"
        );


    const div=
        document.createElement(
            "div"
        );


    div.className=
        "history-item";


    let badge=
        "badge-green";

    let label=
        "NORMAL";


    if(type==="warning"){

        badge="badge-yellow";

        label="ATENCIÓN";

    }


    if(type==="danger"){

        badge="badge-red";

        label="ALERTA";

    }


    div.innerHTML=`

        <span>
        ${new Date().toLocaleTimeString()}
        — ${text}
        </span>

        <span class="badge ${badge}">
        ${label}
        </span>

    `;


    container.prepend(div);

}


/* ======================================================
   INICIAR
====================================================== */

updatePavilionOverview();

</script>

</body>
</html>
