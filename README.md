# myilmu
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Kalkulator Matematika & IPA Super Lengkap</title>
<style>
    body { font-family: Arial; background: #f2f2f2; margin: 0; }
    header {
        background: #4CAF50; color: white;
        padding: 20px; text-align: center;
        font-size: 30px; font-weight: bold;
    }
    .container { max-width: 1000px; margin: auto; padding: 20px; }
    .card {
        background: white; padding: 20px; margin-bottom: 20px;
        border-radius: 12px; box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    input, select {
        width: 100%; padding: 10px; border-radius: 8px;
        border: 1px solid #ccc; margin-bottom: 10px;
    }
    button {
        padding: 10px 15px; background: #4CAF50; color: white;
        border: none; border-radius: 8px; cursor: pointer;
    }
    button:hover { background: #45a049; }
    .hasil {
        background: #e8ffe8; padding: 10px; margin-top: 10px;
        border: 1px solid #4CAF50; border-radius: 8px;
    }
</style>
</head>
<body>

<header>Kalkulator Matematika & IPA Super Lengkap</header>

<div class="container">

    <!-- MENU UTAMA -->
    <div class="card">
        <h2>Pilih Kategori Perhitungan</h2>
        <select id="kategori" onchange="tampilkanRumus()">
            <option value="">-- Pilih --</option>

            <!-- IPA -->
            <option value="kalor">Kalor (Q = m·c·ΔT)</option>
            <option value="alpha">Pemuaian Panjang (ΔL = L₀·α·ΔT)</option>
            <option value="beta">Pemuaian Luas (ΔA = A₀·β·ΔT)</option>
            <option value="gamma">Pemuaian Volume (ΔV = V₀·γ·ΔT)</option>
            <option value="gaya">Gaya (F = m·a)</option>
            <option value="kecepatan">Kecepatan (v = s/t)</option>

            <!-- MATEMATIKA -->
            <option value="penjumlahan">Penjumlahan</option>
            <option value="pengurangan">Pengurangan</option>
            <option value="perkalian">Perkalian</option>
            <option value="pembagian">Pembagian</option>
            <option value="pangkat">Pangkat</option>
            <option value="akar">Akar Kuadrat</option>
            <option value="faktorial">Faktorial</option>
            <option value="sin">Sinus</option>
            <option value="cos">Cosinus</option>
            <option value="tan">Tangen</option>
            <option value="luas_segitiga">Luas Segitiga</option>
            <option value="volume_bola">Volume Bola</option>
            <option value="volume_tabung">Volume Tabung</option>
        </select>

        <div id="inputArea"></div>
        <button onclick="hitung()">Hitung</button>

        <div id="hasil" class="hasil"></div>
    </div>

</div>

<script>
function tampilkanRumus() {
    let k = document.getElementById("kategori").value;
    let area = document.getElementById("inputArea");
    area.innerHTML = "";

    // IPA

    if (k == "kalor") {
        area.innerHTML = `
            <h3>Hitung Kalor Q</h3>
            Massa (kg): <input id="m">
            Kalor Jenis (c): <input id="c">
            Suhu awal (T1): <input id="t1">
            Suhu akhir (T2): <input id="t2">
        `;
    }

    if (k == "alpha") {
        area.innerHTML = `
            <h3>Pemuaian Panjang</h3>
            Panjang awal L₀ (m): <input id="L0">
            Koefisien muai panjang α: <input id="a">
            ΔT perubahan suhu: <input id="dT">
        `;
    }

    if (k == "beta") {
        area.innerHTML = `
            <h3>Pemuaian Luas</h3>
            Luas awal A₀ (m²): <input id="A0">
            Koefisien muai luas β: <input id="b">
            ΔT perubahan suhu: <input id="dT">
        `;
    }

    if (k == "gamma") {
        area.innerHTML = `
            <h3>Pemuaian Volume</h3>
            Volume awal V₀ (m³): <input id="V0">
            Koefisien muai volume γ: <input id="g">
            ΔT perubahan suhu: <input id="dT">
        `;
    }

    if (k == "gaya") {
        area.innerHTML = `
            Massa (kg): <input id="m">
            Percepatan (m/s²): <input id="a">
        `;
    }

    if (k == "kecepatan") {
        area.innerHTML = `
            Jarak (m): <input id="s">
            Waktu (s): <input id="t">
        `;
    }


    // MATEMATIKA
    if (["penjumlahan","pengurangan","perkalian","pembagian"].includes(k)) {
        area.innerHTML = `
            Bilangan 1: <input id="x1">
            Bilangan 2: <input id="x2">
        `;
    }

    if (k == "pangkat") {
        area.innerHTML = `
            Angka: <input id="x1">
            Pangkat: <input id="x2">
        `;
    }

    if (k == "akar") {
        area.innerHTML = `Angka: <input id="x1">`;
    }

    if (k == "faktorial") {
        area.innerHTML = `Angka: <input id="x1">`;
    }

    if (["sin","cos","tan"].includes(k)) {
        area.innerHTML = `Masukkan sudut (derajat): <input id="x1">`;
    }

    if (k == "luas_segitiga") {
        area.innerHTML = `
            Alas: <input id="a">
            Tinggi: <input id="t">
        `;
    }

    if (k == "volume_bola") {
        area.innerHTML = `Jari-jari (r): <input id="r">`;
    }

    if (k == "volume_tabung") {
        area.innerHTML = `
            Jari-jari (r): <input id="r">
            Tinggi (t): <input id="t">
        `;
    }
}

function hitung() {
    let k = document.getElementById("kategori").value;
    let h = document.getElementById("hasil");

    // IPA
    if (k == "kalor") {
        let Q = (m.value * c.value * (t2.value - t1.value));
        h.innerHTML = "Q = " + Q + " Joule";
    }

    if (k == "alpha") {
        let dL = L0.value * a.value * dT.value;
        h.innerHTML = "ΔL = " + dL + " meter";
    }

    if (k == "beta") {
        let dA = A0.value * b.value * dT.value;
        h.innerHTML = "ΔA = " + dA + " m²";
    }

    if (k == "gamma") {
        let dV = V0.value * g.value * dT.value;
        h.innerHTML = "ΔV = " + dV + " m³";
    }

    if (k == "gaya") {
        h.innerHTML = "F = " + (m.value * a.value) + " Newton";
    }

    if (k == "kecepatan") {
        h.innerHTML = "v = " + (s.value / t.value) + " m/s";
    }


    // MATEMATIKA
    if (k == "penjumlahan") h.innerHTML = Number(x1.value) + Number(x2.value);
    if (k == "pengurangan") h.innerHTML = x1.value - x2.value;
    if (k == "perkalian") h.innerHTML = x1.value * x2.value;
    if (k == "pembagian") h.innerHTML = x1.value / x2.value;

    if (k == "pangkat") h.innerHTML = Math.pow(x1.value, x2.value);

    if (k == "akar") h.innerHTML = Math.sqrt(x1.value);

    if (k == "faktorial") {
        let n = Number(x1.value), f = 1;
        for (let i = 1; i <= n; i++) f *= i;
        h.innerHTML = f;
    }

    if (k == "sin") h.innerHTML = Math.sin(x1.value * Math.PI/180);
    if (k == "cos") h.innerHTML = Math.cos(x1.value * Math.PI/180);
    if (k == "tan") h.innerHTML = Math.tan(x1.value * Math.PI/180);

    if (k == "luas_segitiga") h.innerHTML = 0.5 * a.value * t.value;

    if (k == "volume_bola") h.innerHTML = (4/3) * Math.PI * Math.pow(r.value, 3);

    if (k == "volume_tabung") h.innerHTML = Math.PI * Math.pow(r.value, 2) * t.value;
}
</script>

</body>
</html>
