## Notes of things we want to ask Paul Pospisil ##

- What will our hardware limitaitons be?
    - We have a current plan to "chunk" our world, is this neccessary? What can we get away with in terms of making development process simpler.
- Can we directly just render everything to the screen?
- File streaming for Parker
- Bus restrictions: will have enough clock cycles to keep the frame rate smooth? (more than 20 fps)
- Drivers / OS memory- does it eat up our available memory? Will we get a full 1mb?
- Design pattern for asynchronous keyboard input


## Outcomes ##

- Can't read from the file system, TOS is gone
- Careful on the calculations that are being done
- Don't sink
- 4 MB of memory
- I think we want to do a priority queue, but we have the game crash if we can't hit the target framerate? Maybe?
- Definitely want to abstract things like physics / drawing, decoupling is super important
