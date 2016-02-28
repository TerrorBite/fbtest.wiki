# What is fbtest about?

I decided to play with the Linux framebuffer. Specifically, I wanted to see how far I could get doing 3D rendering, starting from the very basics of writing directly to the screen's framebuffer via memory access. This means:

* No 3D acceleration whatsoever
* No 3D drawing primitives
* Not even any 2D drawing primitives (lines, squares, etc)

So far, my progress has been as follows:

### Access the Linux framebuffer

Note: in order to access `/dev/fb0` from a non-root account, on most distributions the account needs to be a member of the `video` usergroup.

Writing to the framebuffer can be as simple as writing data to /dev/fb0. However, I wanted more efficiency and control than this. Files tend to use stream I/O, where you write a big chunk of contiguous data all at once. But `/dev/fb0` is essentially a file interface to an area of memory (the framebuffer itself), so is there a way that we can just write directly to that memory?

As it turns out, there is. The correct method is to open `/dev/fb0` and then `mmap()` it, giving us a pointer to an address in our virtual memory that the kernel will map directly to the actual framebuffer. This lets us skip all the messy file operations like seeking, and just write straight to the pixels.

In order to `mmap()` the framebuffer, we need to know how big it is. This requires getting metadata about the framebuffer. This is achieved through a pair `ioctl()` calls with the icotls `FBIOGET_VSCREENINFO` for variable info, and `FBIOGET_FSCREENINFO` for fixed info. Variable info represents data that we can change (and then attempt to apply the changes with `FBIOSET_VSCREENINFO`), while fixed info cannot be modified.

This wiki is incomplete.

### Create functionality to set a given pixel to a given color

This required working out the pixel format, and calculating the correct address to write to.

### Create line drawing primitives