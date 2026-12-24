# Lab 4a: Client-side scripting (JavaScript)

**Name:** Raghad Gamal Elkhazin Abdlla  
**Matric number:** AI240261  
**Section:** S3  
**Course:** BIC21203 Web Development

Three small pages written in HTML5 and plain JavaScript, with no external libraries. Each question has its own folder with an `index.html` and a `script.js`. The pages share `style.css`.

## How to run

Download or clone the repository, then open the file for each question in a browser. No server is needed.

| Question | File | What to do |
| --- | --- | --- |
| Q1 Interactive Text Changer | `q1/index.html` | Click **Change Message** |
| Q2 Smart Number Validator | `q2/index.html` | Type a value and click **Check** |
| Q3 Dynamic Number Generator | `q3/index.html` | Click **Generate**, more than once if you like |

## Question 1

`changeMessage()` replaces the paragraph text using `textContent`.

![Original message](screenshots/q1-before.png)

![Message after the click](screenshots/q1-after.png)

## Question 2

`checkInput()` trims the input, rejects empty and non-numeric values, then compares the number with 10.

![Result for 5](screenshots/q2-5.png)

![Result for 10](screenshots/q2-10.png)

![Result for 15](screenshots/q2-15.png)

![Result for abc](screenshots/q2-abc.png)

![Result for an empty input](screenshots/q2-empty.png)

## Question 3

`generateNumbers()` clears the list, then uses a `for` loop to add five `<li>` elements.

![List after three clicks](screenshots/q3-output.png)
