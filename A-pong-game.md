So, if you are reading this, it means you went through the whole documentation, read and understood everything and you are ready to make our first game. Well, actually it's already done, it's available on our repository: [Pong exemple](https://github.com/AirConsole/airconsole-construct3/tree/master/exemple/AirConsolePong)

But hey, what better way to learn than by exemple?

## Construct3
Yes, we are talking about Construct3 here. If you look for help on Construct2, [try the C2 dedicated page](https://developers.airconsole.com/#!/guides/construct2)

- Open your editor: [Construct3](https://editor.construct.net)
- Add the plugin by going Menu->View->Addon manager
- Start a new project (854 x 480 landscape)
- Create two sprites, name them "LeftPaddle" and "RightPaddle". Place them on the left and right of the screen
- Add the paddle sprites the "Solid" behavior
- Add a sprite, name it "Ball". Place it somewhere in the middle, and slightly turn it by changing its angle.
- Add the ball sprite the "Bullet" behavior. Don't forget to check "Bounce off solids"
- Create a 854x10 sprite, name it "Bump"
- Add the bump sprite the "Solid" behavior
- Place it twice on your layout, once on the very top, once on the very bottom
- Add a text object, name it "Score", set it's default text to "0 - 0" and place it wherever you want.

This is it, the layout is ready. I leave you the coloring, and size. The important part is that the bump sprites goes through the entire layout width!