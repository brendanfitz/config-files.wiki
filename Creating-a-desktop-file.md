I :heart: Rofi. A great trick for adding custom application is to create a `*.desktop` file.

All desktop files are kept in `~/.local/share/applications/` or `usr/share/applications`.

You can any `*.desktop` there to create a new file that will appear in Rofi's `drun` launcher mode.

Here is an example of one I used to create jupyter notebook program.

```ini
[Desktop Entry]
Name=Jupyter Notebook
Type=Application
Icon=/home/brendan/.jupyter/jupyter-icon.svg
Exec=/home/brendan/anaconda3/bin/jupyter notebook %U
Terminal=False
```