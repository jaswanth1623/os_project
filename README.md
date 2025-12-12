<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Real-Time Multithreaded Simulator (Student Project)</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; }
    body { margin: 0; background: #0b1020; color: #f5f5f5; }
    #app { display: flex; height: 100vh; }

    .sidebar {
      width: 280px;
      background: #12182a;
      padding: 12px 12px 16px;
      border-right: 1px solid #252a3a;
      overflow-y: auto;
    }

    .main {
      flex: 1;
      display: flex;
      flex-direction: column;
      padding: 10px 12px;
      gap: 10px;
    }

    h1 {
      font-size: 18px;
      margin: 0 0 10px;
      color: #e0e7ff;
      text-align: center;
    }

    h2 {
      font-size: 14px;
      margin: 8px 0;
      color: #c7d2fe;
    }

    label { font-size: 12px; color: #d1d5db; }

    select, input[type="number"] {
      width: 100%;
      padding: 4px 6px;
      margin-top: 2px;
      margin-bottom: 8px;
      border-radius: 4px;
      border: 1px solid #374151;
      background: #111827;
      color: #e5e7eb;
      font-size: 12px;
    }

    button {
      padding: 6px 10px;
      margin: 3px 4px 3px 0;
      border-radius: 4px;
      border: none;
      font-size: 12px;
      cursor: pointer;
      background: #2563eb;
      color: #f9fafb;
      transition: background 0.15s, transform 0.05s;
    }
    button.secondary { background: #4b5563; }
    button.danger    { background: #b91c1c; }
    button:active { transform: scale(0.97); }
    button:disabled { opacity: 0.5; cursor: default; }

    .section {
      border: 1px solid #1f2937;
      border-radius: 6px;
      padding: 8px;
      margin-bottom: 8px;
      background: #020617;
    }

    .thread-list {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      max-height: 150px;
      overflow-y: auto;
    }

    .thread-card {
      min-width: 150px;
      padding: 6px;
      border-radius: 6px;
      background: #111827;
      border: 1px solid #1f2937;
      font-size: 11px;
    }

    .thread-name {
      display: flex;
      justify-content: space-between;
      margin-bottom: 4px;
      font-weight: 600;
    }

    .badge {
      padding: 1px 6px;
      border-radius: 999px;
      font-size: 10px;
      text-transform: uppercase;
    }

    .state-READY      { background: #1d4ed8; }
    .state-RUNNING    { background: #b91c1c; }
    .state-BLOCKED    { background: #d97706; }
    .state-TERMINATED { background: #6b7280; }
    .state-NEW        { background: #047857; }

    .mapping {
      display: flex;
      gap: 16px;
      padding: 8px;
      border-radius: 6px;
      background: #020617;
      border: 1px solid #1f2937;
      min-height: 150px;
    }

    .mapping-column {
      flex: 1;
    }

    .kernel {
      margin-bottom: 6px;
      padding: 4px 6px;
      border-radius: 4px;
      background: #111827;
      border: 1px solid #1f2937;
      font-size: 11px;
    }

    .kernel-title {
      font-size: 11px;
      font-weight: 600;
      margin-bottom: 4px;
      color: #e5e7eb;
    }

    .kernel-threads {
      font-size: 11px;
      color: #9ca3af;
    }

    .timeline-container {
      flex: 1;
      border-radius: 6px;
      background: #020617;
      border: 1px solid #1f2937;
      padding: 6px;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .timeline-header {
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      color: #9ca3af;
      margin-bottom: 4px;
    }

    #timeline {
      flex: 1;
      background: #020617;
      border-radius: 4px;
    }

    .log {
      height: 140px;
      background: #020617;
      border-radius: 6px;
      border: 1px solid #1f2937;
      padding: 6px;
      font-size: 11px;
      overflow-y: auto;
      white-space: pre-wrap;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
    }

    .stat-row {
      font-size: 11px;
      color: #9ca3af;
      display: flex;
      justify-content: space-between;
      margin-top: 4px;
    }

  </style>
</head>
<body>
<div id="app">
  <div class="sidebar">
    <h1>OS Project: Multithreaded Simulator</h1>

    <div class="section">
      <h2>Configuration</h2>
      <label>Mapping Model</label>
      <select id="mappingSelect">
        <option value="MTO">Many-to-One</option>
        <option value="OTM">One-to-Many</option>
        <option value="MTM">Many-to-Many</option>
      </select>

      <label>Scheduler</label>
      <select id="schedulerSelect">
        <option value="FCFS">FCFS</option>
        <option value="RR">Round Robin</option>
        <option value="PRIORITY">Priority</option>
      </select>

      <label>RR Quantum (ms)</label>
      <input type="number" id="quantumInput" value="50" min="10" step="10" />

      <label>Kernel Threads (for Many-to-Many)</label>
      <input type="number" id="kernelCountInput" value="2" min="1" max="4" />
    </div>

    <div class="section">
      <h2>Create Thread</h2>
      <label>Name</label>
      <input type="text" id="threadNameInput" value="T" />
      <label>Total Time (ms)</label>
      <input type="number" id="threadTimeInput" value="200" min="50" step="50" />
      <label>Priority (1-10)</label>
      <input type="number" id="threadPriorityInput" value="5" min="1" max="10" />
      <button id="addThreadBtn">Add Thread</button>
      <button id="demoBtn" class="secondary">Load Demo 3 Threads</button>
    </div>

    <div class="section">
      <h2>Simulation Control</h2>
      <button id="runBtn">Run</button>
      <button id="stepBtn" class="secondary">Step</button>
      <button id="resetBtn" class="danger">Reset</button>

      <div class="stat-row">
        <span>Time (ms)</span><span id="timeLabel">0</span>
      </div>
      <div class="stat-row">
        <span>Context Switches</span><span id="csLabel">0</span>
      </div>
    </div>
  </div>

  <div class="main">
    <div class="section">
      <h2>Threads</h2>
      <div id="threadList" class="thread-list"></div>
    </div>

    <div class="mapping">
      <div class="mapping-column">
        <h2>User Threads → Kernel Threads</h2>
        <div id="mappingInfo"></div>
      </div>
      <div class="mapping-column timeline-container">
        <div class="timeline-header">
          <span>CPU Timeline (Gantt View)</span>
          <span style="font-size:10px;">T1=Blue, T2=Orange, T3=Green, Others=Gray</span>
        </div>
        <canvas id="timeline"></canvas>
      </div>
    </div>

    <div class="section">
      <h2>Event Log</h2>
      <div id="log" class="log"></div>
    </div>
  </div>
</div>

<script>
  // ---------------- Simulation Core ----------------

  const STATE = {
    NEW: "NEW",
    READY: "READY",
    RUNNING: "RUNNING",
    BLOCKED: "BLOCKED",
    TERMINATED: "TERMINATED"
  };

  let threads = [];
  let kernels = [];
  let nextTid = 1;
  let nextKid = 1;
  let timeMs = 0;
  let quantumMs = 50;
  let contextSwitches = 0;
  let schedulerType = "FCFS";
  let mappingModel = "MTO"; // MTO, OTM, MTM
  let kernelCountMTM = 2;
  let running = false;
  let runInterval = null;
  let ganttEvents = []; // {start,end,kid,tid,color}

  const colorsByTid = {
    1: "#3b82f6", // blue
    2: "#f97316", // orange
    3: "#22c55e"  // green
  };

  const logEl = document.getElementById("log");
  const threadListEl = document.getElementById("threadList");
  const mappingInfoEl = document.getElementById("mappingInfo");
  const timelineCanvas = document.getElementById("timeline");
  const timeLabel = document.getElementById("timeLabel");
  const csLabel = document.getElementById("csLabel");

  function log(msg) {
    logEl.textContent += `[${timeMs} ms] ${msg}\n`;
    logEl.scrollTop = logEl.scrollHeight;
  }

  function resetSim() {
    threads = [];
    kernels = [];
    nextTid = 1;
    nextKid = 1;
    timeMs = 0;
    contextSwitches = 0;
    ganttEvents = [];
    clearInterval(runInterval);
    running = false;
    document.getElementById("runBtn").textContent = "Run";
    initKernels();
    renderAll();
    logEl.textContent = "";
    log("Simulator reset.");
  }

  function initKernels() {
    kernels = [];
    nextKid = 1;
    if (mappingModel === "MTO") {
      addKernel();
    } else if (mappingModel === "OTM") {
      // one kernel per thread (created dynamically when thread added)
      addKernel(); // at least one
    } else if (mappingModel === "MTM") {
      for (let i = 0; i < kernelCountMTM; i++) addKernel();
    }
  }

  function addKernel() {
    kernels.push({ id: nextKid++, runningTid: null });
  }

  function addThread(name, totalTime, priority) {
    const tid = nextTid++;
    const t = {
      id: tid,
      name: name || "T" + tid,
      totalTime: totalTime,
      remaining: totalTime,
      priority: priority,
      state: STATE.READY,
      assignedKernel: null
    };

    // Mapping
    if (mappingModel === "MTO") {
      if (kernels.length === 0) addKernel();
      t.assignedKernel = kernels[0].id;
    } else if (mappingModel === "OTM") {
      const kid = addKernel();
      t.assignedKernel = kid;
    } else { // MTM
      if (kernels.length === 0) {
        for (let i = 0; i < kernelCountMTM; i++) addKernel();
      }
      const idx = (tid - 1) % kernels.length;
      t.assignedKernel = kernels[idx].id;
    }

    threads.push(t);
    log(`Thread ${t.name}(T${t.id}) created (time=${totalTime}ms, prio=${priority})`);
    renderAll();
  }

  function getReadyThreads() {
    return threads.filter(t => t.state === STATE.READY);
  }

  function chooseNextThreadForKernel(k) {
    const candidates = threads.filter(t =>
      t.assignedKernel === k.id && t.state === STATE.READY
    );
    if (candidates.length === 0) return null;

    if (schedulerType === "FCFS") {
      // oldest by id
      return candidates[0];
    } else if (schedulerType === "RR") {
      // simple: rotate by id
      candidates.sort((a, b) => a.id - b.id);
      const lastId = k.runningTid;
      if (lastId == null) return candidates[0];
      const idx = candidates.findIndex(t => t.id === lastId);
      if (idx === -1 || idx === candidates.length - 1) return candidates[0];
      return candidates[idx + 1];
    } else if (schedulerType === "PRIORITY") {
      candidates.sort((a, b) => b.priority - a.priority || a.id - b.id);
      return candidates[0];
    }
    return null;
  }

  function stepSimulation() {
    if (threads.length === 0) {
      log("No threads. Create some threads first.");
      return;
    }

    // if all terminated, stop
    if (threads.every(t => t.state === STATE.TERMINATED)) {
      log("All threads terminated. Simulation complete.");
      running = false;
      clearInterval(runInterval);
      document.getElementById("runBtn").textContent = "Run";
      renderAll();
      return;
    }

    // schedule
    kernels.forEach(k => {
      const next = chooseNextThreadForKernel(k);
      if (!next) {
        k.runningTid = null;
        return;
      }
      if (k.runningTid !== next.id) {
        contextSwitches++;
        log(`K${k.id} context switch → ${next.name}(T${next.id})`);
      }
      k.runningTid = next.id;
      next.state = STATE.RUNNING;
    });

    // run each kernel quantum
    const dt = quantumMs;
    kernels.forEach(k => {
      const tid = k.runningTid;
      if (tid == null) return;
      const t = threads.find(x => x.id === tid);
      const runFor = Math.min(dt, t.remaining);
      t.remaining -= runFor;
      ganttEvents.push({
        start: timeMs,
        end: timeMs + runFor,
        kid: k.id,
        tid: t.id,
        color: colorsByTid[t.id] || "#9ca3af"
      });
      log(`K${k.id} ran ${t.name}(T${t.id}) for ${runFor}ms (rem=${t.remaining}ms)`);

      if (t.remaining <= 0) {
        t.state = STATE.TERMINATED;
        t.remaining = 0;
        k.runningTid = null;
        log(`${t.name}(T${t.id}) TERMINATED`);
      } else {
        t.state = STATE.READY;
      }
    });

    timeMs += dt;
    renderAll();
  }

  // ---------------- Rendering ----------------

  function renderThreads() {
    threadListEl.innerHTML = "";
    threads.forEach(t => {
      const card = document.createElement("div");
      card.className = "thread-card";

      const header = document.createElement("div");
      header.className = "thread-name";
      header.innerHTML = `<span>${t.name} (T${t.id})</span><span>Prio ${t.priority}</span>`;
      card.appendChild(header);

      const badge = document.createElement("span");
      badge.className = "badge state-" + t.state;
      badge.textContent = t.state;
      card.appendChild(badge);

      const body = document.createElement("div");
      body.style.marginTop = "4px";
      body.innerHTML =
        `CPU: ${t.totalTime - t.remaining}/${t.totalTime} ms<br>` +
        `Remaining: ${t.remaining} ms<br>` +
        `Kernel: K${t.assignedKernel}`;
      card.appendChild(body);

      threadListEl.appendChild(card);
    });
  }

  function renderMapping() {
    mappingInfoEl.innerHTML = "";
    if (kernels.length === 0) return;
    kernels.forEach(k => {
      const box = document.createElement("div");
      box.className = "kernel";
      const title = document.createElement("div");
      title.className = "kernel-title";
      title.textContent = `Kernel Thread K${k.id}`;
      box.appendChild(title);

      const list = document.createElement("div");
      list.className = "kernel-threads";
      const assigned = threads.filter(t => t.assignedKernel === k.id);
      const names = assigned.map(t => `${t.name}(T${t.id})`).join(", ") || "No threads assigned";
      list.textContent = `Assigned: ${names}`;
      box.appendChild(list);

      const running = document.createElement("div");
      running.className = "kernel-threads";
      running.textContent = `Running: ${k.runningTid ? "T" + k.runningTid : "None"}`;
      box.appendChild(running);

      mappingInfoEl.appendChild(box);
    });
  }

  function renderTimeline() {
    const width = timelineCanvas.clientWidth || 600;
    const height = 150;
    timelineCanvas.width = width;
    timelineCanvas.height = height;
    const ctx = timelineCanvas.getContext("2d");

    ctx.fillStyle = "#020617";
    ctx.fillRect(0, 0, width, height);

    if (ganttEvents.length === 0) {
      ctx.fillStyle = "#6b7280";
      ctx.font = "11px sans-serif";
      ctx.fillText("No CPU activity yet. Press Run or Step.", 10, height / 2);
      return;
    }

    const minT = Math.min(...ganttEvents.map(e => e.start));
    const maxT = Math.max(...ganttEvents.map(e => e.end));
    const span = maxT - minT || 1;
    const laneHeight = 20;
    const lanePadding = 6;

    const uniqueKids = [...new Set(ganttEvents.map(e => e.kid))];
    const kidIndex = Object.fromEntries(uniqueKids.map((k, i) => [k, i]));

    // Draw lanes
    ctx.font = "11px sans-serif";
    uniqueKids.forEach(kid => {
      const i = kidIndex[kid];
      const y = lanePadding + i * (laneHeight + lanePadding);
      ctx.strokeStyle = "#374151";
      ctx.beginPath();
      ctx.moveTo(40, y + laneHeight / 2);
      ctx.lineTo(width - 10, y + laneHeight / 2);
      ctx.stroke();

      ctx.fillStyle = "#9ca3af";
      ctx.fillText("K" + kid, 10, y + laneHeight / 2 + 4);
    });

    // Draw segments
    ganttEvents.forEach(e => {
      const i = kidIndex[e.kid];
      const y = lanePadding + i * (laneHeight + lanePadding);
      const x1 = 40 + ( (e.start - minT) / span ) * (width - 60);
      const x2 = 40 + ( (e.end   - minT) / span ) * (width - 60);
      ctx.fillStyle = e.color;
      ctx.fillRect(x1, y, x2 - x1, laneHeight);
      ctx.fillStyle = "#f9fafb";
      ctx.font = "10px sans-serif";
      ctx.fillText("T" + e.tid, x1 + 2, y + laneHeight / 2 + 3);
    });

    // Time axis label
    ctx.fillStyle = "#9ca3af";
    ctx.fillText(`Time: ${minT} ms → ${maxT} ms`, width - 160, height - 6);
  }

  function renderAll() {
    renderThreads();
    renderMapping();
    renderTimeline();
    timeLabel.textContent = timeMs;
    csLabel.textContent = contextSwitches;
  }

  // ---------------- UI Events ----------------

  document.getElementById("mappingSelect").addEventListener("change", (e) => {
    mappingModel = e.target.value;
    kernelCountMTM = parseInt(document.getElementById("kernelCountInput").value || "2", 10);
    initKernels();
    // reassign all threads
    const oldThreads = [...threads];
    threads = [];
    nextTid = 1;
    oldThreads.forEach(t => {
      addThread(t.name, t.totalTime, t.priority);
    });
    renderAll();
  });

  document.getElementById("schedulerSelect").addEventListener("change", (e) => {
    schedulerType = e.target.value;
    log(`Scheduler set to ${schedulerType}`);
  });

  document.getElementById("quantumInput").addEventListener("change", (e) => {
    quantumMs = parseInt(e.target.value || "50", 10);
    log(`Quantum set to ${quantumMs} ms`);
  });

  document.getElementById("kernelCountInput").addEventListener("change", (e) => {
    kernelCountMTM = parseInt(e.target.value || "2", 10);
    if (mappingModel === "MTM") {
      initKernels();
      const oldThreads = [...threads];
      threads = [];
      nextTid = 1;
      oldThreads.forEach(t => {
        addThread(t.name, t.totalTime, t.priority);
      });
      renderAll();
    }
  });

  document.getElementById("addThreadBtn").addEventListener("click", () => {
    const name = document.getElementById("threadNameInput").value.trim() || "T";
    const total = parseInt(document.getElementById("threadTimeInput").value || "200", 10);
    const prio = parseInt(document.getElementById("threadPriorityInput").value || "5", 10);
    addThread(name, total, prio);
  });

  document.getElementById("demoBtn").addEventListener("click", () => {
    resetSim();
    mappingModel = document.getElementById("mappingSelect").value;
    schedulerType = document.getElementById("schedulerSelect").value;
    quantumMs = parseInt(document.getElementById("quantumInput").value || "50", 10);
    initKernels();
    addThread("A", 200, 5);
    addThread("B", 300, 8);
    addThread("C", 150, 3);
    log("Demo scenario loaded: 3 threads (A,B,C).");
  });

  document.getElementById("stepBtn").addEventListener("click", () => {
    stepSimulation();
  });

  document.getElementById("runBtn").addEventListener("click", () => {
    if (!running) {
      running = true;
      document.getElementById("runBtn").textContent = "Pause";
      runInterval = setInterval(() => {
        stepSimulation();
      }, 300);
    } else {
      running = false;
      document.getElementById("runBtn").textContent = "Run";
      clearInterval(runInterval);
    }
  });

  document.getElementById("resetBtn").addEventListener("click", () => {
    resetSim();
  });

  // Initialize
  initKernels();
  renderAll();
  log("Web-based multithreading simulator initialized.");
</script>
</body>
</html>
