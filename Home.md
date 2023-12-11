<!DOCTYPE html>
<html lang="en">
<head>
  <title>AboutYou_23-03029</title>
  <link rel="icon" href="\Users\alexa\Downloads\PICs\img.jpg" type="image/x-icon">
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css">
  <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Cookie">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
  <link rel="stylesheet" href="styles.css">
</head>
<body class="w3-purple w3-content" style="max-width:1600px">

<!-- Sidebar/menu -->
<nav class="w3-sidebar w3-collapse w3-black w3-animate-left" style="z-index:3;width:300px;" id="mySidebar"><br>
  <div class="w3-container">
    <a href="#" onclick="w3_close()" class="w3-hide-large w3-right w3-xlarge w3-padding w3-hover-grey" title="close menu">
      <i class="fa fa-remove"></i>
    </a>
    <img src="\Users\alexa\Downloads\PICs\img.jpg" style="width:45%;" class="w3-round"><br><br>
    <h4><b>Bio-Data</b></h4>
  </div>
  <div class="w3-bar-block">
    <a href="A.html" onclick="w3_close()" class="w3-bar-item w3-button w3-padding w3-text-teal"><i class="fa fa-user fa-fw w3-margin-right"></i>My Bio-Data</a> 
    <a href="A2.html" onclick="w3_close()" class="w3-bar-item w3-button w3-padding"><i class="fa fa-th-large fa-fw w3-margin-right"></i>Photos and More</a> 
    <a href="A3.html" onclick="w3_close()" class="w3-bar-item w3-button w3-padding"><i class="fa fa-envelope fa-fw w3-margin-right"></i>Contact Details</a>
  </div>
  <div class="w3-panel w3-medium">
    <a href="A3.html" class="w3-hover-opacity"><i class="fa fa-facebook-official"></i></a>
    <a href="A3.html" class="w3-hover-opacity"><i class="fa fa-twitter"></i></a>
    <a href="A3.html" class="w3-hover-opacity"><i class="fa fa-pinterest-p"></i></a>
    <a href="A3.html" class="w3-hover-opacity"><i class="fa fa-linkedin"></i></a>
  </div>
</nav>


