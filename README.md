# Bleufear GTK theme

BleuFear is a dark GTK2/GTK3/unity/metacity/xfwm theme with a wild streak of electric blue.  
Original project page: https://github.com/maxfierke/BleuFear

## Install/Usage
-   Copy to `/usr/share/themes/` or `~/.local/share/themes`
-   select it in which ever way you normally do (theme selectro, config file...)

## Suggestions
-   Icon theme: Faenza-Darkest
-   GNOME-shell: [Gnomarch](http://alucryd.deviantart.com/art/Gnome-Shell-GnomArch-245249611)
-   Cinnamon Theme: Minty-Colors
-   To fix text input not rendering dark in Firefox, add this to `~/.mozilla/firefox/$PROFILEDIR/chrome/userContent.css`:

```
input {
-moz-appearance: none !important;
background-color: white;
color: black;
}
textarea {
-moz-appearance: none !important;
background-color: white;
color: black;
}
```

## Links
 * Ubuntu PPA: https://launchpad.net/~m4xm4n/+archive/ubuntu/bleufear
 * ArchLinux AUR package: https://aur.archlinux.org/packages.php?ID=55505


## License
BleuFear is licensed under the GNU GPL version 3.
<http://www.gnu.org/copyleft/gpl.html>

## Authors
* Max Fierke (http://www.maxfierke.com/ - https://github.com/maxfierke/ - https://www.maxfierke.com/projects/)
* Satyajit Sahoo (satya164) - Reponsible for the Evolve theme, of which BleuFear is based on.
* Ivan Kasenkov - Made the metacity, xfwm4, and unity theme that I took from his Adwaita-X-Dark theme.
* Lin Xianyi (@iynaix) - Contributed patches to improve appearence on GNOME 3.8 & GNOME 3.12.

## Xfce 4.20

Updated for Xfce 4.20.x (GTK 3.24, xfwm4 4.20):

-   `gtk-3.0/xfce-4.20.css` (new, imported last from `gtk.css`): GTK 3.24
    widgets plus `xfce4-panel`, tasklist, pager, whisker menu, `xfce4-notifyd`
    and Thunar styling the original GTK 3.6 sheets never had.
-   GTK 2 style properties (`-Gtk*`) and `engine:` removed - GTK 3.24 rejects
    them and logs "not a valid property name".
-   `-gtk-gradient()` in `apps/nemo.css` replaced with `linear-gradient()`.
-   `gtk-4.0/` added for GTK4 applications (`gtk-dark.css` imports `gtk.css`;
    BleuFear is dark-only).
-   `xfwm4/themerc` now carries the full 4.20 key set (`frame_border_top`,
    `title_alignment`, `shadow_opacity`, ...), original values kept.
-   `index.theme` gained `XfwmTheme=BleuFear`.

Pairs well on Manjaro with the `Vertex-Maia` icon theme and
`whiskermenu_manjaro2` as the whisker menu icon (both in Manjaro_By_MM).

Checked statically (import chain, balance, token definitions, no removed
syntax); not rendered on a 4.20 desktop by the author of the change.
