# then i < br />

an interactive installation and data visualization about stress and burnout. my live heart rate destroys a 3D scan of my body apart in real time. the higher my pulse, the more i come undone ~ glitching, fracturing, breaking down like corrupted data. this is how burnout feels: constantly overwhelmed, barely holding together, betting i'll make it one more time.

## how it works

I wear an Apple Watch that measures my heart rate and sends it to Pulsoid. Pulsoid does two things: it streams my BPM in real time, and it keeps a history I can export later as a .csv. So the project can react to me live and also look back over a longer 
stretch of time.

### live input visualization

You pick a character (a 3D body scan) and the program connects to Pulsoid to read my heart rate as it happens. While my BPM is above 90, the body keeps glitching more and more, going from clean to fully broken in about 4 minutes of a high heart rate. When my heart rate drops back to 90 or below, the glitching stops but doesn't undo itself. The damage stays until it's reset.

### data visualization

#### visually

Each model is 1 hour of my heart rate data, and a session is 12 hours. Every hour has 2 "passes" through the glitch-bending pipeline, one every 30 minutes. At each pass, the program checks my average BPM since the last pass. If it's over 80 BPM, the body glitches a little more (+2.5%). If it's 80 or below, nothing changes for that pass. The glitch never heals during a session, so the damage piles up hour after hour.

At the end of each hour, that hour's average BPM decides which version of my body gets used:

- under 100 BPM → model 1 (normal)
- 100–110 BPM → model 2
- 110+ BPM → model 3

#### computationally

Pulsoid streams the heart rate data and stores it, and I export it as a .csv file. That file is what the data visualization is built on, since it gives me accurate, long-term data. The C++ program replays the .csv and runs through the whole day in a few seconds. It splits the data into hour time slots, averages the BPM for each pass and each hour, and runs the glitch-bending pipeline based on those averages. At the end of every hour it saves the glitched body as a 3D model (.obj) plus a screenshot. It also writes spreadsheets of the hours, the passes and the BPM for every minute. A Python script then copies each hour's model and BPM into the website, where you can click into any hour to see the glitched model and its heart rate graph.

## how i made it / research

I did research on how OBJ files work, since they are one of the most readable 3D file formats. They are written in rows, and each row represents a position on a coordinate system. My first thought was writing it in Java through Processing because of its existing 3D and geometry libraries. But I felt like I lacked control and couldn't re-render in real time at a consistent, fast speed. I was editing the OBJ file every time, which wasn't actually controlling the specific vertices/faces, only the strings in the text file.

This led to me teaching myself C++ and diving deeper into computer graphics and memory management. Re-rendering these large models takes a lot of computation, so being able to compile the program before it runs was helpful. It also gave me so, so much control over how I can distort the vertices and faces without compromising on computation. Using geometry and fragment shaders separates the layers needed to get this much visual detail. I had to learn a lot about matrices, linear algebra and geometry. Constructing these models is basically a lot of math being interpreted by the computer.

Something crucial I learned was the cost of interpreted languages compared to compiled languages. Interpreted languages are more readable for the average person to program in, but the cost is that you lack actual control over memory management. Compared to them, writing code in a compiled language like C++ is much more abstract and harder to understand. Instead of being translated while it runs, it is compiled beforehand. This is why it runs so much faster: it does that work ahead of time.

### why the effort?

I had a vision of how it would look to accurately display how it feels to go through burnout. All my other attempts in Processing didn't fully visualize the destruction I wanted, or give me the control to get there. There was no real way to destroy this model, have it move beautifully, and update consistently in real time. Before, it took at least a minute to re-render the model. What was the point of using my live data if you couldn't see it change in real time? If my main goal was to have my real-time heartbeat control this model, even compromising by having the model update only every 5 seconds wasn't doing justice to my idea. You needed to see the breakdown in real time, to see how these effects are everylasting.


