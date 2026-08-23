# Sanjeev9119.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>UPSK Manihari | Official School Website</title>

<meta name="description"
content="Official website of UPSK Manihari. School information, notices, events, gallery, academics, achievements and admissions.">

<meta name="keywords"
content="UPSK Manihari, Manihari school, UPSK, school in Manihari, Uttar Pradesh school">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>

/* =========================================================
   GLOBAL
========================================================= */

:root{
    --primary:#123b75;
    --primary2:#0b5ed7;
    --secondary:#f59e0b;
    --green:#0f8b4c;
    --dark:#10233f;
    --text:#526071;
    --light:#f5f8fc;
    --white:#ffffff;
    --border:#e4eaf2;
    --shadow:0 15px 40px rgba(20,55,95,.10);
    --radius:18px;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    scroll-behavior:smooth;
}

body{
    font-family:'Inter',sans-serif;
    color:var(--text);
    background:#fff;
    line-height:1.7;
}

h1,h2,h3,h4,h5{
    font-family:'Poppins',sans-serif;
    color:var(--dark);
}

a{
    text-decoration:none;
    color:inherit;
}

img{
    max-width:100%;
    display:block;
}

button,
input,
textarea,
select{
    font-family:inherit;
}

.container{
    width:min(1180px,92%);
    margin:auto;
}

.section{
    padding:90px 0;
}

.section-title{
    text-align:center;
    max-width:720px;
    margin:0 auto 50px;
}

.section-title .tag{
    display:inline-block;
    color:var(--primary2);
    background:#eaf2ff;
    padding:7px 16px;
    border-radius:50px;
    font-weight:700;
    font-size:13px;
    margin-bottom:12px;
}

.section-title h2{
    font-size:38px;
    margin-bottom:12px;
}

.section-title p{
    color:#6b7788;
}

.btn{
    display:inline-flex;
    align-items:center;
    justify-content:center;
    gap:8px;
    padding:13px 22px;
    border-radius:10px;
    font-weight:700;
    border:none;
    cursor:pointer;
    transition:.3s;
}

.btn-primary{
    background:var(--primary2);
    color:#fff;
}

.btn-primary:hover{
    background:var(--primary);
    transform:translateY(-2px);
}

.btn-gold{
    background:var(--secondary);
    color:#172033;
}

.btn-outline{
    border:1px solid rgba(255,255,255,.5);
    color:#fff;
}

.btn-outline:hover{
    background:#fff;
    color:var(--primary);
}


/* =========================================================
   TOP BAR
========================================================= */

.topbar{
    background:#0c2445;
    color:#fff;
    font-size:13px;
}

.topbar-inner{
    min-height:38px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:20px;
}

.topbar a{
    color:#fff;
}

.top-links{
    display:flex;
    gap:20px;
}


/* =========================================================
   NAVBAR
========================================================= */

header{
    position:sticky;
    top:0;
    z-index:1000;
    background:rgba(255,255,255,.96);
    backdrop-filter:blur(12px);
    box-shadow:0 2px 15px rgba(0,0,0,.06);
}

.navbar{
    min-height:78px;
    display:flex;
    align-items:center;
    justify-content:space-between;
}

.logo{
    display:flex;
    align-items:center;
    gap:12px;
}

.logo-symbol{
    width:50px;
    height:50px;
    background:linear-gradient(135deg,var(--primary),var(--primary2));
    color:#fff;
    border-radius:14px;
    display:grid;
    place-items:center;
    font-size:23px;
    font-weight:800;
}

.logo-text h3{
    font-size:18px;
    line-height:1.2;
}

.logo-text span{
    font-size:11px;
    color:#718096;
}

.nav-links{
    display:flex;
    align-items:center;
    gap:24px;
    list-style:none;
}

.nav-links a{
    font-size:14px;
    font-weight:600;
    color:#334155;
}

.nav-links a:hover{
    color:var(--primary2);
}

.menu-btn{
    display:none;
    border:none;
    background:none;
    font-size:28px;
    cursor:pointer;
}


/* =========================================================
   HERO
========================================================= */

.hero{
    min-height:650px;
    background:
        linear-gradient(90deg,rgba(5,28,59,.95),rgba(8,55,105,.72),rgba(8,55,105,.25)),
        url("https://images.unsplash.com/photo-1580582932707-520aed937b7b?auto=format&fit=crop&w=1800&q=85")
        center/cover;
    display:flex;
    align-items:center;
    color:#fff;
}

.hero-content{
    max-width:720px;
}

.hero-badge{
    display:inline-flex;
    background:rgba(255,255,255,.12);
    border:1px solid rgba(255,255,255,.25);
    padding:8px 16px;
    border-radius:50px;
    font-size:13px;
    margin-bottom:20px;
}

.hero h1{
    color:#fff;
    font-size:58px;
    line-height:1.12;
    margin-bottom:20px;
}

.hero h1 span{
    color:#ffc44d;
}

.hero p{
    font-size:18px;
    color:#e7eef8;
    max-width:650px;
    margin-bottom:30px;
}

.hero-buttons{
    display:flex;
    flex-wrap:wrap;
    gap:12px;
}


/* =========================================================
   QUICK CARDS
========================================================= */

.quick-wrap{
    margin-top:-55px;
    position:relative;
    z-index:5;
}

.quick-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    background:#fff;
    border-radius:20px;
    box-shadow:var(--shadow);
    overflow:hidden;
}

.quick-card{
    padding:27px 22px;
    display:flex;
    gap:15px;
    align-items:center;
    border-right:1px solid var(--border);
}

.quick-card:last-child{
    border-right:none;
}

