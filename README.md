[index.html](https://github.com/user-attachments/files/26858479/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Interactive Website Development</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

<style>
body {
  margin:0;
  font-family:'Poppins',sans-serif;
}

/* Sections */
.section {
  min-height:100vh;
  display:none;
  color:white;
  padding:40px;
  background-size:cover;
  background-position:center;
}

.active { display:block; }

.overlay {
  background:rgba(0,0,0,0.75);
  padding:30px;
  border-radius:12px;
  max-width:900px;
  margin:auto;
}

/* Navigation buttons */
.nav-btns {
  display:flex;
  justify-content:space-between;
  margin-top:20px;
}

/* Clean Background Images */
#home{background-image:url('https://images.unsplash.com/photo-1498050108023-c5249f4df085');}
#task1 { background-image: url('https://picsum.photos/id/1005/1200/800'); }
#task2{background-image:url('https://images.unsplash.com/photo-1522202176988-66273c2fd55f');}
#task3{background-image:url('https://images.unsplash.com/photo-1492724441997-5dc865305da7');}
#task4{background-image:url('https://images.unsplash.com/photo-1504639725590-34d0984388bd');}
#task5 { background-image: url('https://picsum.photos/id/1024/1200/800'); }
#task6{background-image:url('https://images.unsplash.com/photo-1556740738-b6a63e27c4df');}
#task7{background-image:url('https://images.unsplash.com/photo-1521737604893-d14cc237f11d');}
#task8 { background-image: url('https://picsum.photos/id/1040/1200/800'); }#final{background-image:url('https://images.unsplash.com/photo-1504384308090-c894fdcc538d');}
</style>
</head>

<body>

<!-- HOME -->
<div id="home" class="section active">
<div class="overlay text-center">
<h1 style="font-size:2.8rem;font-weight:bold;">Interactive Website Development</h1>
<h4>Cognifyz Technologies Internship Project</h4>

<p style="margin-top:20px;">
Hello..👋 Welcome..........!!!!!</p>
<p>
This project explains front-end development concepts in a simple way.
Each section includes explanation, examples, and real-world understanding.
</p>

<button class="btn btn-light mt-3" onclick="nextSection()">Start Learning</button>
</div>
</div>

<!-- TASK 1 -->
<div id="task1" class="section"><div class="overlay">
<h2>Task 1: HTML Structure</h2>
<p>
In this task, I learned how to create a basic webpage using HTML. HTML is the starting point of any website. 
It helps us to add content like headings, paragraphs, images, and links.
</p>

<p>
At first, I understood that every webpage needs a proper structure using html, head, and body tags. 
The head section contains the title, and the body section shows everything on the screen.
</p>

<p><b>Example:</b></p>
<pre>
&lt;h1&gt;Welcome&lt;/h1&gt;
&lt;p&gt;This is my first webpage&lt;/p&gt;
</pre>

<p>
This task helped me understand how a simple webpage is built from scratch.
</p>
<p><b>Do:</b> Use proper tags</p>
<p><b>Don't:</b> Skip closing tags</p>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Next</button></div>
</div></div>

<!-- TASK 2 -->
<div id="task2" class="section"><div class="overlay">
<h2>Task 2: CSS Styling</h2>
<p>
In this task, I learned how to make a webpage look better using CSS. CSS is used to add colors, spacing, fonts, and layout.
</p>

<p>
Before using CSS, the webpage looked plain. After applying styles, it became more attractive and readable.
</p>

<p><b>Example:</b></p>
<pre>
p {
  color: blue;
}
</pre>

<p>
This task helped me understand how design plays an important role in websites.
</p>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Next</button></div>
</div></div>

<!-- TASK 3 -->
<div id="task3" class="section"><div class="overlay">
<h2>Task 3: Responsive Design</h2>
<p>
In this task, I learned how to make a website look good on different devices like mobile phones, tablets, and desktops.
</p>

<p>
I understood that the same website should adjust itself based on the screen size so that users can easily read and use it.
</p>

<p><b>Example:</b></p>
<p>
When we open a website on a laptop, we may see content arranged side by side. 
But when we open the same website on a mobile phone, the content automatically shifts and appears one below the other. 
This makes it easier to read without zooming or scrolling sideways.
</p>

<p>
For example, an online shopping website shows multiple products in a row on a desktop, 
but on a mobile phone, it shows one product per row so that it looks clear and easy to use.
</p>

<p>
This task helped me understand how modern websites provide a better user experience on all devices.
</p>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Next</button></div>
</div></div>

<!-- TASK 4 -->
<div id="task4" class="section"><div class="overlay" id="task4Box">
<h2>Task 4: JavaScript Interaction</h2>
<p>
In this task, I learned how to add interactivity to a webpage using JavaScript.
</p>

<p>
Instead of just showing content, we can make the website respond to user actions like clicking a button.
</p>

<p><b>Example:</b></p>
<pre>
function changeColor() {
  document.body.style.background = "yellow";
}
</pre>

<p>
This made me understand how websites become interactive and dynamic.
</p>
<p>Click the button to change color.</p>
<button class="btn btn-success" onclick="changeColor()">Change Color</button>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Next</button></div>
</div></div>

<!-- TASK 5 -->
<div id="task5" class="section"><div class="overlay">
<h2>Task 5: API Integration</h2>
<p>API allows fetching data from server dynamically.</p>
<p>
In this task, I learned how to connect my website with external data using an API. 
API stands for Application Programming Interface. It allows different applications to communicate with each other.
Instead of writing all data manually, we can request data from a server and display it dynamically.
</p>

<p>
For example, when we open apps like Instagram, YouTube, or weather apps, the data we see is not stored in our phone. 
It comes from servers using APIs. The same concept is used in this task.
</p>

<p>
In my project, I used a sample API. When I click the "Load Data" button, JavaScript sends a request to the API. 
The server responds with data, and then I display that data on the webpage.
</p>

<p><b>How it works step by step:</b></p>
<ul>
<li>User clicks button</li>
<li>JavaScript sends request using fetch()</li>
<li>Server sends data in JSON format</li>
<li>JavaScript reads and displays it</li>
</ul>

<p><b>Example Code:</b></p>
<pre>
fetch("API_URL")
.then(response => response.json())
.then(data => console.log(data));
</pre>

<p>
<b>Advantages:</b>
- Saves time by reusing data  
- Makes website dynamic  
- Used in real-world applications  
</p>

<p>
<b>Do’s:</b>
- Handle errors properly  
- Keep API calls efficient  
</p>

<p>
<b>Don’ts:</b>
- Don’t overload with too many requests  
- Don’t expose sensitive data  
</p>

<p>
This task helped me understand how real websites fetch and display live data.
</p>
<button class="btn btn-info" onclick="loadAPI()">Load Data</button>
<ul id="postList"></ul>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Next</button></div>
</div></div>

<!-- TASK 6 -->
<div id="task6" class="section"><div class="overlay">
<h2>Task 6: Form Validation</h2>
<p>
In this task, I learned how to check whether the user enters correct information in a form.
</p>

<p>
For example, if the user enters an invalid email, the system shows an error message.
</p>

<p><b>Example:</b></p>
<pre>
if(email == "") {
  alert("Enter email");
}
</pre>

<p>
This task helped me understand how websites prevent incorrect data.
</p>
<input id="email" class="form-control" placeholder="Enter email">
<div id="errorMsg"></div>
<button class="btn btn-primary" onclick="validateForm()">Submit</button>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Next</button></div>
</div></div>

<!-- TASK 7 -->
<div id="task7" class="section"><div class="overlay">

<h2>Task 7: Bootstrap Framework</h2>

<p>
In this task, I learned about Bootstrap, which is a front-end framework used to design responsive and attractive websites quickly. 
Instead of writing large amounts of CSS from scratch, Bootstrap provides ready-made classes.
</p>

<p>
Bootstrap includes components like buttons, alerts, cards, navigation bars, and grids. 
We can simply use class names like "btn btn-primary" and it automatically styles the element.
</p>

<p>
For example, instead of writing CSS for a button, we just write:
</p>

<pre>
&lt;button class="btn btn-primary"&gt;Click Me&lt;/button&gt;
</pre>

<p>
<b>How it works:</b> Bootstrap uses predefined CSS styles. When we apply class names, those styles are applied instantly.
</p>

<p>
Bootstrap also supports responsive design using its grid system. This helps the website adjust automatically on mobile, tablet, and desktop screens.
</p>

<p><b>Advantages:</b></p>
<ul>
<li>Saves development time</li>
<li>Provides consistent design</li>
<li>Mobile-friendly</li>
</ul></p>
<div class="alert alert-success">Bootstrap Alert</div>
<button class="btn btn-primary">Button</button>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Next</button></div>
</div></div>

<!-- TASK 8 -->
<div id="task8" class="section"><div class="overlay">
<h2>Task 8: Sass</h2>
<p>Sass improves CSS organization.</p>
<p>
In this task, I learned about Sass, which is an advanced way of writing CSS. 
It helps in organizing styles better and makes the code easier to manage.
</p>

<p>
While working on websites, I noticed that sometimes we repeat the same styles again and again. 
Sass helps to avoid that by using features like variables and better structure.
</p>

<p>
It makes the code cleaner and also saves time when working on bigger projects.
</p>

<p><b>Example:</b></p>
<p>
While designing a webpage, I used the same color in multiple places like buttons, headings, and text. 
Instead of writing the same color every time, Sass allows me to store it in one variable. 
If I change the color once, it updates everywhere automatically.
</p>

<p>
This makes the work easier and reduces mistakes.
</p>

<p>
This task helped me understand how developers manage large CSS files in real-world projects.
</p>
<div class="nav-btns"><button onclick="prevSection()">Back</button><button onclick="nextSection()">Finish</button></div>
</div></div>

<!-- FINAL -->
<div id="final" class="section"><div class="overlay text-center">
<h2>Project Completed </h2>
<p><b>Project:</b> Interactive Website Development</p>
<p><b>Completed by:</b> Mounika</p>
<p><b>Email:</b> mounika7.ai@gmail.com</p>
<p>
This project was a great learning experience for me. 
I started with basic HTML and gradually moved towards styling, responsiveness, and interactivity.
</p>

<p>
There were a few challenges while working on JavaScript and API integration, 
but solving them helped me understand concepts more clearly.
</p>

<p>
One thing I really enjoyed was seeing my project improve step by step as I added new features.
</p>

<p>
Overall, this internship helped me build a strong foundation in front-end development, 
and I am excited to continue learning and working on more real-world projects.
</p>

<p>
Thank you for reviewing my work!
</p>
</div></div>

<script>
let current=0;
const sections=document.querySelectorAll(".section");

function nextSection(){
sections[current].classList.remove("active");
current++;
sections[current].classList.add("active");
}

function prevSection(){
sections[current].classList.remove("active");
current--;
sections[current].classList.add("active");
}

let colors=["#ffcccb","#add8e6","#90ee90"];
let i=0;
function changeColor(){
document.getElementById("task4Box").style.background=colors[i];
i=(i+1)%colors.length;
}

function loadAPI(){
fetch("https://jsonplaceholder.typicode.com/posts?_limit=3")
.then(res=>res.json())
.then(data=>{
let list=document.getElementById("postList");
list.innerHTML="";
data.forEach((item,index)=>{
let li=document.createElement("li");
li.innerText="Post "+(index+1)+": Sample API data";
list.appendChild(li);
});
});
}

function validateForm(){
let email=document.getElementById("email").value;
let msg=document.getElementById("errorMsg");
let regex=/^[^\s@]+@[^\s@]+\.[^\s@]+$/;

if(!regex.test(email)){
msg.innerText="Invalid Email";
msg.style.color="red";
}else{
msg.innerText="Success!";
msg.style.color="green";
}
}
</script>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
