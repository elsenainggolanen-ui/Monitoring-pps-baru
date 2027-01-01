# Monitoring-pps-baru
Monitoring PPS Area Baru-19 Toko
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Monitoring PPS - Area Baru Else</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{margin:0;background:#f4f6f9;color:#222}
header{background:#d32f2f;color:#fff;padding:16px;text-align:center}
header h1{margin:0;font-size:22px}
header p{margin:5px 0 0;font-size:13px}
.cards{display:flex;gap:10px;padding:12px;flex-wrap:wrap;justify-content:center}
.card{background:#fff;border-radius:10px;padding:12px;min-width:130px;text-align:center;box-shadow:0 2px 6px rgba(0,0,0,.08)}
.card b{font-size:19px;color:#d32f2f;display:block}
.wrap{padding:0 12px 20px;max-width:1200px;margin:auto;overflow-x:auto}
table{width:100%;border-collapse:collapse;background:#fff}
th{background:#d32f2f;color:#fff;padding:8px;font-size:11px;position:sticky;top:0}
td{padding:6px;border-bottom:1px solid #eee;font-size:12px;text-align:center}
td.left{text-align:left;font-weight:bold;min-width:130px}
input{width:62px;padding:6px;text-align:center;border:1px solid #ddd;border-radius:6px}
input.tgl{width:150px}
button{background:#d32f2f;color:#fff;border:0;padding:10px 18px;border-radius:8px;font-weight:bold}
button.green{background:#2e7d32}
.bar{padding:10px;text-align:center}
h3{padding:0 12px;max-width:1200px;margin:18px auto 8px}
</style>
</head>
<body>
<header><h1>MONITORING PPS - AREA BARU</h1><p>AC: Else Nainggolan | Januari 2027 | 19 Toko | Diisi per Shift, Setiap Hari</p></header>
<div class="cards">
<div class="card"><span>Target PSM</span><b>52.219</b></div>
<div class="card"><span>Target PWP</span><b>13.167</b></div>
<div class="card"><span>Target Sertis</span><b>7.110</b></div>
<div class="card"><span>Actual Hari Ini</span><b id="totHari">0</b></div>
<div class="card"><span>Total Actual s/d Hari Ini</span><b id="totSemua">0</b></div>
</div>

<div class="bar">
Tanggal: <input type="date" class="tgl" id="tgl" value="2027-01-01">
<button onclick="simpan()">SIMPAN HARI INI</button>
<button class="green" onclick="lihatRekap()">LIHAT REKAP</button>
</div>

<div class="wrap">
<table><thead><tr>
<th>KD</th><th>TOKO</th>
<th>PSM S1</th><th>PSM S2</th><th>Total PSM</th><th>%</th>
<th>PWP S1</th><th>PWP S2</th><th>Total PWP</th><th>%</th>
<th>SER S1</th><th>SER S2</th><th>Total SER</th><th>%</th>
</tr></thead><tbody id="tbody"></tbody></table>
</div>

<h3>REKAP HARIAN - Di Sini Lihatnya</h3>
<div class="wrap"><table><thead><tr><th>Tanggal</th><th>PSM S1</th><th>PSM S2</th><th>Total PSM</th><th>PWP Total</th><th>Sertis Total</th><th>Total PPS</th></tr></thead><tbody id="rekap"></tbody></table></div>

<script>
const data=[
["W053","FLAMBOYAN",3351,744,345],["W096","TEMBAKAU RAYA",1486,448,367],["W106","CENGKEH RAYA",2755,578,347],["W111","SETIA BUDI UJUNG",3709,903,488],["W150","TANJUNG SELAMAT",1799,485,319],["W233","PANCUR BATU",2496,692,438],["W281","PANCUR BATU 2",2135,754,384],["W321","FLAMBOYAN TJ.SELAMAT",2404,419,228],["W351","SIMPANG PEMDA",2768,525,308],["W378","PANCUR BATU RAYA",2789,936,402],["W406","BUNGA LAU",3005,772,369],["W413","DESA HULU",3764,948,397],["W505","J.GINTING S.SELAYANG",3056,896,349],["W545","TJ SELAMAT SUNGGAL",2975,535,345],["W547","BESAR TANJUNG ANOM",2419,668,490],["W672","LAU CIH",2969,729,376],["W854","JALAN GLUGUR RIMBUN",2230,588,364],["W887","TUNTUNGAN",3361,854,420],["W966","SEMBAHE BARU",2748,693,374]];
const tb=document.getElementById("tbody");
data.forEach((d,i)=>{
 tb.innerHTML+=`<tr><td>${d[0]}</td><td class="left">${d[1]}</td>
 <td><input type="number" value="0" id="a${i}"></td><td><input type="number" value="0" id="b${i}"></td><td><b id="tp${i}">0</b></td><td id="pp${i}">0%</td>
 <td><input type="number" value="0" id="c${i}"></td><td><input type="number" value="0" id="dd${i}"></td><td><b id="tw${i}">0</b></td><td id="pw${i}">0%</td>
 <td><input type="number" value="0" id="e${i}"></td><td><input type="number" value="0" id="f${i}"></td><td><b id="ts${i}">0</b></td><td id="ps${i}">0%</td></tr>`;
});
document.querySelectorAll("input[type=number]").forEach(inp=>inp.addEventListener("input",hitung));
function hitung(){
 let tot=0;
 data.forEach((d,i)=>{
  let s1=+document.getElementById("a"+i).value||0, s2=+document.getElementById("b"+i).value||0;
  let w1=+document.getElementById("c"+i).value||0, w2=+document.getElementById("dd"+i).value||0;
  let r1=+document.getElementById("e"+i).value||0, r2=+document.getElementById("f"+i).value||0;
  let tp=s1+s2, tw=w1+w2, ts=r1+r2;
  document.getElementById("tp"+i).innerText=tp; document.getElementById("pp"+i).innerText=Math.round(tp/d[2]*100)+"%";
  document.getElementById("tw"+i).innerText=tw; document.getElementById("pw"+i).innerText=Math.round(tw/d[3]*100)+"%";
  document.getElementById("ts"+i).innerText=ts; document.getElementById("ps"+i).innerText=Math.round(ts/d[4]*100)+"%";
  tot+=tp+tw+ts;
 });
 document.getElementById("totHari").innerText=tot.toLocaleString('id-ID');
}
function simpan(){
 let tgl=document.getElementById("tgl").value;
 let s1=0,s2=0,psm=0,pwp=0,ser=0;
 data.forEach((d,i)=>{ s1+=+document.getElementById("a"+i).value||0; s2+=+document.getElementById("b"+i).value||0; psm+=+document.getElementById("tp"+i).innerText||0; pwp+=+document.getElementById("tw"+i).innerText||0; ser+=+document.getElementById("ts"+i).innerText||0; });
 let all=JSON.parse(localStorage.getItem("rekapPPS")||"[]");
 all=all.filter(x=>x.tgl!==tgl); all.push({tgl,s1,s2,psm,pwp,ser,total:psm+pwp+ser}); all.sort((a,b)=>a.tgl.localeCompare(b.tgl));
 localStorage.setItem("rekapPPS",JSON.stringify(all));
 lihatRekap(); alert("Tersimpan untuk tanggal "+tgl+"! Shift 1 PSM: "+s1+", Shift 2 PSM: "+s2);
}
function lihatRekap(){
 let all=JSON.parse(localStorage.getItem("rekapPPS")||"[]");
 let html="", tot=0;
 all.forEach(x=>{ tot+=x.total; html+=`<tr><td>${x.tgl}</td><td>${x.s1}</td><td>${x.s2}</td><td>${x.psm}</td><td>${x.pwp}</td><td>${x.ser}</td><td><b>${x.total}</b></td