.quick-icon{
    width:48px;
    height:48px;
    flex-shrink:0;
    background:#edf4ff;
    color:var(--primary2);
    border-radius:12px;
    display:grid;
    place-items:center;
    font-size:22px;
}

.quick-card h4{
    font-size:15px;
}

.quick-card p{
    font-size:12px;
}


/* =========================================================
   ABOUT
========================================================= */

.about-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:60px;
    align-items:center;
}

.about-image{
    position:relative;
}

.about-image img{
    width:100%;
    height:500px;
    object-fit:cover;
    border-radius:25px;
}

.experience{
    position:absolute;
    bottom:25px;
    right:-25px;
    background:var(--secondary);
    color:#172033;
    padding:20px 25px;
    border-radius:15px;
    box-shadow:var(--shadow);
}

.experience strong{
    font-size:30px;
    display:block;
}

.about-content .tag{
    color:var(--primary2);
    font-weight:800;
    font-size:14px;
}

.about-content h2{
    font-size:40px;
    margin:10px 0 18px;
}

.about-content p{
    margin-bottom:18px;
}

.check-list{
    list-style:none;
    margin:25px 0;
}

.check-list li{
    margin:10px 0;
    color:#3f4d60;
}

.check-list li::before{
    content:"✓";
    display:inline-grid;
    place-items:center;
    width:23px;
    height:23px;
    margin-right:10px;
    background:#e7f7ef;
    color:var(--green);
    border-radius:50%;
    font-weight:bold;
}


/* =========================================================
   STATS
========================================================= */

.stats{
    background:linear-gradient(135deg,#0b315f,#0b5ed7);
    color:#fff;
}

.stats-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:20px;
}

.stat{
    text-align:center;
    padding:20px;
}

.stat strong{
    font-family:'Poppins';
    display:block;
    font-size:42px;
    color:#fff;
}

.stat span{
    color:#d8e7fa;
}


/* =========================================================
   FEATURES
========================================================= */

.features{
    background:var(--light);
}

.feature-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:22px;
}

.feature-card{
    background:#fff;
    padding:30px;
    border-radius:18px;
    border:1px solid var(--border);
    transition:.3s;
}

.feature-card:hover{
    transform:translateY(-7px);
    box-shadow:var(--shadow);
}

.feature-icon{
    width:55px;
    height:55px;
    display:grid;
    place-items:center;
    border-radius:14px;
    background:#eaf2ff;
    color:var(--primary2);
    font-size:25px;
    margin-bottom:18px;
}

.feature-card h3{
    margin-bottom:8px;
    font-size:19px;
}


/* =========================================================
   NOTICE BOARD
========================================================= */

.notice-section{
    background:#fff;
}

.notice-grid{
    display:grid;
    grid-template-columns:1.1fr .9fr;
    gap:30px;
}

.notice-box{
    border:1px solid var(--border);
    border-radius:20px;
    overflow:hidden;
    background:#fff;
}

.notice-header{
    padding:20px 24px;
    background:#f5f8fc;
    display:flex;
    align-items:center;
    justify-content:space-between;
}

.notice-header h3{
    font-size:20px;
}

.notice-list{
    list-style:none;
}

.notice-item{
    padding:18px 24px;
    display:flex;
    gap:16px;
    border-top:1px solid var(--border);
}

.notice-date{
    min-width:58px;
    height:58px;
    border-radius:10px;
    background:#eaf2ff;
    color:var(--primary2);
    text-align:center;
    display:grid;
    place-items:center;
    line-height:1.1;
}

.notice-date strong{
    font-size:19px;
}

.notice-item h4{
    font-size:15px;
}

.notice-item small{
    color:#8893a3;
}


/* =========================================================
   ACADEMICS
========================================================= */

.academic-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:25px;
}

.academic-card{
    padding:35px;
    border-radius:20px;
    background:#fff;
    border:1px solid var(--border);
    box-shadow:0 5px 20px rgba(20,55,95,.04);
}

.academic-card .number{
    color:var(--primary2);
    font-size:35px;
    font-weight:800;
}

.academic-card h3{
    margin:5px 0 10px;
}


/* =========================================================
   GALLERY
========================================================= */

.gallery-section{
    background:var(--light);
}

.gallery-controls{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:10px;
    margin-bottom:30px;
}

.filter-btn{
    padding:9px 18px;
    border-radius:50px;
    border:1px solid var(--border);
    background:#fff;
    cursor:pointer;
    font-weight:600;
}

.filter-btn.active,
.filter-btn:hover{
    background:var(--primary2);
    color:#fff;
}

.gallery-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:15px;
}

.gallery-item{
    position:relative;
    height:230px;
    border-radius:15px;
    overflow:hidden;
    background:#dce5ef;
}

.gallery-item img,
.gallery-item video{
    width:100%;
    height:100%;
    object-fit:cover;
}

.gallery-overlay{
    position:absolute;
    left:0;
    right:0;
    bottom:0;
    padding:40px 15px 15px;
    color:#fff;
    background:linear-gradient(transparent,rgba(0,0,0,.8));
}


/* =========================================================
   UPLOAD PANEL
========================================================= */

.admin-panel{
    background:#0d2749;
    color:#fff;
    border-radius:24px;
    padding:35px;
    margin-top:35px;
}

.admin-panel h3{
    color:#fff;
    margin-bottom:8px;
}

.admin-panel p{
    color:#cbd8e8;
    margin-bottom:20px;
}

.upload-form{
    display:flex;
    flex-wrap:wrap;
    gap:12px;
}

