<html><!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
           <h1>Welcome to Our Website</h1>

        
        <p>
             <a href="#About">go to about</a>
            <a href="#services">Go to Services</a> |
            <a href="#courses">Go to Courses</a>
        </p>

         <section>
        <form>
             Name:<input required type="text"><br>
            Date and Time:<input type="datetime-local"><br>
            Phone Number:<input required type="number"><br>
            Password:<input required type="password"><br>
            <input required type="radio" name="age">Under 18<br>
            <input required type="radio" name="age">18+<br>
            <input required type="radio" name="Gender">Male<br>
            <input required type="radio" name="Gender">Female<br>
            <p>Select Sports your intrested in</p>
            <input type="checkbox" name="sport">Football<br>
            <input type="checkbox" name="sport">Basketball<br>
            <input type="checkbox" name="sport">Volleyball<br>
            <input type="checkbox" name="sport">Table Tennis<br>
            <input type="checkbox" name="sport">Board Games<br>
        </form>
    </section>

     <section>
        <p>Select a Course of study</p>
        <label for="Course">Choose A Course</label>
        <select id="Course" name="Course">
            <option value="Select A Course"></option>
            <option value="Medicine and Surgery">Medicine and Surgery</option>
            <option value="Business Administration">Business Administration</option>
            <option value="Nursing Science">Nursing Science</option>
            <option value="Software Engineering">Software Engineering</option>
            <option value="Political Science">Political Science</option>
            <option value="Computer Science">Computer Science</option>
        </select>
    </section>

        <hr>


        <h2 id="About">About Us</h2>
           <h1 id="Our Members">Our Members</h1>
    <p>Here is a table of our members</p>
        <table border="1">
            <tr>
                 <th>S/N</th>
                 <th>NAMES</th>
                 <th>MATRIC NUMBER</th>
                 <th>GROUP</th>
                 <th>GENDER</th>
            </tr>

            <tr>
                 <td>1</td>
                 <td>Uwatomo Ayomipo David</td>
                 <td>26/1033</td>
                 <td>GROUP E</td>
                 <TD>MALE</TD>
            </tr>

            <tr>
                 <td>2</td>
                 <td>Sholanke Olumide Oladimeji</td>
                 <td>26/2870</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>

            <tr>
                 <td>3</td>
                 <td>Ucheya Brien Uchechukwu</td>
                 <td>26/0701</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>

            <tr>
                 <td>4</td>
                 <td>Oyefeso Darasimi Brainard</td>
                 <td>26/0941</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>

            <tr>
                 <td>5</td>
                 <td>Vitalis Okamma David</td>
                 <td>26/0686</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>

            <tr>
                 <td>6</td>
                 <td>Olufade Oluwatomi Carmelo</td>
                 <td>26/1706</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>

            <tr>
                 <td>7</td>
                 <td>Onugu Ifunanya Ozioma</td>
                 <td>26/0589</td>
                 <td>GROUP E</td>
                 <td>FEMALE</td>
            </tr>

            <tr>
                 <td>8</td>
                 <td>Osita Chidera Francis</td>
                 <td>26/0613</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>

            <tr>
                 <td>9</td>
                 <td>Sangolana Oluwakayode Adedayo</td>
                 <td>26/0108</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>

            <tr>
                 <td>10</td>
                 <td>Onukun Boluwatife Enuice</td>
                 <td>26/0470</td>
                 <td>GROUP E</td>
                 <td>FEMALE</td>
            </tr>

            <tr>
                 <td>11</td>
                 <td>Uwuanyi Celestine Chinemerem</td>
                 <td>26/0091</td>
                 <td>GROUP E</td>
                 <td>MALE</td>
            </tr>
        </table>

        <form>
            <h2>HTML FORMS</h2>
           Name:<input type="text"><br><br>
           Email:<input type="email"><br><br>
           Password:<input type="password"><br><br>
           <input type="date">
        </form>
        <p>
            We are a team of passionate technology lovers, we believe in creativity, innovation, and teamwork
            Our goal is to make technology easier for everyone, we also help people develop useful tech skills and we procide quality digital services and solutions.
            we encourage learning, growth, and creativity. Together we turn ideas into digital reality.
        </p>
        <p><a href="#top">Back to top</a></p>

        <hr>

        <div class="services">
            <h2 id="services">Our Services</h2>
            <ul>
                <li>Mobile App Development</li>
                <li>UI/UX Design</li>
                <li>Database Management</li>
                <li>Software Installation</li>
                <li>Digital marketing</li>
            </ul>
            <p><a href="#top">Back to top</a></p>

        </div>

        <hr>

        <div class="courses">
            <h2 id="courses">Our Courses</h2>
            <ol>
                <li>Git and GitHub</li>
                <li>Responsive Web Design</li>
                <li>Advanced Javescript</li>
                <li>Python Programming</li>
                <li>Python For Beginners</li>
            </ol>
            <p><a href="#top">Back to top</a></p>
            <hr>

             <div>
    <h5 id="Contact">Contact</h5>
    <p>Here is our contact info</p>
    <a href="tel:+2347045506283">Call Us</a>
    <a href="mailto:uwatomo.david@gmail.com">Send Us An Email</a>
    </div>
    <div>
    <h6 id="Feedback">Feedback</h6>
    <p>You can send us your feedback here</p>
    <form action="/feedback" method="post">
        <label for="Visitor-name">Your name:</label><br>
        <input type="text" id="Visitor-name" name="Visitor-name" required><br>
        <label for="visitor-feedback">Feedback:</label><br>
        <textarea id="visitor-feedback" name="visitor-feedback" required></textarea><br>
        <button type="submit">Send feedback</button><br>
    </form>
    </div>
            
    </div> 
    
      <h1> welcome to my Home page </h1>
   <p> This is some paragraph text </p>
   <a inref="about.html"> click me </a>   
<h2>image</h2>
<img src="image.jpg"width="300">




<video controls>
   <source src="video.mp4" type="video/mp4">
</video>

<audio controls>
   <source src="audio.mp3.mp3" type="audio/mp3">
</audio>  

</body>
</html># COS-107-PROJECT
assignment
