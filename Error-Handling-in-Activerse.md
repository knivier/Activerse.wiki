# Activerse Error Handling

## The basics of errors

### Differentiating between error types

Let's first review the different types of errors in Java
1. **Compilation Error**  
   - **When:** During compilation.  
   - **What:** Code doesn't follow syntax rules of the programming language (e.g., missing semicolon, undefined variables). This can also be called *syntax erroring*. 
   - **Fix:** Correct the syntax as indicated by the compiler's error messages.

2. **Runtime Error**  
   - **When:** During program execution.  
   - **What:** Code crashes due to invalid operations (e.g., division by zero, file not found).  
   - **Fix:** Debug and handle exceptions or invalid inputs.

3. **Logic Error**  
   - **When:** Code runs successfully but produces incorrect results.  
   - **What:** Algorithm or logic flaw (e.g., wrong formula, incorrect loop condition).  
   - **Fix:** Analyze and revise the code logic to meet the desired outcome.

### How does Activerse handle errors?

Activerse uses its custom error handling protocol to report what's happening; this is more efficient than the classic Java stack traces because it can help localize errors and prevent the code from crashing on a simple error. This error protocol is known as ACEHS

## ACEHS

### Activerse Concurrent Error Handling System

That's a pretty long name, so I'll say what this does. In short, the ultimate goal of ACEHS is:

1. To catch an identified or unidentified exceptions
2. To report those exceptions **while the session is still active**
3. To allow buildups of the ACEHS implementation

### Denotations

File name extensions:

- 1A - Activerse.java
- 2A - ActiverseImage.java
- 3A - ActiverseMouseInfo.java
- 4A - ActiverseSound.ava
- 5A - Actor.Java
- 6A - CollisionnManager.java
- 7A - GameLoop.Java
- 8A - KeyBoardInfo.java
- 9A - MemoryTracker.Java
- 10A - World.Java
- PROP.IN.OUT.IO - Activerse.properties error

Keywords that may be helpful
- IO - A central breakdown; this is typically a result of multiple errors that are being caught by ACESH that cause an IO error
- IN - An input breakdown
- OUT - An output breakdown
- LN - Error line reporting
- DEV - Contact Dev's; this is not a good error
- CONNTO - A connecting line of code that connects class to class that may cause errors in each

### Example error

Let's take an error (without the provided stack trace) and debug it.

`"5A.OUT-CONNTO-2A.OUT:(LN: paint(Graphics g) - ACEHS Error thrown; image is null. Please check the image path and try again."`

If you're curious where this error comes from, it's in the Actor.java engine class inside the paint() method. Let's assume you aren't taking a look at that anyways.

The most important part is seeing the error message before anything else. We can see that ACEHS is reporting the image has been identified as null (blank, unpresent, etc) and is asking us to check the image path once again. Make sure you take a look at the image paths and make sure everything is up to date; make sure you use reference paths aswell. 

5A.OUT shows the error is coming from the class 5A (Actor), but this error may correlate with the class (CONNTO) 2A (ActiverseImage.java). If you've already debugged via the method above, the next thing is to check these files and debug properly. We can see LN: is pointing to the method (paint()) where the error was reported.

## For Engine Developers
### How can you improve this?

Right now, we don't have a way for you to improve ACEHS. When implementing additions or removals to the Activerse Engine, make sure you update the ACEHS descriptions accordingly. We'd love dedicated systems for ACEHS as right now it's just a protocol. However, not much more is needed.