.upload-form input[type="file"]{
    flex:1;
    min-width:250px;
    background:#fff;
    color:#333;
    padding:12px;
    border-radius:8px;
}


/* =========================================================
   EVENTS
========================================================= */

.events-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:22px;
}

.event-card{
    border:1px solid var(--border);
    border-radius:18px;
    overflow:hidden;
    background:#fff;
}

.event-card img{
    height:190px;
    width:100%;
    object-fit:cover;
}

.event-content{
    padding:22px;
}

.event-date{
    color:var(--primary2);
    font-size:12px;
    font-weight:800;
    text-transform:uppercase;
}

.event-content h3{
    margin:7px 0;
}


/* =========================================================
   FACULTY
========================================================= */

.faculty-section{
    background:var(--light);
}

.faculty-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:20px;
}

.faculty-card{
    background:#fff;
    border-radius:18px;
    overflow:hidden;
    text-align:center;
    border:1px solid var(--border);
}

.faculty-card img{
    height:270px;
    width:100%;
    object-fit:cover;
}

.faculty-info{
    padding:20px;
}

.faculty-info h3{
    font-size:17px;
}

.faculty-info p{
    font-size:13px;
}


/* =========================================================
   ACHIEVEMENTS
========================================================= */

.achievement-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:22px;
}

.achievement{
    padding:28px;
    border-radius:18px;
    background:#fff8e7;
    border:1px solid #f7df9c;
}

.achievement-icon{
    font-size:32px;
}


/* =========================================================
   ADMISSION
========================================================= */

.admission{
    background:
        linear-gradient(135deg,rgba(8,44,83,.96),rgba(9,91,184,.92)),
        url("https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&w=1600&q=80")
        center/cover;
    color:#fff;
}

.admission-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:60px;
    align-items:center;
}

.admission h2{
    color:#fff;
    font-size:42px;
}

.admission p{
    color:#dbe8f6;
    margin:15px 0 25px;
}

.admission-list{
    list-style:none;
}

.admission-list li{
    margin:12px 0;
}

.admission-list li::before{
    content:"✓";
    margin-right:10px;
    color:#ffd15c;
}

.form-box{
    background:#fff;
    padding:30px;
    border-radius:20px;
    box-shadow:var(--shadow);
}

.form-box h3{
    margin-bottom:20px;
}

.form-group{
    margin-bottom:14px;
}

.form-group label{
    display:block;
    font-size:13px;
    font-weight:700;
    margin-bottom:5px;
    color:#39475a;
}

.form-group input,
.form-group select,
.form-group textarea{
    width:100%;
    padding:12px 14px;
    border:1px solid var(--border);
    border-radius:9px;
    outline:none;
}

.form-group textarea{
    min-height:90px;
    resize:vertical;
}


/* =========================================================
   CONTACT
========================================================= */

.contact-grid{
    display:grid;
    grid-template-columns:.8fr 1.2fr;
    gap:30px;
}

.contact-card{
    border:1px solid var(--border);
    border-radius:20px;
    padding:30px;
}

.contact-item{
    display:flex;
    gap:15px;
    margin:20px 0;
}

.contact-icon{
    width:45px;
    height:45px;
    background:#eaf2ff;
    color:var(--primary2);
    border-radius:10px;
    display:grid;
    place-items:center;
    flex-shrink:0;
}

.map{
    min-height:450px;
    border-radius:20px;
    overflow:hidden;
    border:1px solid var(--border);
}

.map iframe{
    width:100%;
    height:100%;
    min-height:450px;
    border:0;
}


/* =========================================================
   FOOTER
========================================================= */

footer{
    background:#081c34;
    color:#b9c7d8;
    padding-top:65px;
}

.footer-grid{
    display:grid;
    grid-template-columns:1.5fr 1fr 1fr 1fr;
    gap:35px;
    padding-bottom:50px;
}

footer h3,
footer h4{
    color:#fff;
    margin-bottom:18px;
}

footer ul{
    list-style:none;
}

footer li{
    margin:9px 0;
}

footer a:hover{
    color:#fff;
}

.footer-bottom{
    border-top:1px solid rgba(255,255,255,.1);
    padding:20px 0;
    text-align:center;
    font-size:13px;
}


/* =========================================================
   SEARCH
========================================================= */

.search-modal{
    position:fixed;
    inset:0;
    background:rgba(3,15,30,.8);
    backdrop-filter:blur(8px);
    z-index:2000;
    display:none;
    align-items:flex-start;
    justify-content:center;
    padding-top:100px;
}

.search-modal.active{
    display:flex;
}

.search-box{
    width:min(700px,90%);
    background:#fff;
    padding:25px;
    border-radius:20px;
}

.search-box input{
    width:100%;
    padding:15px;
    font-size:18px;
    border:1px solid var(--border);
    border-radius:10px;
}

.search-results{
    margin-top:15px;
    max-height:400px;
    overflow:auto;
}

.result{
    padding:14px;
    border-bottom:1px solid var(--border);
}

.close-search{
    float:right;
    border:0;
    background:none;
    font-size:25px;
    cursor:pointer;
}


/* =========================================================
   BACK TO TOP
========================================================= */

.top-btn{
    position:fixed;
    right:20px;
    bottom:20px;
    width:45px;
    height:45px;
    border:none;
    border-radius:50%;
    background:var(--primary2);
    color:#fff;
    cursor:pointer;
    display:none;
    z-index:999;
}


/* =========================================================
   RESPONSIVE
========================================================= */

