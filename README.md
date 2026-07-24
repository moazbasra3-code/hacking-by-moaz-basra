# hacking-by-moaz-basra<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cyber Academy</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,Helvetica,sans-serif;
}

body{
background:#050505;
color:white;
}

header{
background:#000;
padding:20px;
display:flex;
justify-content:space-between;
align-items:center;
border-bottom:2px solid #00ff66;
}

.logo{
font-size:30px;
font-weight:bold;
color:#00ff66;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
}

.hero{
height:500px;
background:url("https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1600&q=80") center/cover;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
}

.hero h1{
font-size:60px;
color:#00ff66;
}

.hero p{
font-size:22px;
margin-top:10px;
}

button{
padding:12px 25px;
margin-top:20px;
background:#00ff66;
border:none;
cursor:pointer;
font-weight:bold;
}

.login{
width:350px;
margin:50px auto;
background:#111;
padding:25px;
border-radius:10px;
}

.login input{
width:100%;
padding:12px;
margin:10px 0;
background:#222;
border:none;
color:white;
}

.login button{
width:100%;
}

.title{
text-align:center;
font-size:40px;
margin:40px;
color:#00ff66;
}

.courses{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:25px;
padding:30px;
}

.card{
background:#111;
border-radius:10px;
overflow:hidden;
transition:.3s;
}

.card:hover{
transform:scale(1.05);
}

.card img{
width:100%;
height:200px;
object-fit:cover;
}

.card h2{
padding:15px;
color:#00ff66;
}

.card p{
padding:15px;
}

.download{
display:block;
margin:20px;
text-align:center;
background:#00ff66;
padding:12px;
color:black;
text-decoration:none;
font-weight:bold;
}

footer{
background:#000;
padding:20px;
text-align:center;
margin-top:40px;
}
</style>
</head>

<body>

<header>

<div class="logo">Cyber Academy</div>

<nav>
<a href="#">Home</a>
<a href="#">Courses</a>
<a href="#">Downloads</a>
<a href="#">Contact</a>
</nav>

</header>

<section class="hero">

<h1>Learn Cybersecurity</h1>

<p>Ethical Hacking • Networking • Digital Forensics • Linux</p>

<button>Explore Courses</button>

</section>

<div class="login">

<h2 style="text-align:center;color:#00ff66;">Login</h2>

<input type="text" placeholder="Username">

<input type="password" placeholder="Password">

<button>Login</button>

</div>

<h1 class="title">Popular Courses</h1>

<section class="courses">

<div class="card">

<img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=900&q=80">

<h2>Introduction to Cybersecurity</h2>

<p>Learn cybersecurity fundamentals, online safety, and security best practices.</p>

<a class="download" href="#">Download PDF</a>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1517430816045-df4b7de11d1d?auto=format&fit=crop&w=900&q=80">

<h2>Linux Basics</h2>

<p>Master Linux commands and administration skills used in cybersecurity.</p>

<a class="download" href="#">Download Notes</a>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=900&q=80">

<h2>Networking Essentials</h2>

<p>Understand TCP/IP, routing, switching, DNS, and network troubleshooting.</p>

<a class="download" href="#">Download Course</a>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=900&q=80">

<h2>Web Security</h2>

<p>Learn about common web vulnerabilities and secure coding practices.</p>

<a class="download" href="#">Download PDF</a>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=900&q=80">

<h2>Digital Forensics</h2>

<p>Introduction to collecting and analyzing digital evidence responsibly.</p>

<a class="download" href="#">Download</a>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=900&q=80">

<h2>Security Tools Overview</h2>

<p>Explore widely used cybersecurity tools in legal, authorized environments.</p>

<a class="download" href="#">Download</a>

</div>

</section>

<footer>

© 2026 Cyber Academy | Learn Ethical Hacking & Cybersecurity

</footer>

</body>
</html>
