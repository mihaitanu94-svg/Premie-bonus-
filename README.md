<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculator Producție Complex</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; padding: 15px; background: #0f172a; color: #f8fafc; }
        .container { max-width: 600px; margin: auto; background: #1e293b; padding: 20px; border-radius: 16px; box-shadow: 0 10px 25px rgba(0,0,0,0.3); }
        h2 { text-align: center; color: #22d3ee; margin-bottom: 20px; border-bottom: 2px solid #334155; padding-bottom: 10px; }
        .section { background: #334155; padding: 15px; border-radius: 12px; margin-bottom: 15px; }
        .section-title { font-weight: bold; color: #38bdf8; margin-bottom: 15px; display: block; font-size: 14px; text-transform: uppercase; }
        .input-row { display: flex; gap: 8px; margin-bottom: 10px; align-items: flex-end; }
        .input-group { flex: 1; }
        label { font-size: 11px; color: #cbd5e1; display: block; margin-bottom: 4px; }
        input, select { width: 100%; padding: 10px; border-radius: 6px; border: 1px solid #475569; background: #1e293b; color: white; box-sizing: border-box; font-size: 14px; }
        .btn-add { background: #10b981; color: white; border: none; padding: 8px 12px; border-radius: 6px; cursor: pointer; font-size: 12px; margin-bottom: 10px; }
        .btn-calc { width: 100%; padding: 16px; background: #22d3ee; color: #0f172a; border: none; border-radius: 8px; font-size: 18px; font-weight: bold; cursor: pointer; margin-top: 10px; }
        .result-area { margin-top: 20px; padding: 20px; background: #0f172a; border-radius: 12px; border: 2px solid #22d3ee; text-align: center; display: none; }
        .total-val { font-size: 32px; color: #22d3ee; font-weight: bold; display: block; }
        .remove-btn { background: #ef4444; border: none; color: white; padding: 10px; border-radius: 6px; cursor: pointer; }
    </style>
</head>
<body>

<div class="container">
    <h2>Calculator Normă & Premie</h2>

    <div class="section">
        <span class="section-title">Producție & Schimbări (Formula x1.35)</span>
        <div id="lista-productie">
            <div class="input-row">
                <div class="input-group">
                    <label>Activitate (Etichete/Wechsel/etc)</label>
                    <input type="text" class="p-nume" value="Etichete">
                </div>
                <div class="input-group" style="flex: 0.5;">
                    <label>Cant.</label>
                    <input type="number" class="p-buc" value="0">
                </div>
                <div class="input-group" style="flex: 0.5;">
                    <label>Coef.</label>
                    <input type="number" class="p-coef" step="0.01" value="0">
                </div>
                <div class="input-group" style="flex: 0.4;">
                    <label>Pers.</label>
                    <input type="number" class="p-pers" value="4">
                </div>
            </div>
        </div>
        <button class="btn-add" onclick="adaugaRand('lista-productie', true)">+ Adaugă Etichete/Wechsel/Reinigung</button>
    </div>

    <div class="section">
        <span class="section-title">Lăzi (Calcul Direct)</span>
        <div id="lista-lazi">
            <div class="input-row">
                <div class="input-group">
                    <label>Tip Lăzi</label>
                    <input type="text" class="l-nume" value="Lăzi Sort 1">
                </div>
                <div class="input-group">
                    <label>Cantitate</label>
                    <input type="number" class="l-buc" value="0">
                </div>
                <div class="input-group">
                    <label>Coeficient</label>
                    <input type="number" class="l-coef" step="0.01" value="0">
                </div>
            </div>
        </div>
        <button class="btn-add" onclick="adaugaRand('lista-lazi', false)" style="background: #6366f1;">+ Adaugă Alt Sort de Lăzi</button>
    </div>

    <button class="btn-calc" onclick="calculeazaTot()">CALCULEAZĂ REZULTAT FINAL</button>

    <div id="rezultat" class="result-area">
        <span style="color: #94a3b8; font-size: 14px;">PUNCTAJ TOTAL:</span>
        <span id="suma" class="total-val">0</span>
        <span style="color: #22d3ee; font-size: 12px; font-weight: bold;">PREMIE CALCULATĂ: 135%</span>
    </div>
</div>

<script>
function adaugaRand(idLista, isFormulaComplex) {
    const container = document.getElementById(idLista);
    const div = document.createElement('div');
    div.className = 'input-row';
    
    if(isFormulaComplex) {
        div.innerHTML = `
            <div class="input-group"><input type="text" class="p-nume" placeholder="Ex: Sortenwechsel"></div>
            <div class="input-group" style="flex: 0.5;"><input type="number" class="p-buc" value="0"></div>
            <div class="input-group" style="flex: 0.5;"><input type="number" class="p-coef" step="0.01" value="0"></div>
            <div class="input-group" style="flex: 0.4;"><input type="number" class="p-pers" value="4"></div>
            <button class="remove-btn" onclick="this.parentElement.remove()">X</button>`;
    } else {
        div.innerHTML = `
            <div class="input-group"><input type="text" class="l-nume" placeholder="Ex: Lăzi Sort 2"></div>
            <div class="input-group"><input type="number" class="l-buc" value="0"></div>
            <div class="input-group"><input type="number" class="l-coef" step="0.01" value="0"></div>
            <button class="remove-btn" onclick="this.parentElement.remove()">X</button>`;
    }
    container.appendChild(div);
}

function calculeazaTot() {
    let total = 0;
    const premie = 1.35;

    // Calcul formula complexa (Produs x Coef x 1.35 x Persoane)
    const prods = document.querySelectorAll('#lista-productie .input-row');
    prods.forEach(row => {
        let buc = parseFloat(row.querySelector('.p-buc').value) || 0;
        let coef = parseFloat(row.querySelector('.p-coef').value) || 0;
        let pers = parseFloat(row.querySelector('.p-pers').value) || 1;
        total += (buc * coef * premie * pers);
    });

    // Calcul lazi (Buc x Coef)
    const lazi = document.querySelectorAll('#lista-lazi .input-row');
    lazi.forEach(row => {
        let buc = parseFloat(row.querySelector('.l-buc').value) || 0;
        let coef = parseFloat(row.querySelector('.l-coef').value) || 0;
        total += (buc * coef);
    });

    document.getElementById('suma').innerText = total.toFixed(2);
    document.getElementById('rezultat').style.display = 'block';
}
</script>

</body>
</html>