@media(max-width:1000px){

    .nav-links{
        position:absolute;
        top:78px;
        left:0;
        right:0;
        background:#fff;
        flex-direction:column;
        align-items:flex-start;
        padding:20px 5%;
        box-shadow:0 10px 20px rgba(0,0,0,.08);
        display:none;
    }

    .nav-links.active{
        display:flex;
    }

    .menu-btn{
        display:block;
    }

    .hero h1{
        font-size:45px;
    }

    .quick-grid{
        grid-template-columns:repeat(2,1fr);
    }

    .quick-card{
        border-bottom:1px solid var(--border);
    }

    .about-grid,
    .admission-grid,
    .contact-grid,
    .notice-grid{
        grid-template-columns:1fr;
    }

    .gallery-grid{
        grid-template-columns:repeat(3,1fr);
    }

    .faculty-grid{
        grid-template-columns:repeat(2,1fr);
    }

    .footer-grid{
        grid-template-columns:repeat(2,1fr);
    }
}


@media(max-width:700px){

    .topbar-inner{
        justify-content:center;
    }

    .top-links{
        display:none;
    }

    .section{
        padding:65px 0;
    }

    .section-title h2{
        font-size:29px;
    }

    .hero{
        min-height:600px;
    }

    .hero h1{
        font-size:36px;
    }

    .hero p{
        font-size:15px;
    }

    .quick-grid{
        grid-template-columns:1fr;
    }

    .quick-card{
        border-right:none;
    }

    .feature-grid,
    .academic-grid,
    .events-grid,
    .achievement-grid{
        grid-template-columns:1fr;
    }

    .gallery-grid{
        grid-template-columns:repeat(2,1fr);
    }

    .faculty-grid{
        grid-template-columns:1fr 1fr;
    }

    .stats-grid{
        grid-template-columns:repeat(2,1fr);
    }

    .stat strong{
        font-size:32px;
    }

    .footer-grid{
        grid-template-columns:1fr;
    }

    .about-image img{
        height:350px;
    }

    .experience{
        right:10px;
    }

}

</style>
</head>


<body>


<!-- ======================================================
     TOP BAR
====================================================== -->

<div class="topbar">
    <div class="container topbar-inner">

        <div>
            📢 Welcome to UPSK Manihari
        </div>

        <div class="top-links">
            <a href="#notices">Notice Board</a>
            <a href="#admission">Admissions</a>
            <a href="#contact">Contact</a>
        </div>

    </div>
</div>


<!-- ======================================================
     NAVIGATION
====================================================== -->

<header>

<div class="container navbar">

    <a href="#home" class="logo">

        <div class="logo-symbol">
            U
        </div>

        <div class="logo-text">
            <h3>UPSK Manihari</h3>
            <span>Education • Character • Excellence</span>
        </div>

    </a>


    <button class="menu-btn" onclick="toggleMenu()">
        ☰
    </button>


    <ul class="nav-links" id="navLinks">

        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#academics">Academics</a></li>
        <li><a href="#notices">Notices</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#events">Events</a></li>
        <li><a href="#admission">Admissions</a></li>
        <li><a href="#contact">Contact</a></li>

        <li>
            <button class="btn btn-primary" onclick="openSearch()">
                🔎 Search
            </button>
        </li>

    </ul>

</div>

</header>



<!-- ======================================================
     HERO
====================================================== -->

<section class="hero" id="home">

<div class="container">

    <div class="hero-content">

        <div class="hero-badge">
            🏫 Welcome to Our School
        </div>

        <h1>
            UPSK <span>Manihari</span>
        </h1>

        <p>
            A place where young minds learn, grow,
            discover their potential and build a bright future.
        </p>

        <div class="hero-buttons">

            <a href="#about" class="btn btn-gold">
                Discover Our School →
            </a>

            <a href="#admission" class="btn btn-outline">
                Admission Enquiry
            </a>

        </div>

    </div>

</div>

</section>



<!-- ======================================================
     QUICK LINKS
====================================================== -->

<div class="quick-wrap">

<div class="container">

<div class="quick-grid">

    <a href="#admission" class="quick-card">

        <div class="quick-icon">🎓</div>

        <div>
            <h4>Admissions</h4>
            <p>Start your admission enquiry</p>
        </div>

    </a>


    <a href="#notices" class="quick-card">

        <div class="quick-icon">📢</div>

        <div>
            <h4>Latest Notices</h4>
            <p>Important school updates</p>
        </div>

    </a>


    <a href="#gallery" class="quick-card">

        <div class="quick-icon">📸</div>

        <div>
            <h4>School Gallery</h4>
            <p>Photos & videos</p>
        </div>

    </a>


    <a href="#contact" class="quick-card">

        <div class="quick-icon">📞</div>

        <div>
            <h4>Contact Us</h4>
            <p>Get in touch with school</p>
        </div>

    </a>

</div>

</div>

</div>



<!-- ======================================================
     ABOUT
====================================================== -->

<section class="section" id="about">

<div class="container">

<div class="about-grid">

    <div class="about-image">

        <img
        src="https://images.unsplash.com/photo-1503676260728-1c00da094a0b?auto=format&fit=crop&w=1000&q=85"
        alt="School campus">

        <div class="experience">

            <strong>UPSK</strong>
            Manihari

        </div>

    </div>


    <div class="about-content">

        <div class="tag">
            ABOUT OUR SCHOOL
        </div>

        <h2>
            Inspiring Students To Learn & Lead
        </h2>

        <p>
            UPSK Manihari is committed to providing
            students with a positive, disciplined and
            inspiring environment for learning.
        </p>

        <p>
            Our aim is to develop not only academic
            knowledge but also confidence, creativity,
            discipline, responsibility and good values.
        </p>


        <ul class="check-list">

            <li>Student-focused learning</li>
            <li>Experienced and dedicated teachers</li>
            <li>Academic and co-curricular activities</li>
            <li>Safe and supportive environment</li>

        </ul>


        <a href="#contact" class="btn btn-primary">
            Know More About Us →
        </a>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     STATS
