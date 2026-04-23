<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Smart EV Traffic System</title>
<style>
    body {
        font-family: Arial;
        background: #0f172a;
        color: white;
        text-align: center;
    }

    h1 {
        color: #38bdf8;
    }

    .container {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 20px;
        padding: 20px;
    }

    .signal {
        background: #1e293b;
        padding: 20px;
        border-radius: 15px;
        box-shadow: 0 0 10px #000;
    }

    .light {
        width: 50px;
        height: 50px;
        border-radius: 50%;
        margin: 10px auto;
        background: grey;
    }

    .red { background: red; }
    .yellow { background: yellow; }
    .green { background: lime; }

    .status {
        margin-top: 10px;
        font-size: 18px;
    }

    .ev {
        color: #22c55e;
        font-weight: bold;
    }

    .normal {
        color: #facc15;
    }
</style>
</head>

<body>

<h1>🚦 Smart Traffic System (EV Priority)</h1>

<div id="mode" class="status normal">Mode: NORMAL</div>

<div class="container">

    <div class="signal" id="lane1">
        <h3>Lane 1</h3>
        <div class="light" id="l1r"></div>
        <div class="light" id="l1y"></div>
        <div class="light" id="l1g"></div>
        <p>Traffic: <span id="t1">Low</span></p>
    </div>

    <div class="signal" id="lane2">
        <h3>Lane 2</h3>
        <div class="light" id="l2r"></div>
        <div class="light" id="l2y"></div>
        <div class="light" id="l2g"></div>
        <p>Traffic: <span id="t2">Low</span></p>
    </div>

    <div class="signal" id="lane3">
        <h3>Lane 3</h3>
        <div class="light" id="l3r"></div>
        <div class="light" id="l3y"></div>
        <div class="light" id="l3g"></div>
        <p>Traffic: <span id="t3">Low</span></p>
    </div>

    <div class="signal" id="lane4">
        <h3>Lane 4</h3>
        <div class="light" id="l4r"></div>
        <div class="light" id="l4y"></div>
        <div class="light" id="l4g"></div>
        <p>Traffic: <span id="t4">Low</span></p>
    </div>

</div>

<script>

// Reset all lights
function resetLights() {
    document.querySelectorAll('.light').forEach(l => l.className = 'light');
}

// Normal cycle
let currentLane = 1;

function normalCycle() {
    resetLights();
    
    let lane = currentLane;
    document.getElementById(`l${lane}g`).classList.add("green");

    document.getElementById("mode").innerHTML = "Mode: NORMAL";
    document.getElementById("mode").className = "status normal";

    currentLane = (currentLane % 4) + 1;
}

// EV Priority
function evPriority(lane) {
    resetLights();

    document.getElementById(`l${lane}g`).classList.add("green");

    document.getElementById("mode").innerHTML = "Mode: EV PRIORITY 🚗⚡";
    document.getElementById("mode").className = "status ev";
}

// Simulate traffic density
function randomTraffic() {
    for (let i = 1; i <= 4; i++) {
        let level = ["Low", "Medium", "High"][Math.floor(Math.random()*3)];
        document.getElementById(`t${i}`).innerText = level;
    }
}

// Auto run
setInterval(() => {
    let evDetected = Math.random() < 0.3; // simulate EV

    if (evDetected) {
        let lane = Math.floor(Math.random() * 4) + 1;
        evPriority(lane);
    } else {
        normalCycle();
    }

    randomTraffic();

}, 3000);

</script>

</body>
</html>
