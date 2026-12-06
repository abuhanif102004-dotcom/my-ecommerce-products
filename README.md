
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ONLINE SHOP - আপনার অনলাইন শপ</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f5f6fa;color:#222}
header{background:#101c35;color:white;text-align:center;padding:25px 10px}
header h1{color:#e8c36d;margin:0;font-size:32px}
header p{margin:8px 0 0}
nav{background:#192b49;padding:13px;text-align:center}
nav a{color:white;text-decoration:none;margin:0 9px;font-size:14px}
.container{max-width:1100px;margin:auto;padding:16px}
.banner{background:#192b49;color:white;text-align:center;padding:35px 15px;border-radius:12px;margin-bottom:20px}
.banner h2{color:#e8c36d}
.search{width:100%;padding:14px;border:1px solid #ddd;border-radius:8px;font-size:16px;margin:12px 0 20px}
h2{color:#192b49}
.categories{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:12px}
.category{background:white;padding:18px 7px;text-align:center;border-radius:10px;box-shadow:0 2px 8px #ddd;font-size:14px}
.category span{display:block;font-size:28px;margin-bottom:8px}
.products,.contact{background:white;padding:22px;border-radius:10px;margin-top:22px;text-align:center}
.contact{background:#fff8e8;line-height:1.8}
.btn{display:inline-block;background:#192b49;color:white;text-decoration:none;padding:12px 22px;border-radius:7px}
footer{background:#101c35;color:white;text-align:center;padding:25px;margin-top:30px;line-height:1.8}
</style>
</head>
<body>

<header>
<h1>ONLINE SHOP</h1>
<p>আপনার পছন্দের সব পণ্য, এক ঠিকানায়</p>
</header>

<nav>
<a href="#home">হোম</a>
<a href="#categories">ক্যাটাগরি</a>
<a href="#products">পণ্য</a>
<a href="#contact">যোগাযোগ</a>
</nav>

<div class="container" id="home">

<div class="banner">
<h2>Welcome to Online Shop</h2>
<p>ফ্যাশন, লাইফস্টাইল ও প্রয়োজনীয় সব পণ্য কিনুন সহজেই।</p>
<p>সারা বাংলাদেশে হোম ডেলিভারি</p>
</div>

<input class="search" id="search" type="search"
placeholder="আপনার পছন্দের ক্যাটাগরি খুঁজুন..."
oninput="searchCategory()">

<h2 id="categories">🛍️ আমাদের ১৯টি ক্যাটাগরি</h2>

<div class="categories">
<div class="category"><span>👔</span>পুরুষদের পোশাক</div>
<div class="category"><span>👗</span>মেয়েদের পোশাক</div>
<div class="category"><span>🧥</span>শীতের পোশাক</div>
<div class="category"><span>🧥</span>হুডি ও জ্যাকেট</div>
<div class="category"><span>🥻</span>শাড়ি ও থ্রিপিস</div>
<div class="category"><span>🧕</span>বোরকা, হিজাব ও নিকাব</div>
<div class="category"><span>🥼</span>পাঞ্জাবি</div>
<div class="category"><span>🧒</span>বাচ্চাদের পোশাক</div>
<div class="category"><span>🛏️</span>কম্বল ও বেডশিট</div>
<div class="category"><span>🏠</span>ঘর সাজানোর পণ্য</div>
<div class="category"><span>⌚</span>ঘড়ি ও স্মার্টওয়াচ</div>
<div class="category"><span>📱</span>মোবাইল গ্যাজেট</div>
<div class="category"><span>🎧</span>হেডফোন ও স্পিকার</div>
<div class="category"><span>🔋</span>পাওয়ার ব্যাংক</div>
<div class="category"><span>💄</span>বিউটি ও পার্সোনাল কেয়ার</div>
<div class="category"><span>👜</span>ব্যাগ ও এক্সেসরিজ</div>
<div class="category"><span>⚽</span>খেলনা ও স্পোর্টস</div>
<div class="category"><span>🎁</span>গিফট আইটেম</div>
<div class="category"><span>☂️</span>ছাতা ও রেইনকোট</div>
</div>

<div class="products" id="products">
<h2>⭐ আমাদের পণ্য</h2>
<p>খুব শীঘ্রই এখানে নতুন নতুন পণ্য যুক্ত করা হবে।</p>
<p>পণ্যের ছবি, বিবরণ ও মূল্য এখানে প্রদর্শিত হবে।</p>
</div>

<div class="contact" id="contact">
<h2>📦 অর্ডার ও যোগাযোগ</h2>
<p>আপনার পছন্দের পণ্য অর্ডার করতে আমাদের সঙ্গে যোগাযোগ করুন।</p>
<a class="btn" href="https://www.facebook.com/" target="_blank">Facebook-এ যোগাযোগ</a>
</div>

</div>

<footer>
<h3>ONLINE SHOP</h3>
<p>আপনার বিশ্বস্ত অনলাইন শপিং ঠিকানা</p>
<p>সারা বাংলাদেশে হোম ডেলিভারি</p>
<p>© 2026 ONLINE SHOP</p>
</footer>

<script>
function searchCategory(){
let value=document.getElementById("search").value.toLowerCase();
document.querySelectorAll(".category").forEach(function(item){
item.style.display=item.innerText.toLowerCase().includes(value)?"block":"none";
});
}
</script>

</body>
</html>