====================================================== -->

<section class="stats">

<div class="container">

<div class="stats-grid">

    <div class="stat">
        <strong>500+</strong>
        <span>Students</span>
    </div>

    <div class="stat">
        <strong>30+</strong>
        <span>Teachers & Staff</span>
    </div>

    <div class="stat">
        <strong>20+</strong>
        <span>Years of Learning</span>
    </div>

    <div class="stat">
        <strong>100+</strong>
        <span>Activities & Events</span>
    </div>

</div>

</div>

</section>



<!-- ======================================================
     WHY CHOOSE US
====================================================== -->

<section class="section features">

<div class="container">

<div class="section-title">

    <span class="tag">
        WHY CHOOSE US
    </span>

    <h2>
        Learning Beyond The Classroom
    </h2>

    <p>
        We focus on creating an environment where
        students can learn with confidence and curiosity.
    </p>

</div>


<div class="feature-grid">

    <div class="feature-card">

        <div class="feature-icon">📚</div>

        <h3>Quality Education</h3>

        <p>
            Strong academic foundations with
            student-friendly teaching methods.
        </p>

    </div>


    <div class="feature-card">

        <div class="feature-icon">👨‍🏫</div>

        <h3>Dedicated Teachers</h3>

        <p>
            Teachers who encourage students to
            ask questions, explore and improve.
        </p>

    </div>


    <div class="feature-card">

        <div class="feature-icon">🏃</div>

        <h3>Sports & Activities</h3>

        <p>
            Opportunities for physical fitness,
            teamwork and healthy competition.
        </p>

    </div>


    <div class="feature-card">

        <div class="feature-icon">🎨</div>

        <h3>Creative Learning</h3>

        <p>
            Art, culture, projects and activities
            that encourage creativity.
        </p>

    </div>


    <div class="feature-card">

        <div class="feature-icon">💻</div>

        <h3>Digital Learning</h3>

        <p>
            Modern digital resources can support
            classroom learning and exploration.
        </p>

    </div>


    <div class="feature-card">

        <div class="feature-icon">🌱</div>

        <h3>Character Building</h3>

        <p>
            Developing discipline, kindness,
            responsibility and confidence.
        </p>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     NOTICE BOARD
====================================================== -->

<section class="section notice-section" id="notices">

<div class="container">

<div class="section-title">

    <span class="tag">
        SCHOOL UPDATES
    </span>

    <h2>
        Notice Board
    </h2>

    <p>
        Important announcements and information
        for students and parents.
    </p>

</div>


<div class="notice-grid">


    <div class="notice-box">

        <div class="notice-header">

            <h3>Latest Notices</h3>

            <span>📢</span>

        </div>


        <ul class="notice-list">

            <li class="notice-item">

                <div class="notice-date">
                    <strong>15</strong>
                    <small>JUN</small>
                </div>

                <div>
                    <h4>School Reopening Notice</h4>
                    <small>Important information for students and parents.</small>
                </div>

            </li>


            <li class="notice-item">

                <div class="notice-date">
                    <strong>20</strong>
                    <small>JUN</small>
                </div>

                <div>
                    <h4>Parent Teacher Meeting</h4>
                    <small>Parents are requested to attend the meeting.</small>
                </div>

            </li>


            <li class="notice-item">

                <div class="notice-date">
                    <strong>05</strong>
                    <small>JUL</small>
                </div>

                <div>
                    <h4>Academic Activity Schedule</h4>
                    <small>View the upcoming school activities.</small>
                </div>

            </li>

        </ul>

    </div>



    <div class="notice-box">

        <div class="notice-header">

            <h3>Downloads</h3>

            <span>📥</span>

        </div>


        <ul class="notice-list">

            <li class="notice-item">
                📄
                <div>
                    <h4>School Admission Form</h4>
                    <small>Download admission form</small>
                </div>
            </li>

            <li class="notice-item">
                📄
                <div>
                    <h4>School Calendar</h4>
                    <small>Academic year calendar</small>
                </div>
            </li>

            <li class="notice-item">
                📄
                <div>
                    <h4>Important Guidelines</h4>
                    <small>Information for parents and students</small>
                </div>
            </li>

        </ul>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     ACADEMICS
====================================================== -->

<section class="section" id="academics">

<div class="container">

<div class="section-title">

    <span class="tag">
        ACADEMICS
    </span>

    <h2>
        Education For Every Stage
    </h2>

    <p>
        Replace the sample information below with the
        actual classes and curriculum of UPSK Manihari.
    </p>

</div>


<div class="academic-grid">

    <div class="academic-card">

        <div class="number">01</div>

        <h3>Primary Education</h3>

        <p>
            Building strong foundations in language,
            mathematics, science and general awareness.
        </p>

    </div>


    <div class="academic-card">

        <div class="number">02</div>

        <h3>Middle School</h3>

        <p>
            Developing deeper understanding,
            problem solving and independent learning.
        </p>

    </div>


    <div class="academic-card">

        <div class="number">03</div>

        <h3>Co-Curricular Learning</h3>

        <p>
            Sports, cultural activities, art,
            competitions and other student activities.
        </p>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     GALLERY
====================================================== -->

<section class="section gallery-section" id="gallery">

<div class="container">

