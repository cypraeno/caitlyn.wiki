Welcome to the Caitlyn Renderer wiki reference!

### Latest Update
Update after the first book finishing!
- Added a timer that counts how long the render goes, since now our renders are hitting noticeable times.
- Finished Book One, up to and including the big scene from Chapter 12

Short-term goals, deviating from the Shirley books:
- Using SDL we can have a GUI window, and instead of outputting data to a ppm we can just create the `image_data` variable and outputting each RGB pixel to that. The image_data variable is like a giant array, and then you pipe that to the layer. 
Write another for loop around the current for loops in `main.cc` that slowly increments the `samples_per_pixel` or the `depth`, and updates the image in it with the new one.
This way, we can actually see it become more and more accurate in real-time!!
