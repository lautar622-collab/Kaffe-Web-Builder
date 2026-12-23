# Kaffe

**The people's web builder.**

Kaffe is a markup and styling language designed to make web building extremely readable, useful, and efficient.

It uses simple commands like `t` to create a title, `i` to display an image, and many more.


Kaffe has two main parts: **markup** and **styling**.

### 1. Markup syntax

Markup is the skeleton or structure of your website.

| Command | Description | Example |
|---|---|---|
| Text | Adding no command creates a paragraph. | `Hello world!` |
| `t` | Makes a title: a bigger, bold piece of text. | `t My title` |
| `i` | Displays an image. | `i image.png` |
| `b` | Makes a button. Currently, it has no functionality by itself because Kaffe doesn't have scripting. You can modify the generated HTML and add JavaScript if you know a thing or two about JS. | `b Click me` |
| `l` | Creates a link to another website, page, or file. It can also download files. | `l google.com Google` |
| `v` | Displays a video with playback controls. | `v video.mp4` |
| `a` | Displays audio with playback controls. | `a song.mp3` |
| `d` | Creates a division (`div`). Use `d start` to begin one and `d end` to close it. | `d start` |

#### Classes

Classes let you identify individual elements and customize their appearance.

To assign a class, add a space, an asterisk (`*`), and the class name.

Example:

```kaffe
Hello world! *Hello
```

You can learn how to style classes in the Styling Syntax

### 2. Styling syntax

Styling gives your website its appearance.

| Command | Description |
|---|---|
| `text color: [color]` | Changes the text color. |
| `background color: [color]` | Changes the background color. |
| `font: [font]` | Changes the font. |
| `text size: [number]` | Changes the text size. |
| `title text color: [color]` | Changes title text color. |
| `title font: [font]` | Changes the title font. |
| `title text size: [number]` | Changes title text size. |
| `x position: [number]` | Changes an object's horizontal position. |
| `y position: [number]` | Changes an object's vertical position. |
| `x size: [number]` | Changes an object's width. |
| `y size: [number]` | Changes an object's height. |

#### Styling classes

To modify a class, use:

```kaffe
class: [class name] - [styling] - [more styling] - [more styling] - ...
```

For example:

```kaffe
class: Hello - text color: white
```

This changes the text color of elements assigned to the `Hello` class.

### 3. Special commands

Some commands can be used in the middle of a line.

#### Bold

Wrap text with two asterisks:

```kaffe
**bold text**
```

#### Italic

Wrap text with two slashes:

```kaffe
//italic text//
```

#### Underline

Wrap text with two underscores:

```kaffe
__underlined text__
```

#### Strikethrough

Wrap text with two dashes:

```kaffe
--strikethrough text--
```

#### Escaping

To write a literal character or command that Kaffe normally interprets as special, use a hash (`#`) before it.

For example, `##` lets you write a literal `#`.

This also works with special characters and commands such as `t`, `i`, `l`, and the rich-text delimiters.

#### Midline objects

Midline objects let you insert elements such as links and images in the middle of a paragraph or title.

Wrap the object in curly brackets:

```kaffe
Visit Google: {l google.com here}
```

You can also assign a class by adding a space, an asterisk, and the class name:

```kaffe
{i KaffeLogo.png *Logo}
```