<div class="section-title">

    <span class="tag">
        SCHOOL LIFE
    </span>

    <h2>
        Photo & Video Gallery
    </h2>

    <p>
        Upload and showcase school events, classrooms,
        activities, celebrations and achievements.
    </p>

</div>


<div class="gallery-controls">

    <button class="filter-btn active" onclick="filterGallery('all',this)">
        All
    </button>

    <button class="filter-btn" onclick="filterGallery('photo',this)">
        Photos
    </button>

    <button class="filter-btn" onclick="filterGallery('video',this)">
        Videos
    </button>

</div>


<div class="gallery-grid" id="galleryGrid">

    <div class="gallery-item" data-type="photo">

        <img
        src="https://images.unsplash.com/photo-1577896851231-70ef18881754?auto=format&fit=crop&w=900&q=80"
        alt="Students">

        <div class="gallery-overlay">
            Students & Learning
        </div>

    </div>


    <div class="gallery-item" data-type="photo">

        <img
        src="https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=900&q=80"
        alt="Classroom">

        <div class="gallery-overlay">
            Classroom Activities
        </div>

    </div>


    <div class="gallery-item" data-type="photo">

        <img
        src="https://images.unsplash.com/photo-1546410531-bb4caa6b424d?auto=format&fit=crop&w=900&q=80"
        alt="School activity">

        <div class="gallery-overlay">
            School Activities
        </div>

    </div>


    <div class="gallery-item" data-type="photo">

        <img
        src="https://images.unsplash.com/photo-1529390079861-591de354faf5?auto=format&fit=crop&w=900&q=80"
        alt="Students">

        <div class="gallery-overlay">
            Student Life
        </div>

    </div>

</div>


<!-- UPLOAD AREA -->

<div class="admin-panel">

    <h3>📤 Add School Photos & Videos</h3>

    <p>
        Select photos or videos from your computer.
        They will appear in the gallery immediately.
    </p>

    <div class="upload-form">

        <input
            type="file"
            id="mediaUpload"
            accept="image/*,video/*"
            multiple
        >

        <button
            class="btn btn-gold"
            onclick="uploadMedia()"
        >
            Upload Media
        </button>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     EVENTS
====================================================== -->

<section class="section" id="events">

<div class="container">

<div class="section-title">

    <span class="tag">
        SCHOOL EVENTS
    </span>

    <h2>
        Upcoming Activities
    </h2>

    <p>
        Keep students and parents informed about
        upcoming school programmes.
    </p>

</div>


<div class="events-grid">

    <article class="event-card">

        <img
        src="https://images.unsplash.com/photo-1509099836639-18ba02c7f2d0?auto=format&fit=crop&w=900&q=80"
        alt="Sports">

        <div class="event-content">

            <div class="event-date">
                JULY 2026
            </div>

            <h3>
                Annual Sports Activities
            </h3>

            <p>
                Sports and physical activities for students.
            </p>

        </div>

    </article>


    <article class="event-card">

        <img
        src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?auto=format&fit=crop&w=900&q=80"
        alt="Education">

        <div class="event-content">

            <div class="event-date">
                AUGUST 2026
            </div>

            <h3>
                Educational Activities
            </h3>

            <p>
                Interactive activities and learning programmes.
            </p>

        </div>

    </article>


    <article class="event-card">

        <img
        src="https://images.unsplash.com/photo-1503676382389-4809596d5290?auto=format&fit=crop&w=900&q=80"
        alt="Students">

        <div class="event-content">

            <div class="event-date">
                AUGUST 2026
            </div>

            <h3>
                Cultural Programme
            </h3>

            <p>
                Celebrating creativity, culture and talent.
            </p>

        </div>

    </article>

</div>

</div>

</section>



<!-- ======================================================
     FACULTY
====================================================== -->

<section class="section faculty-section">

<div class="container">

<div class="section-title">

    <span class="tag">
        OUR TEAM
    </span>

    <h2>
        Meet Our Teachers
    </h2>

    <p>
        Replace these sample profiles with the actual
        teachers and staff of UPSK Manihari.
    </p>

</div>


<div class="faculty-grid">

    <div class="faculty-card">

        <img
        src="https://images.unsplash.com/photo-1544717305-2782549b5136?auto=format&fit=crop&w=700&q=80"
        alt="Teacher">

        <div class="faculty-info">

            <h3>Teacher Name</h3>

            <p>Senior Teacher</p>

        </div>

    </div>


    <div class="faculty-card">

        <img
        src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=700&q=80"
        alt="Teacher">

        <div class="faculty-info">

            <h3>Teacher Name</h3>

            <p>Subject Teacher</p>

        </div>

    </div>


    <div class="faculty-card">

        <img
        src="https://images.unsplash.com/photo-1580894732444-8ecded7900cd?auto=format&fit=crop&w=700&q=80"
        alt="Teacher">

        <div class="faculty-info">

            <h3>Teacher Name</h3>

            <p>Subject Teacher</p>

        </div>

    </div>


    <div class="faculty-card">

        <img
        src="https://images.unsplash.com/photo-1594824476967-48c8b964273f?auto=format&fit=crop&w=700&q=80"
        alt="Teacher">

        <div class="faculty-info">

            <h3>Teacher Name</h3>

            <p>Teacher</p>

        </div>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     ACHIEVEMENTS
====================================================== -->

<section class="section">

<div class="container">

<div class="section-title">

    <span class="tag">
        ACHIEVEMENTS
    </span>

    <h2>
        Celebrating Student Success
    </h2>

</div>


