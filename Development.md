# Start

So you want to contribute code to this project?

Welcome to CharmBar!

This wiki page will lead you through basics of the project structure, from assets, to code.

Assuming you know how to use Git, Git services like GitHub, C#, what are you doing.

Assuming you are in the source code root.

Assuming you have a proper develop environment setup. Just Visual Studio 2022 with .NET workload, it isn't hard.

# Assets

Located in src/CharmsBar/Assets.

Project icon is execluded.

The first thing to talk about is image sizes.

"Assets" here are the bar+clock icons: Search, Share, Start, Settings, Devices, Networking, Battery.

I have not checked all icons from Windows 8 system, but they do have different sizes:

* 48x48;

* 67x67;

* 86x86.

Each image if have a different size will have that size suffix. For example: Devices48.png for 48x48 Devices icon.

Now let's talk about how icons are sorted by their meaning & state.

## States

> Note: Only applies for icons in the Charm Bar.

2 states: hint and non-hint. Hint is when you place the mouse on right corners of the screen, with the bar hint enabled for corner(s). Non-hint is when you move the mouse out of the corner, but not outside the bar's width.

No on-tap icon for now. But I may not implement it in the future.

Hint icons have a gray border, while non-hint do not.

Located in `\Hint`.

## Meaning

What the icon presents, period.

;)

For CharmBar these are placed together in `\Hint` and `\Non-hint`, else placed in `\Clock`.

# Code structure

TODO.