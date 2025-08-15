# trading-app.1trading-app/
│
├─ package.json
├─ server.js
├─ public/
│   ├─ index.html
│   ├─ style.css
│   └─ app.js
└─ .env
{
  "name": "trading-app",
  "version": "1.0.0",
  "description": "Site d'affichage de signaux trading IA",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "dotenv": "^16.3.1",
    "axios": "^1.7.6"
  }
}
OPENAI_API_KEY=ton_cle_api_openai_ici
PORT=3000
require('dotenv').config();
const express = require('express');
const axios = require('axios');
const app = express();

app.use(express.static('public'));
app.use(express.json());

const PORT = process.env.PORT || 3000;

app.post('/api/signals', async (req, res) => {
  const { universe, timeframes } = req.body;

  try {
    const prompt = `
Tu es AlphaSignal, analyste quant senior.
Génère des signaux de trading précis pour l'univers ${JSON.stringify(universe)} et timeframes ${JSON.stringify(timeframes)}.
Sortie STRICTEMENT en JSON selon le schéma fourni, avec quality_score, entry, stop, targets, risk_reward.
Si aucun setup A-qualité, retourne "signals": [] avec raison.
    `;

    const response = await axios.post('https://api.openai.com/v1/chat/completions', {
      model: 'gpt-5-mini',
      messages: [
        { role: 'system', content: 'Tu es AlphaSignal, analyste quant senior spécialisé en trading multi-actifs.' },
        { role: 'user', content: prompt }
      ],
      temperature: 0.7,
      max_tokens: 800
    }, {
      headers: {
        'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`,
        'Content-Type': 'application/json'
      }
    });

    const content = response.data.choices[0].message.content;
    res.json(JSON.parse(content));
  } catch (error) {
    console.error(error);
    res.status(500).json({ error: 'Erreur lors de la génération des signaux.' });
  }
});

app.listen(PORT, () => {
  console.log(`Serveur lancé sur http://localhost:${PORT}`);
});
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Trading Signals IA</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <h1>Trading Signals IA</h1>
    <form id="signalForm">
      <label>Univers (séparé par virgule):</label>
      <input type="text" id="universe" value="EURUSD,GBPUSD,XAUUSD,US500,BTCUSD" required>
      
      <label>Timeframes (séparé par virgule):</label>
      <input type="text" id="timeframes" value="D1,H4,H1,M15" required>
      
      <button type="submit">Générer les signaux</button>
    </form>

    <h2>Résultat JSON</h2>
    <pre id="jsonResult">{}</pre>

    <h2>Signaux interprétés</h2>
    <div id="signalsDisplay"></div>
  </div>

  <script src="app.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  background: #1e1e1e;
  color: #f5f5f5;
  margin: 0;
  padding: 0;
}

.container {
  max-width: 800px;
  margin: 50px auto;
  padding: 20px;
  background: #2c2c2c;
  border-radius: 10px;
}

input, button {
  display: block;
  margin: 10px 0;
  padding: 10px;
  width: 100%;
  font-size: 16px;
}

button {
  background: #4CAF50;
  color: white;
  border: none;
  cursor: pointer;
}

button:hover {
  background: #45a049;
}

pre {
  background: #111;
  padding: 15px;
  border-radius: 5px;
  max-height: 400px;
  overflow: auto;
}

#signalsDisplay {
  margin-top: 20px;
}
document.getElementById('signalForm').addEventListener('submit', async (e) => {
  e.preventDefault();

  const universe = document.getElementById('universe').value.split(',').map(s => s.trim());
  const timeframes = document.getElementById('timeframes').value.split(',').map(s => s.trim());

  const jsonResult = document.getElementById('jsonResult');
  const signalsDisplay = document.getElementById('signalsDisplay');

  jsonResult.textContent = 'Génération en cours...';
  signalsDisplay.innerHTML = '';

  try {
    const response = await fetch('/api/signals', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ universe, timeframes })
    });

    const data = await response.json();
    jsonResult.textContent = JSON.stringify(data, null, 2);

    if (data.signals && data.signals.length > 0) {
      data.signals.forEach(sig => {
        const div = document.createElement('div');
        div.innerHTML = `
          <strong>${sig.symbol} (${sig.timeframe})</strong>: ${sig.direction.toUpperCase()} <br>
          Entry: ${sig.entry}, Stop: ${sig.stop}, Targets: ${sig.targets.join(', ')} <br>
          Risk/Reward: ${sig.risk_reward}, Quality: ${sig.quality_score_0_100}, Confidence: ${sig.confidence_pct}%
          <hr>
        `;
        signalsDisplay.appendChild(div);
      });
    } else {
      signalsDisplay.innerHTML = '<em>Aucun signal A-qualité pour le moment.</em>';
    }

  } catch (err) {
    console.error(err);
    jsonResult.textContent = 'Erreur lors de la génération.';
  }
});
