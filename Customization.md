# Customization

## Viewing Available Flags 

To view the list of available flags to use in *Melbourne*, we can access the `flags/` resource folders to see the list of files.

* On Windows, the set of flags used by *Melbourne* can be found at `C:\Program Files (x86)\Melbourne\flags`.
* On macOS, accessing the `flags/` resource folders is a bit more involved but still easy process. 
  - First, navigate to the `Applications/` folder where *Melbourne* is installed, right-click on the application and select “Show Package Contents”. Now, we can navigate to `Contents/Resources/flags` to view the set of available flags.

By default, there are three set of flags: `ISC`, `World` and `Rect`. To use flags from each of these folders, simply use the format `<folder name>/<flag filename>` in the Excel spreadsheet (ex: `ISC/Kaledonii.png`, `World/ee.png`).
  - `ISC` is the set of flags available for countries in the Internatia Song Contest on escforum.net.
  - `World` is a set of square flags available for real-world countries. Each country's flag is saved with its two letter ISO code in lowercase.
  - `Rect` is a set of rectangular flags available for real-world countries. Similar to `World`, each country's flag is saved with its two letter ISO code in lowercase.
  - For both `World` and `Rect`, the flag for Serbia & Montenegro is available at `rsme.png` — the country's ISO code was “yu” which would otherwise conflict with Yugoslavia.