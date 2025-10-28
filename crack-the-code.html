<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>crack-the-code</title>
  <style>
    :root{
      --white:#ffffff;
      --bg:#ffffff;
      --circle-bg: #1f2937;
      --circle-text: #ffffff;
      --muted: #6b7280;
      --success-green: #22c55e;
      --success-yellow: #facc15;
      --success-blue: #3b82f6;
      --success-red: #ef4444;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0}
    body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial;background:var(--bg);color:#0b1220;display:flex;align-items:center;justify-content:center}
    .app{width:100%;max-width:420px;padding:28px}

    .panel{background:var(--white);border-radius:16px;padding:22px;box-shadow:0 8px 30px rgba(2,6,23,0.06)}
    h1{font-size:20px;margin:0 0 6px;text-align:center}
    p.lead{margin:0 0 18px;text-align:center;color:var(--muted)}

    .dots{display:flex;gap:12px;justify-content:center;margin-bottom:20px}
    .dot{width:14px;height:14px;border-radius:50%;border:2px solid #cbd5e1;background:transparent}
    .dot.filled{background:#0b1220;border-color:#0b1220}

    .keypad{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;justify-items:center}
    .key{width:84px;height:84px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:var(--circle-bg);color:var(--circle-text);font-size:28px;cursor:pointer;user-select:none;box-shadow:0 6px 18px rgba(2,6,23,0.08)}
    .key:active{transform:translateY(2px)}
    .key.small{width:64px;height:64px;font-size:20px}

    .bottom-row{display:flex;justify-content:center;gap:18px;margin-top:18px}
    .action{padding:10px 14px;border-radius:10px;border:1px solid #e6eef8;background:transparent;cursor:pointer}

    .message{margin-top:18px;text-align:center;font-weight:700;height:26px}
    .attempts{margin-top:6px;text-align:center;color:var(--muted);font-size:13px}

    .overlay{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;flex-direction:column;color:#07203a;font-size:40px;font-weight:800;z-index:80}

    @keyframes shake{0%{transform:translateX(0)}20%{transform:translateX(-6px)}40%{transform:translateX(6px)}60%{transform:translateX(-4px)}80%{transform:translateX(4px)}100%{transform:translateX(0)}}
    .shake{animation:shake 400ms ease}

    @media (max-width:420px){.key{width:70px;height:70px;font-size:24px}.key.small{width:52px;height:52px}}
  </style>
</head>
<body>
  <div class="app">
    <div class="panel" id="panel">
      <h1>Enter 4‑Digit Code</h1>
      <p class="lead">Enter the right code, then pick the envelope of the colour shown on the screen.</p>

      <div class="dots" id="dots">
        <div class="dot" data-index="0"></div>
        <div class="dot" data-index="1"></div>
        <div class="dot" data-index="2"></div>
        <div class="dot" data-index="3"></div>
      </div>

      <div class="keypad" id="keypad">
        <div class="key">1</div>
        <div class="key">2</div>
        <div class="key">3</div>
        <div class="key">4</div>
        <div class="key">5</div>
        <div class="key">6</div>
        <div class="key">7</div>
        <div class="key">8</div>
        <div class="key">9</div>
        <div class="key small" id="clear">Clear</div>
        <div class="key">0</div>
        <div class="key small" id="del">Del</div>
      </div>

      <div class="message" id="message">&nbsp;</div>
      <div class="attempts" id="attempts">Attempts: 0</div>
    </div>
  </div>

  <div id="overlay" style="display:none"></div>

  <script>
    const codeMap = {
      '7305': { bg: getComputedStyle(document.documentElement).getPropertyValue('--success-green').trim(), text: '#032014' },
      '8493': { bg: getComputedStyle(document.documentElement).getPropertyValue('--success-yellow').trim(), text: '#2b2b00' },
      '5739': { bg: getComputedStyle(document.documentElement).getPropertyValue('--success-blue').trim(), text: '#00193a' },
      '0413': { bg: getComputedStyle(document.documentElement).getPropertyValue('--success-red').trim(), text: '#2b0a0a' }
    };

    const dots = Array.from(document.querySelectorAll('.dot'));
    const keypad = document.getElementById('keypad');
    const messageEl = document.getElementById('message');
    const attemptsEl = document.getElementById('attempts');
    const overlayEl = document.getElementById('overlay');
    const panel = document.getElementById('panel');

    let input = '';
    let attempts = 0;
    let locked = false;

    function updateDots(){
      dots.forEach((d,i)=>{
        d.classList.toggle('filled', i < input.length);
      });
    }

    function setMessage(text, isError){
      messageEl.textContent = text;
      messageEl.style.color = isError ? '#b91c1c' : '#0b1220';
    }

    function resetInput(){
      input = '';
      updateDots();
    }

    function checkCode(){
      if(input.length !== 4) return;
      attempts++;
      attemptsEl.textContent = `Attempts: ${attempts}`;

      if(codeMap[input]){
        const cfg = codeMap[input];
        showSuccess(cfg.bg, cfg.text);
      } else {
        setMessage('WRONG CODE', true);
        panel.classList.add('shake');
        setTimeout(()=>panel.classList.remove('shake'), 420);
        setTimeout(()=>{setMessage('\u00A0');}, 800);
        setTimeout(resetInput, 500);
      }
    }

    function showSuccess(bgColor, textColor){
      locked = true;
      overlayEl.style.display = 'flex';
      overlayEl.className = 'overlay';
      overlayEl.style.background = bgColor;
      overlayEl.style.color = textColor;
      overlayEl.innerHTML = `<div style="text-align:center"><div>WELL DONE</div></div>`;
    }

    keypad.addEventListener('click', (e)=>{
      if(locked) return;
      const key = e.target.closest('.key');
      if(!key) return;
      const val = key.textContent.trim();
      if(key.id === 'clear'){
        resetInput();
        setMessage('\u00A0');
        return;
      }
      if(key.id === 'del'){
        input = input.slice(0,-1);
        updateDots();
        return;
      }
      if(/^\d$/.test(val)){
        if(input.length >=4) return;
        input += val;
        updateDots();
        if(input.length ===4){
          setTimeout(checkCode, 180);
        }
      }
    });

    window.addEventListener('keydown', (e)=>{
      if(locked) return;
      if(e.key === 'Backspace'){
        input = input.slice(0,-1);
        updateDots();
        e.preventDefault();
        return;
      }
      if(e.key === 'Enter'){
        checkCode();
        return;
      }
      if(/^\d$/.test(e.key)){
        if(input.length >=4) return;
        input += e.key;
        updateDots();
        if(input.length ===4){
          setTimeout(checkCode, 120);
        }
      }
    });

    resetInput();
  </script>
</body>
</html>
