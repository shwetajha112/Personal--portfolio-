# Personal--portfolio-
DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Sweta Jha | Personal Portfolio</title>
</head>

<body>

    <!-- Navigation Section -->
    <header>
        <h1>Sweta Jha</h1>

        <nav>
            <a href="#home">Home</a> |
            <a href="#about">About Me</a> |
            <a href="#skills"> Skills</a> |
            <a href="#projects">Projects</a> | 
            <a href="#contact">Contact</a>
        </nav>
    </header>

      <!-- Home Section -->
    <section id="home">

        <h2>Hello, Welcome to My Portfolio!</h2>

        <img src="images.jfif"
             alt="Web Development"
             width="300"
             height="300">
 
        <img src="images.2.jfif"
             alt="Web Development"
             width="300"
             height="300">
             
        <img src="images (1).jfif"
             alt="Web Development"
             width="300"
             height="300">
                     <h3>Aspiring </h3>

        <p>
            Welcome to my personal website.
            Here you can learn about me,
            my skills and my project-card.
        </p>

    </section>

    <hr>

    <!-- About Me Section -->
    <section id="about">

        <h2>About Me</h2>

        <p>
            Hello, I'm Sweta Jha, currently pursuing my
            final year of Bachelor of Science in Information
            Technology (BSc IT) at Patkar-Varde College.

            I am an enthusiastic and dedicated individual
            with a strong interest in technology and web
            development. I enjoy exploring new ideas,
            learning through practical experiences, and
            continuously enhancing my knowledge.

            I aspire to build a successful career in the
            IT industry while growing both professionally
            and personally.
        </p>

    </section>

    <hr>

    <!-- Skills Section -->
    <section id="skills">

        <h2>Technical Skills</h2>

        <ul>
            <li>HTML</li>
            <li>CSS</li>
                   <li>Python</li>
            <li>Object-Oriented Programming (OOP)</li>
            <li>JavaScript</li>
            <li>React.js</li>
            <li>Node.js</li>
            <li>Express.js</li>
            <li>MongoDB</li>
            <li>MySQL</li>
        </ul>

        <h2>Additional Skills</h2>

        <ul>
            <li>Teamwork</li>
            <li>Communication</li>
            <li>Problem Solving</li>
            <li>Time Management</li>
        </ul>

    </section>

    <hr>

    <!-- Projects Section -->
    <section id="projects">

    <h2>My Projects</h2>

    <div class="project-card">
        <h3>1. Personal Portfolio Website</h3>
        <p>Created a personal website to showcase
        my education, skills and contact details.</p>
    </div>

    <div class="project-card">
        <h3>2. Daily Activity Planner</h3>
        <p>A website to manage daily tasks,
        add activities and track completed work.</p>
    </div>

    <div class="project-card">
        <h3>3. Academic Performance Tracker</h3>
        <p>A simple application to calculate
        total marks and percentage.</p>
    </div>

</section>

   <!-- Contact Section -->
    <section id="contact">

        <h2>Contact Me</h2>

        <p>
            Feel free to contact me for projects,
            opportunities or collaborations.
        </p>

        <p>
            <b>Phone:</b>
            <a href="tel:8591164264">8591164264</a>
        </p>

        <p>
            <b>Email:</b>
            <a href="mailto:shwetajha558@gmail.com">
                shwetajha558@gmail.com
            </a>
        </p>

        <!-- Contact Form -->
        <h3>Send Me a Message</h3>

        <form action="mailto:shwetajha558@gmail.com"
              method="post"
              enctype="text/plain">

            <label for="name">Full Name:</label>
            <br>

            <input type="text"
                   id="name"
                   name="Name"
                   placeholder="Enter your name"
                   required>

            <br><br>

            <label for="email">Email Address:</label>
            <br>

            <input type="email"
                   id="email"
                   name="Email"
                   placeholder=" Enter your email id"
                   required>

            <br><br>

            <label for="phone">Phone Number:</label>
            <br>

            <input type="tel"
                   id="phone"
                   name="Phone"
                   placeholder="Enter your phone number">

            <br><br>

            <label for="message">Your Message:</label>
            <br>

            <textarea id="message"
                      name="Message"
                      rows="5"
                      cols="30"
                      placeholder="Write your message"
                      required></textarea>

            <br><br>

            <button type="submit">
                Send Message
            </button>

        </form>

    </section>

    <hr>

    <!-- Footer Section -->
    <footer>

        <p>
            Copyright & copy; 2026 Sweta Jha.
            All Rights Reserved.
        </p>

        <p>
            Thank you for visiting my portfolio!
        </p>

    </footer>

</body>

</html>
            
             
