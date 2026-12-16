# sk-shifattopup
Bangladesh 
lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>SK SHIFAT TOPUP</title>
<style>
:root{--bg:#090e1d;--panel:#151f39;--line:#34466e;--cyan:#6fe7ff;--purple:#8b6cff}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at top,#20204b 0,#090e1d 48%);color:#f5f7ff;font-family:Arial,sans-serif}
header{text-align:center;padding:28px 15px 24px;background:linear-gradient(120deg,#101b3cdd,#48238ddd);border-bottom:1px solid #53618b}
.logo{font-size:30px;font-weight:900;color:var(--cyan);letter-spacing:1px}header p{margin:8px 0 0;color:#d7d9ff}
main{max-width:620px;margin:22px auto;padding:0 14px}.card{background:#151f39ee;border:1px solid var(--line);border-radius:17px;padding:18px;margin:0 0 15px;box-shadow:0 12px 30px #0004}
h2{font-size:19px;margin:0 0 14px;color:var(--cyan)}label{display:block;margin:12px 0 6px;color:#dfe7ff}
input,select{width:100%;padding:13px;border-radius:10px;border:1px solid #53658e;background:#0b1429;color:white;font-size:16px}
button{width:100%;padding:14px;margin-top:15px;border:0;border-radius:10px;background:linear-gradient(90deg,#13b8d8,#7757ef);color:white;font-weight:bold;font-size:16px;cursor:pointer}
.small{font-size:13px;line-height:1.6;color:#bac8e8}.prices{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}
.price{background:#0d1730;border:1px solid #394b76;border-radius:12px;padding:13px}.price b{display:block;color:#8feaff;font-size:17px}.price span{color:#fff;font-weight:bold}
#receipt{display:none;background:#102d32;border:1px solid #278c86;border-radius:12px;padding:14px;margin-top:14px;line-height:1.7;overflow-wrap:anywhere}
.notice{border-left:3px solid #f0c66b;padding:9px 11px;background:#332b1d;color:#ffe8b3;border-radius:5px;font-size:13px;line-height:1.5}
footer{text-align:center;color:#8997b9;font-size:12px;padding:15px 10px 28px}
@media(max-width:390px){.prices{grid-template-columns:1fr}.logo{font-size:25px}}
</style>
</head>
<body>
<header>
 <div class="logo">💎 SK SHIFAT TOPUP</div>
 <p>Free Fire Diamond Top-up • Demo Website</p>
</header>
<main>
 <section class="card">
  <h2>ডায়মন্ড প্যাকেজ</h2>
  <div class="prices">
   <div class="price"><b>100 Diamonds</b><span>৳70</span></div>
   <div class="price"><b>210 Diamonds</b><span>৳150</span></div>
   <div class="price"><b>310 Diamonds</b><span>৳255</span></div>
   <div class="price"><b>520 Diamonds</b><span>৳380</span></div>
   <div class="price"><b>1060 Diamonds</b><span>৳719</span></div>
  </div>
 </section>
 <section class="card">
  <h2>ডেমো অর্ডার করুন</h2>
  <form id="orderForm">
   <label for="uid">Free Fire Player UID</label>
   <input id="uid" inputmode="numeric" pattern="[0-9]{6,15}" placeholder="আপনার Player UID লিখুন" required>
   <label for="pack">ডায়মন্ড প্যাকেজ</label>
   <select id="pack" required>
    <option value="">প্যাকেজ নির্বাচন করুন</option>
    <option value="100 Diamonds — ৳70">100 Diamonds — ৳70</option>
    <option value="210 Diamonds — ৳150">210 Diamonds — ৳150</option>
    <option value="310 Diamonds — ৳255">310 Diamonds — ৳255</option>
    <option value="520 Diamonds — ৳380">520 Diamonds — ৳380</option>
    <option value="1060 Diamonds — ৳719">1060 Diamonds — ৳719</option>
   </select>
   <label for="pay">পেমেন্ট পদ্ধতি (শুধু নমুনা)</label>
   <select id="pay" required>
    <option value="">পদ্ধতি নির্বাচন করুন</option>
    <option>bKash — ডেমো</option><option>Nagad — ডেমো</option>
   </select>
   <button type="submit">ডেমো অর্ডার তৈরি করুন</button>
  </form>
  <div id="receipt" aria-live="polite"></div>
 </section>
 <section class="card">
  <h2>অর্ডার ট্র্যাকিং</h2>
  <p class="small">ডেমো অর্ডার তৈরি হলে একটি অর্ডার আইডি দেখানো হবে। এই নমুনায় অর্ডার সার্ভারে জমা হয় না এবং পরে ট্র্যাক করা যায় না।</p>
 </section>
 <section class="card">
  <h2>অ্যাডমিন প্যানেল — পরিকল্পিত</h2>
  <p class="small">বাস্তব অ্যাডমিন প্যানেলের জন্য নিরাপদ লগইন, সার্ভার, ডাটাবেস এবং অনুমতি-নিয়ন্ত্রণ তৈরি করতে হবে। এই ফাইলে কোনো অ্যাডমিন লগইন বা বাস্তব অর্ডার ম্যানেজমেন্ট নেই।</p>
 </section>
 <div class="notice">গুরুত্বপূর্ণ: এটি শুধু ডিজাইন ও পরীক্ষার ডেমো। কোনো টাকা পাঠাবেন না। এখানে বিকাশ/নগদ পেমেন্ট নেওয়া হয় না এবং কোনো ডায়মন্ড পাঠানো হয় না। আসল সেবা চালুর আগে অভিভাবকের সাহায্যে অনুমোদিত পেমেন্ট ও টপ-আপ সরবরাহকারী যাচাই করুন।</div>
</main>
<footer>SK SHIFAT TOPUP • Demo only</footer>
<script>
document.getElementById('orderForm').addEventListener('submit',function(e){
 e.preventDefault();
 const uid=document.getElementById('uid').value.trim();
 const pack=document.getElementById('pack').value;
 const pay=document.getElementById('pay').value;
 const order='SK-'+Date.now().toString().slice(-8);
 const box=document.getElementById('receipt');
 box.style.display='block';
 box.innerHTML='<b>ডেমো অর্ডার তৈরি হয়েছে</b><br>Order ID: '+order+
 '<br>Player UID: '+uid+'<br>প্যাকেজ: '+pack+'<br>পেমেন্ট: '+pay+
 '<br><span class="small">এটি পরীক্ষামূলক। কোনো টাকা কাটা হয়নি, অর্ডার সার্ভারে যায়নি এবং ডায়মন্ড পাঠানো হয়নি।</span>';
});
</script>
</body>
</html
