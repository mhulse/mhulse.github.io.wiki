_Note to ST2 users: [How can I uninstall Sublime Text 2 on Mac OS X 10.8?](http://www.sublimetext.com/forum/viewtopic.php?f=3&t=10390)_

## 1. Install!

Download [from here](http://www.sublimetext.com/3).

## 2. Get package control!

Download instructions [found here](https://sublime.wbond.net/installation).

## 3. Enhance the sidebar!

[Sidebar Enhancements](https://github.com/titoBouzout/SideBarEnhancements/tree/st3)

1. Do: <kbd>Command</kbd> `+` <kbd>Shift</kbd> `+` <kbd>P</kbd>.
2. Type <samp>install</samp> and select "**Package Control: Install Package**".
3. Type <samp>sidebar</samp> and select "**SideBarEnhancements**".

## 4. Get Soda

[Soda](https://github.com/buymeasoda/soda-theme)!

1. Following the same steps from above ...
1. Install the package "**Theme - Soda**".
1. Open your user's settings file (<kbd>Sublime Text</kbd> `>` <kbd>Preferences</kbd> `>` <kbd>Settings - User</kbd>) and add `"theme": "Soda Dark 3.sublime-theme",`.
1. Download and install Soda's [Syntax Highlighting Colour Schemes](https://github.com/buymeasoda/soda-theme#syntax-highlighting-colour-schemes).
1. Restart ST3.

## Settings’ goodness!

Copy/paste/replace the contents of your settings file with:

```json
{
	"always_show_minimap_viewport": true,
	"auto_complete": true,
	"auto_indent": true,
	"auto_match_enabled": true,
	"bold_folder_labels": true,
	"caret_style": "phase",
	"close_windows_when_empty": false,
	"color_scheme": "Packages/User/Monokai Soda.tmTheme",
	"detect_indentation": false,
	"drag_text": true,
	"draw_indent_guides": true,
	"draw_white_space": "all",
	"fade_fold_buttons": true,
	"file_exclude_patterns":
	[
		".DS_Store"
	],
	"find_selected_text": true,
	"fold_buttons": false,
	"folder_exclude_patterns":
	[
	],
	"font_face": "Monaco",
	"font_options":
	[
		"subpixel_antialias",
		"no_round",
		"no_italic"
	],
	"font_size": 14,
	"highlight_line": true,
	"highlight_modified_tabs": true,
	"ignored_packages":
	[
		"Vintage"
	],
	"indent_guide_options":
	[
		"draw_normal",
		"draw_active"
	],
	"indent_to_bracket": true,
	"line_padding_bottom": 1,
	"line_padding_top": 1,
	"match_brackets": true,
	"match_brackets_angle": false,
	"match_brackets_braces": true,
	"match_brackets_content": true,
	"match_brackets_square": true,
	"new_window_settings":
	{
		"hide_open_files": true,
		"show_tabs": true,
		"side_bar_visible": true,
		"status_bar_visible": true
	},
	"open_files_in_new_window": false,
	"preview_on_click": true,
	"remember_open_files": true,
	"remember_open_folders": true,
	"rulers":
	[
		36,
		72,
		76,
		80,
		84,
		88,
		92,
		96,
		100
	],
	"save_on_focus_lost": false,
	"scroll_past_end": true,
	"show_encoding": true,
	"show_full_path": true,
	"show_line_endings": true,
	"smart_indent": true,
	"soda_folder_icons": true,
	"theme": "Soda Dark 3.sublime-theme",
	"tree_animation_enabled": true,
	"trim_automatic_white_space": false,
	"vintage_start_in_command_mode": false,
	"wide_caret": true,
	"word_wrap": false
}
```

## 5. Modify theme!

1. Do <kbd>Sublime Text</kbd> `>` <kbd>Preferences</kbd> `>` <kbd>Browse Packages...</kbd>.
1. Open folder `User/`.
1. Open/edit `Monokai Soda.tmTheme`.
1. Replace the settings `<dict>` with: 
```xml
<key>settings</key>
<dict>
    <key>background</key>
    <string>#222222</string>
    <key>caret</key>
    <string>#F8F8F0</string>
    <key>foreground</key>
    <string>#F8F8F250</string>
    <key>gutterForeground</key>
    <string>#F8F8F275</string>
    <key>invisibles</key>
    <string>#3B3A32</string>
    <key>lineHighlight</key>
    <string>#7FB11B15</string>
    <key>selection</key>
    <string>#444444</string>
    <key>findHighlight</key>
    <string>#FFE792</string>
    <key>findHighlightForeground</key>
    <string>#000000</string>
    <key>selectionBorder</key>
    <string>#1C1C1C</string>
    <key>guide</key>
    <string>#92003B</string>
    <key>activeGuide</key>
    <string>#7FB11B</string>
    <key>stackGuide</key>
    <string>#635F2D</string>
</dict>
```

## Key bindings!

In <kbd>Preferences</kbd> `>` <kbd>Key Bindings - User</kbd>:

```json
[

    { "keys": ["ctrl+s"], "command": "toggle_side_bar" },
    { "keys": ["super+alt+f"], "command": "show_panel", "args": {"panel": "find"} },
    { "keys": ["super+f"], "command": "show_panel", "args": {"panel": "replace"} },
    { "keys": ["super+g"], "command": "find_next" },
    { "keys": ["super+k"], "command": "fold_tag_attributes" },
    { "keys": ["super+m"], "command": "insert_snippet", "args": { "name": "Packages/XML/long-tag.sublime-snippet" } },
    { "keys": ["super+t"], "command": "replace_next" }

]
```

## See also

[ST2: Setup](https://github.com/registerguard/registerguard.github.com/wiki/ST2%3A-Setup)

### Links

* [Official ST3 Docs](http://www.sublimetext.com/docs/3/)
* [Sublime Text Config: The best way to configure sublime text.](http://eduardolopes.github.io/sublime-config/)
* [Setting Up Sublime Text 3 for Full Stack Python Development](https://realpython.com/blog/python/setting-up-sublime-text-3-for-full-stack-python-development/)