<div class="achievement-grid">

    <div class="achievement">

        <div class="achievement-icon">🏆</div>

        <h3>Academic Excellence</h3>

        <p>
            Add your school's actual academic
            achievements and results here.
        </p>

    </div>


    <div class="achievement">

        <div class="achievement-icon">🥇</div>

        <h3>Sports Achievement</h3>

        <p>
            Showcase sports competitions and
            student achievements.
        </p>

    </div>


    <div class="achievement">

        <div class="achievement-icon">🎨</div>

        <h3>Cultural Activities</h3>

        <p>
            Highlight art, cultural programmes,
            competitions and celebrations.
        </p>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     ADMISSION
====================================================== -->

<section class="section admission" id="admission">

<div class="container">

<div class="admission-grid">


    <div>

        <h2>
            Begin Your Child's Journey With Us
        </h2>

        <p>
            Interested in admission to UPSK Manihari?
            Submit an enquiry and the school can contact you.
        </p>


        <ul class="admission-list">

            <li>Simple admission enquiry</li>
            <li>Parent-friendly process</li>
            <li>Information about classes</li>
            <li>School visit enquiry</li>

        </ul>

    </div>



    <div class="form-box">

        <h3>
            Admission Enquiry
        </h3>

        <form onsubmit="submitAdmission(event)">

            <div class="form-group">

                <label>Parent Name</label>

                <input
                type="text"
                id="parentName"
                required
                placeholder="Enter parent name">

            </div>


            <div class="form-group">

                <label>Student Name</label>

                <input
                type="text"
                id="studentName"
                required
                placeholder="Enter student name">

            </div>


            <div class="form-group">

                <label>Class</label>

                <select id="className" required>

                    <option value="">Select Class</option>

                    <option>Class 1</option>
                    <option>Class 2</option>
                    <option>Class 3</option>
                    <option>Class 4</option>
                    <option>Class 5</option>
                    <option>Class 6</option>
                    <option>Class 7</option>
                    <option>Class 8</option>

                </select>

            </div>


            <div class="form-group">

                <label>Mobile Number</label>

                <input
                type="tel"
                id="phone"
                required
                placeholder="Enter mobile number">

            </div>


            <div class="form-group">

                <label>Message</label>

                <textarea
                id="message"
                placeholder="Write your enquiry"></textarea>

            </div>


            <button class="btn btn-primary" type="submit">
                Submit Enquiry
            </button>

        </form>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     CONTACT
====================================================== -->

<section class="section" id="contact">

<div class="container">

<div class="section-title">

    <span class="tag">
        CONTACT US
    </span>

    <h2>
        We Are Here To Help
    </h2>

    <p>
        Replace the contact information below with
        the official details of UPSK Manihari.
    </p>

</div>


<div class="contact-grid">


    <div class="contact-card">

        <h3>
            School Information
        </h3>


        <div class="contact-item">

            <div class="contact-icon">📍</div>

            <div>

                <strong>Address</strong>

                <p>
                    UPSK Manihari,<br>
                    Manihari, Uttar Pradesh, India
                </p>

            </div>

        </div>


        <div class="contact-item">

            <div class="contact-icon">📞</div>

            <div>

                <strong>Phone</strong>

                <p>
                    +91 XXXXX XXXXX
                </p>

            </div>

        </div>


        <div class="contact-item">

            <div class="contact-icon">✉️</div>

            <div>

                <strong>Email</strong>

                <p>
                    school@example.com
                </p>

            </div>

        </div>


        <a
        href="https://www.google.com/maps/search/?api=1&query=Manihari+Uttar+Pradesh"
        target="_blank"
        class="btn btn-primary">

            📍 Open Location

        </a>

    </div>



    <div class="map">

        <iframe
        src="https://www.google.com/maps?q=Manihari%20Uttar%20Pradesh&output=embed"
        loading="lazy">
        </iframe>

    </div>

</div>

</div>

</section>



<!-- ======================================================
     FOOTER
====================================================== -->

<footer>

<div class="container">

<div class="footer-grid">


    <div>

        <div class="logo">

            <div class="logo-symbol">
                U
            </div>

            <div class="logo-text">

                <h3 style="color:white">
                    UPSK Manihari
                </h3>

                <span style="color:#aab8ca">
                    Education • Character • Excellence
                </span>

            </div>

        </div>

        <p style="margin-top:20px">

            Building confident, responsible and
            knowledgeable young minds.

        </p>

    </div>


    <div>

        <h4>Quick Links</h4>

        <ul>

            <li><a href="#about">About Us</a></li>
            <li><a href="#academics">Academics</a></li>
            <li><a href="#gallery">Gallery</a></li>
            <li><a href="#events">Events</a></li>

        </ul>

    </div>


    <div>

        <h4>Information</h4>

        <ul>

            <li><a href="#notices">Notices</a></li>
            <li><a href="#admission">Admissions</a></li>
            <li><a href="#contact">Contact</a></li>
            <li><a href="#">Privacy Policy</a></li>

        </ul>

    </div>


    <div>

        <h4>Contact</h4>

        <ul>

            <li>📍 Manihari, Uttar Pradesh</li>
            <li>📞 +91 XXXXX XXXXX</li>
            <li>✉️ school@example.com</li>

        </ul>

    </div>

</div>


<div class="footer-bottom">

    © <span id="year"></span> UPSK Manihari.
    All Rights Reserved.

</div>

</div>

</footer>



<!-- ======================================================
     SEARCH MODAL
====================================================== -->

<div class="search-modal" id="searchModal">

