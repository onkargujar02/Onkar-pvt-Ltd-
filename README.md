<!DOCTYPE html>
<html lang="mr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>कै. नरसिंग आण्णा जाधव स्मृती चषक</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#0f172a;color:white}
.header{background:linear-gradient(135deg,#b45309,#991b1b);padding:35px 15px;text-align:center}
.header h1{font-size:26px;line-height:1.3}
.badge{background:#facc15;color:#000;display:inline-block;padding:6px 14px;border-radius:20px;font-weight:bold;margin-top:12px}
.alert{background:#fde68a;color:#7c2d12;padding:12px;border-radius:10px;margin:15px;font-weight:bold;text-align:center}
.card{background:white;color:#111;margin:15px;border-radius:15px;padding:20px}
.card h2{color:#991b1b;margin-bottom:10px}
.info{display:flex;justify-content:space-between;background:#fff7ed;padding:12px;border-radius:10px;margin:8px 0}
.prize{background:#fef9c3;padding:15px;border-radius:10px;margin-top:10px;line-height:1.6}
input,select,textarea{width:100%;padding:12px;margin:8px 0;border:1px solid #ddd;border-radius:10px;font-size:16px}
button{width:100%;background:#dc2626;color:white;border:none;padding:15px;border-radius:10px;font-size:18px;font-weight:bold}
.btn-row{display:flex;gap:10px;margin-top:10px}
.btn-call{background:#16a34a;flex:1;text-align:center;padding:13px;border-radius:10px;color:white;text-decoration:none;font-weight:bold}
.btn-wa{background:#25D366;flex:1;text-align:center;padding:13px;border-radius:10px;color:white;text-decoration:none;font-weight:bold}
.btn-razor{display:block;background:#072654;color:white;text-align:center;padding:16px;border-radius:10px;text-decoration:none;font-weight:bold;font-size:18px;margin-top:12px}
.scanner-box{text-align:center;background:#f0fdf4;padding:15px;border-radius:12px;border:2px dashed #16a34a;margin-top:10px}
.scanner-box img{width:220px;height:220px;object-fit:contain;background:white;border-radius:10px}
.note{color:#dc2626;font-size:13px;text-align:center;margin-top:8px;font-weight:bold}
.small{font-size:13px;color:#666}
.section-title{background:#fff7ed;padding:10px;border-radius:10px;color:#991b1b;font-weight:bold;margin:15px 0 5px 0}
.footer{text-align:center;padding:15px;opacity:0.7;font-size:13px}
</style>
</head>
<body>
<div class="header">
  <h1>🏏 कै. नरसिंग आण्णा जाधव<br>स्मृती चषक</h1>
  <p>कळंब, जि. धाराशिव</p>
  <div class="badge">पर्व १ - २०२७</div>
  <p style="margin-top:12px">Entry Fee - फक्त ₹100 / Team</p>
</div>
<div class="alert">⚠️ ही स्पर्धा फक्त कळंब तालुक्यापुरती मर्यादित आहे.</div>
<div class="card">
  <h2>📞 आयोजकांशी संपर्क</h2>
  <div class="info"><b>आयोजक:</b><span style="font-weight:bold">दिनेश पवार - 8698389775</span></div>
  <div class="btn-row">
    <a class="btn-call" href="tel:8698389775">📞 Call Kara</a>
    <a class="btn-wa" href="https://wa.me/918698389775">WhatsApp Kara</a>
  </div>
</div>
<div class="card">
  <h2>💸 Entry Fee Bhara - ₹100</h2>
  <p>Step 1 - Razorpay Button var click karun ₹100 Pay kara.</p>
  <a class="btn-razor" href="https://rzp.io/l/Narsing100">💳 Razorpay Ne ₹100 Pay Kara</a>
  <p style="text-align:center;font-size:13px;color:#666;margin:12px 0">Pay zalyavar Transaction ID copy kara ani khali Form madhe taka</p>
  <p style="text-align:center;font-size:13px;color:#666;margin:10px 0">OR Scanner Ne Pay Kara</p>
  <div class="scanner-box">
    <img src="scanner.jpg" alt="Payment Scanner">
    <p style="margin-top:8px;font-weight:bold;font-size:17px">Sushil Nimbalkar</p>
    <p style="font-size:14px;color:#333">9022522420</p>
  </div>
</div>
<div class="card">
  <h2>🏆 स्पर्धेची माहिती</h2>
  <div class="info"><b>ठिकाण:</b><span>कळंब, धाराशिव</span></div>
  <div class="info"><b>मर्यादा:</b><span style="color:#dc2626;font-weight:bold">फक्त कळंब तालुका</span></div>
  <div class="info"><b>Entry Fee:</b><span>₹100 / Team</span></div>
  <div class="info"><b>Format:</b><span>Tennis Ball Cricket</span></div>
  <div class="info"><b>Players:</b><span>11 + 2 Extra</span></div>
  <div class="prize"><b>🎁 बक्षीस:</b><br>1st Prize: 🏆 ट्रॉफी + रोख रक्कम<br>2nd Prize: 🏆 ट्रॉफी + रोख रक्कम<br>Man of the Series: विशेष बक्षीस</div>
</div>
<div class="card">
  <h2>📝 ऑनलाईन नोंदणी</h2>
  <form onsubmit="register(event)">
    <div class="section-title">🏏 टीमची माहिती</div>
    <label>टीमचे नाव *</label>
    <input id="team" required placeholder="Ex. कळंब किंग्स">
    <label>गाव * (कळंब तालुका)</label>
    <input id="village" required placeholder="तुमचे गाव - कळंब तालुका">
    <div class="section-title">👑 कॅप्टनची माहिती</div>
    <label>कॅप्टनचे नाव *</label>
    <input id="captain" required placeholder="तुमचे नाव">
    <label>कॅप्टनचा मोबाईल नंबर *</label>
    <input id="mobile" required placeholder="10 अंकी मोबाईल नं." type="tel">
    <label>कॅप्टनचा Player ID *</label>
    <input id="captainId" required placeholder="Ex. KAL001">
    <label>कॅप्टन - Batsman / Bowler / All Rounder ? *</label>
    <select id="captainRole"><option>All Rounder</option><option>Batsman</option><option>Bowler</option><option>Wicket Keeper</option></select>
    <div class="section-title">👥 सर्व Players ची यादी (11 Players) *</div>
    <p class="small">प्रत्येक खेळाडू असा लिहा:<br><b>नाव - गाव - मोबाईल नंबर - Batsman / Bowler / All Rounder</b></p>
    <textarea id="players" rows="8" required placeholder="1. राहुल पवार - कळंब - 98XXXXXX12 - All Rounder&#10;2. अमोल जाधव - कळंब - 97XXXXXX34 - Batsman&#10;3. सचिन शिंदे - कळंब - 99XXXXXX56 - Bowler&#10;असे 11 खेळाडू लिहा"></textarea>
    <div class="section-title">💳 Payment माहिती</div>
    <label>Razorpay Payment ID / Transaction ID *</label>
    <input id="payId" required placeholder="Ex. pay_Narsing123... / UTR नंबर">
    <label>Payment Kelay Ka?</label>
    <select id="payment"><option>Ho, Razorpay Ne ₹100 Pay Kelay</option><option>Ho, Scanner Ne ₹100 Pay Kelay</option><option>Nahi, Ata Karnar</option></select>
    <button type="submit">REGISTER करा - ₹100</button>
    <p class="note">⚠️ Payment ID शिवाय नोंदणी होणार नाही.</p>
  </form>
</div>
<div class="card">
  <h2>📜 नियम</h2>
  <p>1. ही स्पर्धा फक्त कळंब तालुक्यासाठी आहे.<br>2. प्रत्येक खेळाडूचा Player ID असणे बंधनकारक आहे.<br>3. खेळाडूची माहिती खोटी आढळल्यास टीम बाद होईल.<br>4. अंपायरचा निर्णय अंतिम राहील.<br>5. Entry Fee परत मिळणार नाही.</p>
</div>
<div class="footer">कै. नरसिंग आण्णा जाधव स्मृती चषक | कळंब, धाराशिव | आयोजक: दिनेश पवार - 8698389775</div>
<script>
function register(e){
  e.preventDefault();
  let team=document.getElementById('team').value;
  let village=document.getElementById('village').value;
  let captain=document.getElementById('captain').value;
  let mobile=document.getElementById('mobile').value;
  let captainId=document.getElementById('captainId').value;
  let captainRole=document.getElementById('captainRole').value;
  let players=document.getElementById('players').value;
  let payId=document.getElementById('payId').value;
  let payment=document.getElementById('payment').value;
  let msg = "🏏 NEW REGISTRATION - नरसिंग आण्णा जाधव चषक%0A%0ATeam: "+team+"%0AGav: "+village+"%0ACaptain: "+captain+"%0AMobile: "+mobile+"%0APlayer ID: "+captainId+"%0ARole: "+captainRole+"%0APlayers: "+players+"%0APayment: "+payment+"%0ARazorpay ID: "+payId;
  window.open("https://wa.me/918698389775?text="+msg);
  alert("Registration Success! WhatsApp उघडला आहे, Send दाबा.");
}
</script>
</body>
</html>