<!-- !PAGE CONTENT! -->
<div class="w3-main" style="margin-left:300px">

  <!-- Header -->
  <header id="mybio-data">
    <a href="A.html"><img src="\Users\alexa\Downloads\PICs\img.jpg" style="width:75px;" class="w3-circle w3-right w3-margin w3-hide-large w3-hover-opacity"></a>
    <span class="w3-button w3-hide-large w3-xlarge w3-hover-text-grey" onclick="w3_open()"><i class="fa fa-bars"></i></span>
    <div class="w3-container">
      <h1><b class="larger-text">My Bio-Data</b></h1>
      <div class="w3-section w3-bottombar w3-padding-5"> 
        <button class="w3-button w3-white w3-text-teal w3-large" onclick="navigateTo('A.html')">
          <i class="fa fa-user w3-margin-right text2"></i><b>Bio-Data</b>
      </button>
      <button class="w3-button w3-white w3-large" onclick="navigateTo('A2.html')">
          <i class="fa fa-th-large w3-margin-right text2"></i><b>Photos and More</b>
      </button>
      <button class="w3-button w3-white w3-large" onclick="navigateTo('A3.html')">
          <i class="fa fa-envelope w3-margin-right text2"></i><b>Contact Details</b>
      </button>
      </div>
    </div>
    <script>
      function navigateTo(page) {
          window.location.href = page;
      }
  </script>
  </header>
  
  <!-- First Photo Grid-->
  <div class="w3-row-padding photo-grid w3-container-responsive w3-margin-bottom-responsive">
    <div class="w3-third w3-container w3-margin-bottom">
      <div class="w3-container w3-white">
        <img src="\Users\alexa\Downloads\PICs\233deaa6cdaf8fafc96692fbe82437ec.webp" alt="Michaella" style="width:100%" class="w3-hover-opacity" >
        <p><b><center class="larger-text1">All About Me</center></b></p>
        <p class="indented-paragraph w3-container1">Michaella P. Balagtas is my full name. My birth name is Michaella, but most people call me Micha or Miks, particularly my family and friends.</p>
      </div>
	  </div>
    <div class="w3-third w3-container w3-margin-bottom">
      <div class="w3-container w3-white">
        <p class="indented-paragraph w3-container1">I was born on May 27, 2005 in Gapan City, Nueva Ecija. Gemini is my zodiac sign.</p>
        <img src="\Users\alexa\Downloads\PICs\P_20180403_111418.jpg" alt="MOTHER & FATHER" style="width:100%" class="w3-hover-opacity">
        <p><b><center class="larger-text1">My Parents</center></b></p>
        <p class="indented-paragraph w3-container1">My mother's name is Merry Jane P. Balagtas. My mother was born on March 22, 1979, and my father, Reynante DG. Balagtas, was born on May 11, 1972.</p> 
      </div>
    </div>
    <div class="w3-third w3-container w3-margin-bottom">
      <div class="w3-container w3-white">
        <img src="\Users\alexa\Downloads\PICs\IMG_20220901_181955-EDIT (2).jpg" alt="MY BROTHER" style="width:100%" class="w3-hover-opacity">
        <p><b><center class="larger-text1">My Brother</center></b></p>
        <p class="indented-paragraph w3-container1">My younger brother, Reymer Paulo P. Balagtas, born on January 14, 2010, is affectionately called Paw by me, my family, and his friends. He enjoys making animations and playing games on his phone, favoring doing these over outdoor sports.</p>
      </div>
    </div>
  </div>

  <!-- Second Photo Grid-->
  <div class="w3-row-padding photo-grid w3-container-responsive w3-margin-bottom-responsive">
    <div class="w3-third w3-container w3-margin-bottom">
      <div class="w3-container w3-white">
        <img src="/Users/alexa/Downloads/PICs/adf9ffacab90802791e7d139519b854b_1689153945414_0.jpeg" alt="Graduation" style="width:100%" class="w3-hover-opacity">
        <p><b><center class="larger-text1">School</center></b></p>
        <p class="indented-paragraph w3-container1">I completed elementary at Gapan North Central School, continued to Juan R. Liwag Memorial High School, and graduated after pursuing the STEM strand in senior high.</p>
      </div>
    </div>
    <div class="w3-third w3-container w3-margin-bottom">
      <div class="w3-container w3-white">
        <p class="indented-paragraph w3-container1">Currently, I'm in my first year at the Batangas State University Alangilan Campus, pursuing a Bachelor of Science in Computer Science in the College of Information and Computing Science. I am excited to explore the dynamic world of computer science and see great potential for acquiring valuable skills and knowledge for my future professional pursuits.</p>
        <img src="https://batstate-u.edu.ph/wp-content/uploads/2020/11/Alangilan-entrance-facade.jpg" alt="BatStateUAlangilanCampus" style="width:100%" class="w3-hover-opacity">
        <p><b><center class="larger-text1">Batangas State University - Alangilan Campus</center></b></p>
      </div>
    </div>
    <div class="w3-third w3-container w3-margin-bottom">
      <div class="w3-container w3-white">
        <img src="/Users/alexa/Downloads/PICs/cs.jpg" alt="CS 1101" style="width:100%" class="w3-hover-opacity">
        <img src="/Users/alexa/Downloads/PICs/Untitled Project.jpg" alt="CS 1101" style="width:100%" class="w3-hover-opacity">
        <p><b><center class="larger-text1">CS 1101</center></b></p>
      </div>
    </div>
  </div>

  <!-- Pagination -->
  <div class="w3-center w3-padding-32 w3-container-responsive w3-margin-bottom-responsive">
    <div class="w3-bar">
      <a href="A3.html" class="w3-bar-item w3-button w3-hover-black w3-container1">«</a> 
      <a href="A.html" class="w3-bar-item w3-black w3-button w3-container1">1</a>
      <a href="A2.html" class="w3-bar-item w3-button w3-hover-black w3-container1">2</a>
      <a href="A3.html" class="w3-bar-item w3-button w3-hover-black w3-container1">3</a>
      <a href="A2.html" class="w3-bar-item w3-button w3-hover-black w3-container1">»</a> 
    </div>
  </div>

  <!-- Footer -->
  <footer class="footer-container w3-container-responsive w3-container2">
    <p>&copy; 2023 Michaella P. Balagtas CS1101. All rights reserved. | Designed with <i class="fa fa-heart"></i> by Me</p>
  </footer>

<!-- End page content -->
</div>

<script>
// Script to open and close sidebar
function w3_open() {
    document.getElementById("mySidebar").style.display = "block";
    document.getElementById("myOverlay").style.display = "block";
}
 
function w3_close() {
    document.getElementById("mySidebar").style.display = "none";
    document.getElementById("myOverlay").style.display = "none";
}
</script>

</body>
</html>

