1. What part of the code was most confusing and why?

The most confusing part of the code was the line loader.textContent = frames[index % frames.length];. At first, I struggled to understand why do we use frames[index % frames.length];, instead of а standard "for loop". So I learned that the "for loop" would run through the entire animation so fast that it would be impossible to notice. 
Therefore, by having the modulo operator inside the setInterval(), the code can pick just one item from the list every 500 milliseconds.

2. How does the animation help visualize asynchronous behavior?

The animation helped me see that JavaScript can handle tasks using the setInterval() without stopping the rest of the page. The animation keeps moving on the screen while the code waits for the next 500 milliseconds to pass. 


3. What did you change or improve, and what effect did it have?

I added a feature that changes the background of the page to purple once the application finishes. Initially I just added body.style.backgroundColor = "purple";, but that didn't seem to work. So I added "id="body" to the body tag and that fixed the problem. 





