# Aux-lio-pain
doctype html>
<html lang="pt">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>SCRIPT (style)</title>
  <style>
    body {
      background-color: black;
      color: white;
      font-family: 'Arial', sans-serif;
      text-align: center;
      padding: 20px;
    }
    .container {
      width: 90%;
      max-width: 380px;
      background: linear-gradient(135deg, #330000, #1a0000);
      padding: 15px;
      border-radius: 12px;
      border: 2px solid #ff1a1a;
      box-shadow: 0 0 10px #ff1a1a;
      margin: 0 auto;
    }
    h3 {
      font-size: 16px;
      font-weight: bold;
      letter-spacing: 1px;
      color: #ff1a1a;
      margin-bottom: 10px;
    }
    .tabs {
      display: flex;
      justify-content: space-between;
      margin-bottom: 5px;
    }
    .tab {
      flex: 1;
      padding: 6px;
      cursor: pointer;
      background: #1C1C1C;
      color: white;
      border-radius: 10px;
      margin: 2px;
      text-align: center;
      font-weight: bold;
      transition: 0.3s;
      font-size: 14px;
    }
    .tab.active {
      background: linear-gradient(135deg, #990000, #ff1a1a);
      box-shadow: 0 0 6px #ff1a1a;
    }
    .content {
      display: none;
      padding-top: 8px;
    }
    .content.active {
      display: block;
    }
    .option {
      display: flex;
      align-items: center;
      margin: 5px 0;
      font-size: 14px;
      font-weight: bold;
      transition: background 0.3s ease, box-shadow 0.3s ease;
      padding: 4px 8px;
      border-radius: 8px;
    }
    .option input {
      margin-right: 8px;
      transform: scale(1.2);
      accent-color: #ff1a1a;
    }
    .option.active {
      background: rgba(255, 26, 26, 0.1);
      box-shadow: 0 0 10px rgba(255, 26, 26, 0.8);
      animation: pulse 1.2s infinite;
    }
    @keyframes pulse {
      0% { box-shadow: 0 0 5px rgba(255, 26, 26, 0.6); }
      50% { box-shadow: 0 0 12px rgba(255, 26, 26, 1); }
      100% { box-shadow: 0 0 5px rgba(255, 26, 26, 0.6); }
    }
    .slider-container {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin: 8px 0;
    }
    .slider {
      flex: 1;
      accent-color: #ff1a1a;
      height: 4px;
      border-radius: 8px;
      box-shadow: 0 0 6px rgba(255, 26, 26, 0.8);
    }
    .dropdown {
      width: 100%;
      padding: 8px;
      background: #1a0000;
      border: 1px solid #ff1a1a;
      color: white;
      border-radius: 6px;
      margin: 8px 0;
      font-weight: bold;
      font-size: 14px;
      text-align: center;
    }
    .radio-container {
      display: flex;
      justify-content: space-around;
      margin: 8px 0;
    }
    h4 {
      font-size: 14px;
      margin-bottom: 6px;
      color: #ff1a1a;
    }
    .radio-container label {
      font-size: 14px;
      font-weight: bold;
      color: white;
      padding: 5px 10px;
      border-radius: 6px;
      transition: 0.3s;
    }
    .radio-container input:checked + label {
      background: #ff1a1a;
      box-shadow: 0 0 8px #ff1a1a;
    }
    .button {
      width: 100%;
      padding: 12px;
      background: linear-gradient(135deg, #990000, #660000);
      border: none;
      color: white;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 8px;
      box-shadow: 0 0 10px #ff1a1a;
      transition: 0.3s ease-in-out;
      font-size: 12px;
    }
    .button:hover {
      background: linear-gradient(135deg, #ff1a1a, #800000);
      box-shadow: 0 0 15px #ff3333;
      transform: scale(1.05);
    }
    .button:active {
      transform: scale(0.95);
    }
    .footer {
      margin-top: 20px;
      font-size: 12px;
      color: #ff1a1a;
      text-shadow: 0 0 5px #ff1a1a;
    }
  </style>
 </head>
 <body>
  <div class="container">
   <h3>(seu titulo)</h3>
   <div class="tabs">
    <div class="tab active">Aimbot</div>
    <div class="tab">Config</div>
    <div class="tab">Extra</div>
   </div>
   <!-- AIMBOT -->
   <div class="content active">
    <div class="option">
     <input type="checkbox" id="aimtrigger"> <label for="aimtrigger">Silent Aim</label>
    </div>
    <div class="option">
     <input type="checkbox" id="aimsmooth"> <label for="aimsmooth">AimSmooth</label>
    </div>
    <div class="option">
     <input type="checkbox" id="Precision"> <label for="Precision">Precision</label>
    </div>
    <div class="slider-container">
     <input type="range" id="fovRange" class="slider" min="1" max="10" value="5"> <span id="fovValue">Fov 5</span>
    </div>
    <select class="dropdown" id="auxilioType"> <option>Auxilio Head</option> <option>Auxilio Neck</option> </select> <select class="dropdown"> <option>Prioridade: Cabeça</option> <option>Prioridade: Pescoço</option> <option>Prioridade: Peito</option> </select>
    <h4>Tipo de Aimbot:</h4>
    <div class="radio-container">
     <input type="radio" name="aimlockType" id="atirar" checked> <label for="atirar">Ao Atirar</label> <input type="radio" name="aimlockType" id="olhar"> <label for="olhar">Ao Olhar</label>
    </div>
    <button class="button" id="injectButton" onclick="ativarFuncoes()">INJECT FREE FIRE FILES</button>
   </div>
   <!-- CONFIG -->
   <div class="content">
    <h4>Configurações Avançadas</h4>
    <div class="option">
     <input type="checkbox" id="autohead"> <label for="autohead">Auto Headshot</label>
    </div>
    <div class="option">
     <input type="checkbox" id="recoil"> <label for="recoil">Recoil Control</label>
    </div>
    <div class="option">
     <input type="checkbox" id="strafe"> <label for="strafe">Strafe Auto</label>
    </div>
    <div class="option">
     <input type="checkbox" id="Esp aim"> <label for="Esp aim">Esp aim</label>
    </div>
   </div>
   <!-- EXTRA -->
   <div class="content">
    <p><b>Modelo:</b>android</p>
    <p><b>Developer:</b> (@pain_ffx)</p>
    <p><b>Suporte:</b> T/</p>
    <p><b>Versão:</b> 1.111.4</p>
    <div class="footer">
     Disponibilizado por <b>style</b> ❤️
    </div>
   </div>
  </div>
  <script>
    const tabs = document.querySelectorAll('.tab');
    const contents = document.querySelectorAll('.content');
    const checkboxes = document.querySelectorAll('.option input[type="checkbox"]');
 
    tabs.forEach((tab, index) => {
      tab.addEventListener('click', () => {
        tabs.forEach(t => t.classList.remove('active'));
        contents.forEach(c => c.classList.remove('active'));
        tab.classList.add('active');
        contents[index].classList.add('active');
      });
    });
 
    document.getElementById("fovRange").addEventListener("input", function() {
      document.getElementById("fovValue").textContent = "Fov " + this.value;
    });
 
    checkboxes.forEach(cb => {
      cb.addEventListener("change", function() {
        if (this.checked) {
          this.parentElement.classList.add("active");
        } else {
          this.parentElement.classList.remove("active");
        }
      });
    });
 
    function ativarFuncoes() {
      let botao = document.getElementById("injectButton");
      botao.textContent = "INJETANDO...";
      botao.disabled = true;
      setTimeout(() => {
        botao.textContent = "INJETADO!";
        setTimeout(() => {
          botao.textContent = "INJECT FREE FIRE FILES";
          botao.disabled = false;
        }, 2000);
      }, 3000);
    }
  </script>
 </body>
</html>![1000169766](https://github.com/user-attachments/assets/83a34569-c0db-42eb-8c9e-adca8be301c9)

