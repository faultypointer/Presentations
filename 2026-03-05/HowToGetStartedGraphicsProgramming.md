---
title: How I Would Learn Graphics Programming If I Were To Start Over Now?
author: faultypointer
---

Warning
==
I am a complete beginner just about to start graphics programming.
So the title is a

![image:w:60%](./res/bigfatlie.png)

So most of the things I say in this presentation is for haha funny reactions and not to be taken that seriously.

Having said that, it will not be completely bullshit as well and I do plan on following what I will say as closely as it is appropriate.

<!-- end_slide -->

The Core
==

<!-- font_size: 2 -->
## Handmade Hero
<!-- font_size: 1 -->
> by Casey Muratori

The best way to learn programming.
And I only just learned of this few days ago. I'm so sad right now.

<!-- end_slide -->

Don't Take My Word For It
==

<!-- column_layout: [3, 2] -->

<!-- column: 0 -->
## Ginger Bill
![image](./res/bluebill.png)

## Ryan Fleury
![image](./res/ryan.png)

<!-- column: 1 -->

### Creator of Odin Language
```go
package main
import rl "core:raylib"

main :: proc() {
    rl.InitWindow(1024, 768, "Hellope!")
    rl.SetTargetFPS(60)
    for !rl.WindowShouldClose() {
        rl.BeginDrawing()
        rl.ClearBackground(rl.BLACK)
        rl.EndDrawing()
    }

    rl.CloseWindow()
}
```

### Rad Debugger
![image:w:75%](./res/rad.png)

<!-- end_slide -->

What is Handmade Hero?
==
A game written from scratch.
![image:w:50%](./res/scratch.png)

Its written in C and targeted for windows.

<!-- end_slide -->

Another scratch meme
==
![image](./res/scratch2.png)

<!-- end_slide -->

But, Windows
==
![image](./res/eww.png)

But it does have a stable graphics API.

<!-- end_slide -->

Still! It Is Windows
==
![image](./res/eww2.png)

<!-- end_slide -->

Give It A Chance
==

Maybe it isn't shit as you believe it to be. I mean it has been more than 5 years since you have used windows. Maybe it has improved as opposed to what everyone is saying on the internet. Maybe shoving AI down your throat in every single app does make you operating system better. Who knows? I've not made an OS myself. Who am I to argue? And who am I to deny that making your OS a shitty and glorified browser for your web services that actually makes money for your evil corporation is actually a genious business strategy. Who cares if your customer bought the computer. Does that make them the owner of the said computer. Fuck No! The money they pay is just so they will be able to access the web services that they have to pay monthly for. Who can say that when people are not buying your new Operating System that you filled with useless bloats and the actual useful things that an actual operaring system needs is behind a pay wall and on the cloud so that user don't even own their data, you endind support your previous Operating system forcing users to use the new one isn't some kind of technical innovation that only companies like apple can compete with. The cherry on top is that you make it so that your users who have bought the computer hardware and the operating system can't even use it if they don't make an online account. Perfect!.
The shit operating system like linux only gives you the bare minimum and you have to install the software you like and use. That is soo evil. Windows, the superios os, gives will everything out of the box (well everything shit) so that you have to delete the ones you don't like and most of them can't even be removed so you have to use external tools to remove them.

<!-- end_slide -->

Back To Linux
==
![image](./res/daddy.png)

### Yes, fuck me daddy

<!-- end_slide -->

Graphics on Linux: Wayland
==

![image](./res/wayland.png)

<!-- end_slide -->
So Wayland It Is
==

<!-- font_size: 2 -->
- [Wayland Book Written by creator of wlroots and sway](https://wayland-book.com/)


- [Draw a Wayland Window from scratch in C](https://gaultier.github.io/blog/wayland_from_scratch.html)


- [Wayland Protocol Documentation](https://wayland.freedesktop.org/docs/html/)


<!-- end_slide -->
Is It Wayland or Vulkan?
==
![image](./res/waylandvulkan.png)

700 lines just to render a small window.

<!-- end_slide -->

Slightly Easy Route
==
<!-- column_layout: [1, 1] -->

<!-- column: 0 -->
```c
#include <SDL3/SDL.h>
#include <SDL3/SDL_main.h>
#include <stdio.h>

#define WINDOW_HEIGHT 600
#define WINDOW_WIDTH 600

static inline void log_error(char *msg) {
  SDL_LogError(SDL_LOG_CATEGORY_ERROR, "%s: %s\n", msg, SDL_GetError());
}

int main() {
  SDL_Window *window;
  SDL_Renderer *renderer;

  if (!SDL_Init(SDL_INIT_VIDEO | SDL_INIT_EVENTS)) {
    log_error("Failed to initialize SDL");
    return 1;
  }
}
  if (!SDL_CreateWindowAndRenderer("Handmade Hero", WINDOW_WIDTH, WINDOW_HEIGHT,
                                   SDL_WINDOW_RESIZABLE, &window, &renderer)) {
    log_error("Failed to create window and renderer");
    return 1;
  }

  Uint8 r = 101, g = 222, b = 153, a = 255;

```

<!-- column: 1 -->
```c
  bool running = true;
  while (running) {
    SDL_Event event;
    while (SDL_PollEvent(&event)) {
      switch (event.type) {
      case SDL_EVENT_QUIT: {
        running = false;
      } break;
      case SDL_EVENT_WINDOW_RESIZED: {
        r ^= (g * b) % 255;
        g ^= (b * r) % 255;
        b ^= (g * r) % 255;
        printf("r: %d, g: %d, b: %d\n", r, g, b);
        SDL_SetRenderDrawColor(renderer, r, g, b, a);
      }
      }
    }
    SDL_RenderClear(renderer);
    SDL_RenderPresent(renderer);
  }

  SDL_DestroyWindow(window);

  SDL_Quit();
  return 0;
}
```

<!-- end_slide -->

What After Handmade Hero?
==

There is no after.

![image](./res/handmadeseries.png)

Each video is more than an hour long.

People have said that after 30, 50, 100 videos you can move on to doing something by yourself.

So thats what we will do.

<!-- end_slide -->
So What after the initial videos?
==

Try to make something yourself.

Maybe a Game, a Gui App or whatever.

<!-- end_slide -->

Linear Algebra Series by 3b1b
==
Link: https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab

![image](./res/balls.png)

Lets look at some more 3b1b/math memes. Because why not.

<!-- end_slide -->

3b1b Meme #1
==
![image](./res/3b1bmeme1.png)


<!-- end_slide -->

3b1b Meme #1
==
![image:w:100%](./res/3b1bmeme2.png)


<!-- end_slide -->


A Mathematical Flex
==
3.1415926535897932384626433832795028841971693993751058209749445923078164062862089986280348253421170679821480865132823066470

This is the digits of pi I know of the top of my head.

Thats 121 digits.

121 is an square of 11.

If you subtract 1 from 11 and another 1, you get 9.

Combining these two

<!-- end_slide -->

One Of The Darkest Days In American History
==

![image](./res/911.png)


<!-- end_slide -->

3D Math Primer Book
==
Link: https://gamemath.com/book/intro.html

![image](./res/3dmath.png)


<!-- end_slide -->

The Demons
==

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->
![image:w:100%](./res/opengl.png)

<!-- column: 1 -->
![image:w:100%](./res/vulkan.png)

<!-- end_slide -->
Thank You
==