<div class="search-box">

    <button
    class="close-search"
    onclick="closeSearch()">
        ×
    </button>

    <h3>
        Search UPSK Manihari
    </h3>

    <br>

    <input
    type="text"
    id="searchInput"
    placeholder="Search notices, academics, gallery..."
    oninput="searchWebsite()">

    <div
    class="search-results"
    id="searchResults">

        <p>
            Start typing to search the website.
        </p>

    </div>

</div>

</div>



<!-- ======================================================
     BACK TO TOP
====================================================== -->

<button
class="top-btn"
id="topBtn"
onclick="window.scrollTo({top:0,behavior:'smooth'})">

    ↑

</button>



<!-- ======================================================
     JAVASCRIPT
====================================================== -->

<script>

/* =========================================================
   MOBILE MENU
========================================================= */

function toggleMenu(){

    document
    .getElementById("navLinks")
    .classList.toggle("active");

}


/* =========================================================
   YEAR
========================================================= */

document.getElementById("year").textContent =
    new Date().getFullYear();


/* =========================================================
   SEARCH
========================================================= */

function openSearch(){

    document
    .getElementById("searchModal")
    .classList.add("active");

    document
    .getElementById("searchInput")
    .focus();

}


function closeSearch(){

    document
    .getElementById("searchModal")
    .classList.remove("active");

}


const searchData = [

    {
        title:"About UPSK Manihari",
        text:"School information, mission, education and values.",
        link:"#about"
    },

    {
        title:"Academics",
        text:"Classes, academic education and curriculum.",
        link:"#academics"
    },

    {
        title:"School Notices",
        text:"Latest announcements and important notices.",
        link:"#notices"
    },

    {
        title:"Photo and Video Gallery",
        text:"School photographs and videos.",
        link:"#gallery"
    },

    {
        title:"School Events",
        text:"Upcoming programmes and activities.",
        link:"#events"
    },

    {
        title:"Admissions",
        text:"Admission enquiry and student admission.",
        link:"#admission"
    },

    {
        title:"Contact",
        text:"School address, phone and map.",
        link:"#contact"
    }

];


function searchWebsite(){

    const query =
        document
        .getElementById("searchInput")
        .value
        .toLowerCase()
        .trim();

    const results =
        document.getElementById("searchResults");

    if(!query){

        results.innerHTML =
        "<p>Start typing to search the website.</p>";

        return;

    }


    const matches =
        searchData.filter(item =>

            item.title.toLowerCase().includes(query) ||
            item.text.toLowerCase().includes(query)

        );


    if(matches.length === 0){

        results.innerHTML =
        "<p>No results found.</p>";

        return;

    }


    results.innerHTML =
        matches.map(item => `

            <div class="result">

                <a href="${item.link}"
                   onclick="closeSearch()">

                    <strong>${item.title}</strong>

                    <p>${item.text}</p>

                </a>

            </div>

        `).join("");

}


/* =========================================================
   GALLERY FILTER
========================================================= */

function filterGallery(type, button){

    document
    .querySelectorAll(".filter-btn")
    .forEach(btn => btn.classList.remove("active"));

    button.classList.add("active");


    document
    .querySelectorAll(".gallery-item")
    .forEach(item => {

        if(
            type === "all" ||
            item.dataset.type === type
        ){

            item.style.display = "block";

        }else{

            item.style.display = "none";

        }

    });

}


/* =========================================================
   MEDIA UPLOAD
========================================================= */

function uploadMedia(){

    const input =
        document.getElementById("mediaUpload");

    const gallery =
        document.getElementById("galleryGrid");


    if(!input.files.length){

        alert("Please select a photo or video first.");

        return;

    }


    Array.from(input.files).forEach(file => {

        const url =
            URL.createObjectURL(file);

        const item =
            document.createElement("div");

        item.className =
            "gallery-item";

        const type =
            file.type.startsWith("video")
            ? "video"
            : "photo";

        item.dataset.type = type;


        if(type === "video"){

            item.innerHTML = `

                <video
                    src="${url}"
                    controls
                    preload="metadata">
                </video>

                <div class="gallery-overlay">
                    ${file.name}
                </div>

            `;

        }else{

            item.innerHTML = `

                <img
                    src="${url}"
                    alt="${file.name}">

                <div class="gallery-overlay">
                    ${file.name}
                </div>

            `;

        }


        gallery.prepend(item);

    });


    alert(
        "Media added to the gallery on this device."
    );

    input.value = "";

}


/* =========================================================
   ADMISSION FORM
========================================================= */

function submitAdmission(event){

    event.preventDefault();


    const parent =
        document.getElementById("parentName").value;

    const student =
        document.getElementById("studentName").value;

    const className =
        document.getElementById("className").value;

    const phone =
        document.getElementById("phone").value;


    alert(

        "Thank you, " + parent +
        "!\n\n" +

        "Admission enquiry received for " +
        student +
        " (" + className + ").\n\n" +

        "Phone: " + phone

    );


    event.target.reset();

}


/* =========================================================
   BACK TO TOP
========================================================= */

window.addEventListener("scroll", function(){

    const button =
        document.getElementById("topBtn");

    if(window.scrollY > 500){

        button.style.display = "block";

    }else{

        button.style.display = "none";

    }

});


/* =========================================================
   CLOSE SEARCH WITH ESC
========================================================= */

document.addEventListener("keydown", function(e){

    if(e.key === "Escape"){

        closeSearch();

    }

});


/* =========================================================
   CLOSE MOBILE MENU AFTER CLICK
========================================================= */

document
.querySelectorAll("#navLinks a")
.forEach(link => {

    link.addEventListener("click", () => {

        document
        .getElementById("navLinks")
        .classList.remove("active");

    });

});

</script>

</body>
</html>
