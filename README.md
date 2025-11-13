# Hack
Auxílio de mira
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Hack — Demo (Painel de Visão)</title>
<style>
  :root{
    --bg:#0f1724; --card:#0b1220; --accent:#4dd0e1; --muted:#94a3b8;
    --danger:#ff6b6b;
  }
  *{box-sizing:border-box;font-family:Inter,system-ui,Segoe UI,Roboto,Arial,sans-serif}
  body{margin:0;background:linear-gradient(180deg,#071024 0%, #071a2b 100%);color:#e6eef6;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:28px}
  .container{width:100%;max-width:920px}
  .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); border:1px solid rgba(255,255,255,0.04); padding:28px; border-radius:12px; box-shadow:0 8px 30px rgba(2,6,23,0.6)}
  .header{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px}
  .title{display:flex;gap:14px;align-items:center}
  .logo{width:56px;height:56px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#6de6b8);display:flex;align-items:center;justify-content:center;font-weight:700;color:#07202b}
  h1{font-size:20px;margin:0}
  p.lead{margin:4px 0 0;color:var(--muted);font-size:13px}
  .note{font-size:13px;color:var(--muted);margin-bottom:14px}
  .password-screen{display:flex;flex-direction:column;gap:12px;align-items:center;justify-content:center;padding:36px;border-radius:10px;background:linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01));}
  input[type="password"]{padding:12px 14px;border-radius:8px;border:1px solid rgba(255,255,255,0.05);background:transparent;color:inherit;width:100%;max-width:320px}
  button.btn{padding:10px 14px;border-radius:10px;border:0;background:var(--accent);color:#042028;font-weight:600;cursor:pointer}
  button.ghost{background:transparent;border:1px solid rgba(255,255,255,0.04);color:var(--muted);padding:8px 12px;border-radius:8px;cursor:pointer}
  .grid{display:grid;grid-template-columns:1fr 360px;gap:20px}
  .panel{background:var(--card);padding:18px;border-radius:10px;border:1px solid rgba(255,255,255,0.02)}
  .row{display:flex;align-items:center;justify-content:space-between;padding:10px 0;border-bottom:1px dashed rgba(255,255,255,0.02)}
  .row:last-child{border-bottom:0}
  .label{font-size:14px}
  .switch{position:relative;width:54px;height:30px;background:rgba(255,255,255,0.06);border-radius:999px;padding:4px;cursor:pointer}
  .knob{position:absolute;top:4px;left:4px;width:22px;height:22px;border-radius:50%;background:white;transition:all .18s ease}
  .switch.on{background:linear-gradient(90deg,var(--accent),#7be7c9);}
  .switch.on .knob{left:28px;background:#042028}
  .small{font-size:13px;color:var(--muted)}
  .fov-row{display:flex;gap:12px;align-items:center}
  input[type="range"]{width:160px}
  input[type="number"]{width:72px;padding:6px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
  .big-actions{display:flex;gap:12px;margin-top:12px}
  .danger{background:var(--danger);color:#fff}
  .state{font-size:13px;color:var(--muted);margin-top:8px}
  footer{margin-top:12px;color:var(--muted);font-size:13px;text-align:center}
  .credits{font-size:12px;color:var(--muted);text-align:center;margin-top:10px}
  @media (max-width:880px){.grid{grid-template-columns:1fr;}.header{flex-direction:column;align-items:flex-start;gap:12px}}
</style>
</head>
<body>
  <div class="container">
    <div class="card" id="app">
      <div class="header">
        <div class="title">
          <div class="logo">H</div>
          <div>
            <h1>Hack — Painel de Visão (DEMO)</h1>
            <p class="lead">Protótipo visual — painel de opções. <strong>Não realiza nenhuma alteração no jogo.</strong></p>
          </div>
        </div>
        <div>
          <div class="small">Versão demo • Privado</div>
        </div>
      </div>

      <div id="lockScreen" class="password-screen">
        <div style="text-align:center">
          <h2 style="margin:0 0 6px">Acesso protegido</h2>
          <div class="note">Digite a senha para entrar na aba de opções.</div>
        </div>
        <input id="pwd" type="password" placeholder="Senha" aria-label="Senha" />
        <div style="display:flex;gap:8px">
          <button id="enterBtn" class="btn">Entrar</button>
          <button id="clearBtn" class="ghost">Limpar</button>
        </div>
        <div class="small">Dica: senha de demonstração é <code>123456</code>.</div>
      </div>

      <div id="mainPanel" style="display:none">
        <div class="note">Painel com opções — novamente, isto é um **demo visual** que não interage com o jogo.</div>
        <div class="grid">
          <div class="panel">
            <div class="row">
              <div>
                <div class="label">Ativar auxílio</div>
                <div class="small">Simula ativação do auxílio de mira no painel.</div>
              </div>
              <div>
                <div id="assistSwitch" class="switch" role="button" tabindex="0" aria-pressed="false">
                  <div class="knob"></div>
                </div>
              </div>
            </div>

            <div class="row">
              <div>
                <div class="label">Ativar FOV</div>
                <div class="small">Ativa a opção de ajustar FOV.</div>
              </div>
              <div>
                <div id="fovSwitch" class="switch" role="button" tabindex="0" aria-pressed="false">
                  <div class="knob"></div>
                </div>
              </div>
            </div>

            <div class="row">
              <div>
                <div class="label">Definir FOV</div>
                <div class="small">Controle o campo de visão (FOV) do demo.</div>
              </div>
              <div class="fov-row">
                <input id="fovRange" type="range" min="60" max="160" value="90" />
                <input id="fovNumber" type="number" min="60" max="160" value="90" />
              </div>
            </div>

            <div class="row">
              <div>
                <div class="label">Ativar Hack Suprêmio</div>
                <div class="small">Uma opção de destaque (simulada).</div>
              </div>
              <div>
                <div id="supremoSwitch" class="switch" role="button" tabindex="0" aria-pressed="false">
                  <div class="knob"></div>
                </div>
              </div>
            </div>

            <div style="margin-top:12px">
              <div class="big-actions">
                <button id="saveBtn" class="btn">Salvar preferências</button>
                <button id="resetBtn" class="ghost">Resetar</button>
                <a id="freefireBtn" class="btn" href="https://ff.garena.com/" target="_blank" rel="noopener noreferrer">Entrar no Free Fire</a>
                <button id="logoutBtn" class="ghost">Sair</button>
              </div>
              <div id="status" class="state">Status: alterações não salvas</div>
            </div>
          </div>

          <div class="panel">
            <h3 style="margin-top:0">Visualização</h3>
            <div style="height:220px;border-radius:8px;background:linear-gradient(90deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));display:flex;align-items:center;justify-content:center;flex-direction:column">
              <div style="font-size:42px;font-weight:700">Mira</div>
              <div id="vizFov" style="margin-top:10px;color:var(--muted)">FOV atual: <strong>90</strong></div>
              <div id="vizAssist" style="margin-top:12px;color:var(--muted)">Auxílio: <em>desativado</em></div>
              <div id="vizSupremo" style="margin-top:6px;color:var(--muted)">Hack Suprêmio: <em>desativado</em></div>
            </div>

            <div class="credits">
              <div><strong>Demo</strong> — Interface somente para propósitos visuais.</div>
              <div style="margin-top:6px">Dados salvos localmente no seu navegador.</div>
            </div>
          </div>
        </div>

        <footer>
          <div>Uso responsável: este é apenas um protótipo. Não use para atividades de trapaça em jogos.</div>
        </footer>
      </div>
    </div>
  </div>

<script>
(() => {
  // password
  const lock = document.getElementById('lockScreen');
  const main = document.getElementById('mainPanel');
  const pwd = document.getElementById('pwd');
  const enterBtn = document.getElementById('enterBtn');
  const clearBtn = document.getElementById('clearBtn');
  const logoutBtn = document.getElementById('logoutBtn');

  const correct = '123456';

  function showMain(){ lock.style.display='none'; main.style.display='block'; loadState(); }
  function showLock(){ pwd.value=''; lock.style.display='flex'; main.style.display='none'; }

  enterBtn.addEventListener('click', ()=> {
    if(pwd.value === correct) { showMain(); } else { alert('Senha incorreta.'); }
  });
  clearBtn.addEventListener('click', ()=> pwd.value='');
  logoutBtn.addEventListener('click', showLock);

  // switches and controls
  const assistSwitch = document.getElementById('assistSwitch');
  const fovSwitch = document.getElementById('fovSwitch');
  const supremoSwitch = document.getElementById('supremoSwitch');
  const fovRange = document.getElementById('fovRange');
  const fovNumber = document.getElementById('fovNumber');
  const status = document.getElementById('status');
  const vizFov = document.getElementById('vizFov');
  const vizAssist = document.getElementById('vizAssist');
  const vizSupremo = document.getElementById('vizSupremo');
  const saveBtn = document.getElementById('saveBtn');
  const resetBtn = document.getElementById('resetBtn');

  // helper
  function toggleSwitch(el, on){
    if(on) el.classList.add('on'), el.setAttribute('aria-pressed','true');
    else el.classList.remove('on'), el.setAttribute('aria-pressed','false');
    markUnsaved();
  }
  function isOn(el){ return el.classList.contains('on'); }
  function markUnsaved(){ status.textContent = 'Status: alterações não salvas'; }

  // initialize
  [assistSwitch,fovSwitch,supremoSwitch].forEach(s => {
    s.addEventListener('click', ()=> toggleSwitch(s, !isOn(s)));
    s.addEventListener('keydown', e => { if(e.key === 'Enter' || e.key === ' ') { e.preventDefault(); s.click(); }});
  });

  // FOV sync
  fovRange.addEventListener('input', ()=> {
    fovNumber.value = fovRange.value;
    updateViz();
    markUnsaved();
  });
  fovNumber.addEventListener('input', ()=> {
    let v = parseInt(fovNumber.value || 0, 10);
    if(isNaN(v)) v = 90;
    v = Math.max(60, Math.min(160, v));
    fovNumber.value = v;
    fovRange.value = v;
    updateViz();
    markUnsaved();
  });

  function updateViz(){
    vizFov.innerHTML = 'FOV atual: <strong>' + fovRange.value + '</strong>';
    vizAssist.innerHTML = 'Auxílio: <em>' + (isOn(assistSwitch) ? 'ativado' : 'desativado') + '</em>';
    vizSupremo.innerHTML = 'Hack Suprêmio: <em>' + (isOn(supremoSwitch) ? 'ativado' : 'desativado') + '</em>';
  }

  // save / load
  const STORAGE_KEY = 'hack_demo_state_v1';
  saveBtn.addEventListener('click', ()=> {
    const state = {
      assist: isOn(assistSwitch),
      fovEnabled: isOn(fovSwitch),
      supremo: isOn(supremoSwitch),
      fov: parseInt(fovRange.value,10)
    };
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    status.textContent = 'Status: alterações salvas localmente';
  });

  resetBtn.addEventListener('click', ()=> {
    if(confirm('Resetar preferências para os valores padrão?')) {
      localStorage.removeItem(STORAGE_KEY);
      applyState({assist:false, fovEnabled:false, supremo:false, fov:90});
      status.textContent = 'Status: preferências resetadas';
    }
  });

  function loadState(){
    const raw = localStorage.getItem(STORAGE_KEY);
    if(raw){
      try{
        const s = JSON.parse(raw);
        applyState(s);
        status.textContent = 'Status: preferências carregadas';
        return;
      }catch(e){}
    }
    applyState({assist:false, fovEnabled:false, supremo:false, fov:90});
    status.textContent = 'Status: pronto';
  }

  function applyState(s){
    toggleSwitch(assistSwitch, !!s.assist);
    toggleSwitch(fovSwitch, !!s.fovEnabled);
    toggleSwitch(supremoSwitch, !!s.supremo);
    fovRange.value = s.fov || 90;
    fovNumber.value = s.fov || 90;
    updateViz();
  }

  // load default: show lock screen initially
  showLock();

  // convenience: enter with Enter key on password field
  pwd.addEventListener('keydown', e => { if(e.key === 'Enter') enterBtn.click(); });

})();
</script>
</body>
</html>
