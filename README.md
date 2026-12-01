# Micro Editor Abbott Colorscheme and Prose Settings
Configure Micro Editor for prose writing with a good colorscheme and install aspell for spelling corrections.

## Configure Abbott colorscheme

The `abbott-tc.micro` file is a ported version of the vim Abbott colorscheme, to use it with Micro Editor. Current line color is disabled and to simulate left margin the line number color is the same as the background color.

Copy abbott-tc.micro to:

~/.config/micro/colorschemes/abbott-tc.micro

activate it: `set colorscheme abbott-tc`

make it permanent in ~/.config/micro/settings.json:

## Best settings for prose

```json
{
    "autoindent": false,
    "colorscheme": "abbott-tc",
    "hlsearch": true,
    "rmtrailingws": true,
    "savecursor": true,
    "saveundo": true,
    "scrollmargin": 5,
    "scrollspeed": 1,
    "softwrap": true,
    "statusformatl": "$(filename) $(modified)",
    "statusformatr": "$(line):$(col) | $(percentage)",
    "tabalways": false,
    "tabstospaces": true,
    "truecolor": true,
    "wordwrap": true
}
```

## Spelling with aspell

Linux: `sudo apt install aspell-es`

Mac: `brew install aspell`

Keep a backup somewhere. To correct spelling in another language add the country dictionary, for example `es`

`aspell -l es check file.txt`

*aspell -l check, automatically saves changes back to the original file, creating a .bak backup of the original.*

Once all is corrected type: **x** to quit and save

## Search and navigate

Ctrl+F to open the search bar, type your query, and press Enter to jump to the first match. ⁠ Once the search is confirmed, use Ctrl+N to find the next occurrence and Ctrl+P to find the previous occurrence within the file. ⁠

## Terminal and font family

PT Mono bold is a very comfortable font family to write, see the screenshot. It is already installed on Mac and to install it on Linux, download it from:

https://fontsgeek.com/fonts/pt-mono-bold

And then:

```
mkdir -p ~/.local/share/fonts
cp /path/to/font.ttf ~/.local/share/fonts/
fc-cache -f -v
```

copy font files (.ttf or .otf) to the fonts directory

### Line vertical space

This is very important for eye comfort

* Adjust this in terminal options to 1.4 

![Screenshot](./micro-editor-abbott-colorscheme.jpg)
