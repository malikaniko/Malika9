<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Malika | Student & Learner</title>
  <style>
    /* Reset & base */
    * {
      margin:0; padding:0; box-sizing:border-box;
      font-family: 'Poppins', sans-serif;
    }
    body {
      background: #f5f7fa;
      color: #333;
      line-height: 1.6;
    }
    a {
      text-decoration: none;
      color: inherit;
    }
    header {
      background: #4b6cb7;
      background: linear-gradient(to right, #4b6cb7, #182848);
      color: white;
      text-align: center;
      padding: 100px 20px;
    }
    header h1 {
      font-size: 3em;
      margin-bottom: 10px;
    }
    header p {
      font-size: 1.2em;
      opacity: 0.9;
    }
    nav {
      display: flex;
      justify-content: center;
      background: white;
      padding: 20px 0;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      position: sticky;
      top:0;
      z-index:100;
    }
    nav a {
      margin: 0 15px;
      font-weight:500;
      color: #333;
      transition: color 0.3s;
    }
    nav a:hover {
      color: #4b6cb7;
    }
    section {
      max-width: 900px;
      margin: auto;
      padding: 60px 20px;
    }
    .about {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 30px;
    }
    .about img {
      width: 250px;
      height: 250px;
      object-fit: cover;
      border-radius: 10px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    }
    .about-text {
      flex:1;
    }
    .about-text h2 {
      font-size:2em;
      color:#182848;
      margin-bottom:15px;
    }
    .about-text p {
      margin-bottom:15px;
      font-size:1.1em;
    }
    .skills {
      background: #fff;
      padding: 40px;
      border-radius: 12px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.05);
    }
    .skills h2 {
      font-size:2em;
      color:#182848;
      margin-bottom:20px;
      text-align:center;
    }
    .skills-list {
      display:flex;
      flex-wrap:wrap;
      gap:15px;
      justify-content:center;
    }
    .skills-list span {
      background: #e8ecf4;
      padding:10px 20px;
      border-radius:20px;
      font-size:0.95em;
    }
    .ai-widget {
      position: fixed;
      bottom: 20px;
      right: 20px;
      width: 300px;
      background: white;
      border-radius:12px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.15);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      font-size:0.9em;
    }
    .ai-header {
      background: #4b6cb7;
      color: white;
      padding:10px;
      text-align:center;
    }
    .ai-messages {
      flex:1;
      padding:10px;
      overflow-y:auto;
      height:200px;
      background:#f9faff;
    }
    .ai-input {
      border-top:1px solid #ddd;
      padding:10px;
    }
    .ai-input input {
      width:100%;
      padding:8px;
      border:1px solid #ccc;
      border-radius:8px;
      outline:none;
    }
    @media(max-width:768px) {
      .about { flex-direction:column; text-align:center; }
      .about img { margin: auto; }
      .ai-widget { width:90%; right:5%; bottom:10px; }
    }
  </style>
</head>
<body>

<header id="home">
  <h1>Hi, I'm Malika 🌸</h1>
  <p>A high school student from Kyrgyzstan, now living in Astana. I love learning, exploring, and creating.</p>
</header>

<nav>
  <a href="#about">About</a>
  <a href="#skills">Skills</a>
  <a href="#contact">Contact</a>
</nav>

<section id="about" class="about">
  <img src="https://via.placeholder.com/250" alt="Malika photo">
  <div class="about-text">
    <h2>About Me</h2>
    <p>I'm Malika, originally from Kyrgyzstan and currently studying in high school in Astana. I’m passionate about exploring new ideas, learning languages, and using creativity to express myself.</p>
    <p>I love art, technology, reading, and dreaming of making a positive difference in the world. I believe every day is a chance to learn something new and become a little braver.</p>
  </div>
</section>

<section id="skills" class="skills">
  <h2>My Skills & Interests</h2>
  <div class="skills-list">
    <span>Drawing & Painting</span>
    <span>Photography</span>
    <span>Learning Languages</span>
    <span>Writing & Reading</span>
    <span>Basic Programming</span>
    <span>Curiosity & Exploration</span>
  </div>
</section>

<section id="contact">
  <h2 style="text-align:center;">Contact Me</h2>
  <p style="text-align:center;">Have a question or just want to say hi? Reach out!</p>
  <p style="text-align:center;">Email: <a href="mailto:malika@example.com">malika@example.com</a></p>
</section>

<!-- AI Widget -->
<div class="ai-widget">
  <div class="ai-header">AI Friend 🤖</div>
  <div class="ai-messages" id="aiMessages">
    <p><b>AI:</b> Hello! I’m Malika’s AI friend. Ask me anything or just chat!</p>
  </div>
  <div class="ai-input">
    <input type="text" id="aiInput" placeholder="Type a message…" />
  </div>
</div>

<script>
  const aiInput = document.getElementById('aiInput');
  const aiMessages = document.getElementById('aiMessages');

  aiInput.addEventListener('keypress', function(e) {
    if (e.key === 'Enter' && aiInput.value.trim() !== '') {
      const userMsg = aiInput.value.trim();
      aiMessages.innerHTML += `<p><b>You:</b> ${userMsg}</p>`;
      aiInput.value = '';

      let response = "Cool! Tell me more.";
      const msgLower = userMsg.toLowerCase();
      if (msgLower.includes('hello') || msgLower.includes('hi')) {
        response = "Hello there! How’s your day going?";
      } else if (msgLower.includes('malika')) {
        response = "Malika is awesome! Happy to talk about her interests.";
      } else if (msgLower.includes('kyrgyzstan')) {
        response = "Kyrgyzstan is a beautiful country with amazing mountains!";
      } else if (msgLower.includes('astana')) {
        response = "Astana is a lively city — must be fun living there!";
      } else if (msgLower.includes('school') || msgLower.includes('study')) {
        response = "Studying is a journey — keep going and enjoy every step!";
      }

      aiMessages.innerHTML += `<p><b>AI:</b> ${response}</p>`;
      aiMessages.scrollTop = aiMessages.scrollHeight;
    }
  });
</script>

</body>
</html>
