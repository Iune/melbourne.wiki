# Customization

## Viewing Available Flags 

To view the list of available flags to use in *Melbourne*, we can access the `flags/` resource folder to see the list of files.

* On Windows, the set of flags used by *Melbourne* can be found at `C:\Program Files (x86)\Melbourne\flags`.
* On macOS, accessing the `flags/` resource folder is a bit more involved but still easy process. 
  - First, navigate to the `Applications/` folder where *Melbourne* is installed, right-click on the application and select “Show Package Contents”. Now, we can navigate to `Contents/Resources/flags` to view the set of available flags.

By default, there are three folders of flags: “ISC”, “World”, and “Rect”. To use flags from each of these folders, simply use the format `<folder>/<flag filename>` in the Excel spreadsheet (ex: `ISC/Kaledonii.png` or `World/ee.png`).

* **ISC** is the set of flags available for countries in the Internatia Song Contest on escforum.net.
* **World** is a set of square flags available for real-world countries. Each country's flag is saved with its two letter ISO code in lowercase.
* **Rect** is a set of rectangular flags available for real-world countries. Similar to “World”, each country's flag is saved with its two letter ISO code in lowercase.
* Notes:
  - For both “World” and “Rect”, the flag for Serbia & Montenegro is available at `serbiamontenegro.png` — the country's ISO code was “yu” which would otherwise result in a naming conflict with the flag of Yugoslavia.
  - The flag of Kosovo is available at `xk.png`, following convention set by several international organizations such as the European Commission. Kosovo does not yet have an official ISO code as set by the International Organization for Standardization.

## Adding Custom Flags

To add custom flags, simply add additional flags to the `flags/` resource folder. 
* For example, if you wish to add a set of circular flags, create a `Circular` folder in the `flags` resource folder and add any flags inside that subfolder. To refer to any flag in this new folder, use `Circular/<flag filename>` in the input spreadsheet.

## Customizing Fonts

Currently, there is no way to customize the fonts used by *Melbourne*. Support for changing the fonts used in the program has been added to the backlog of features to add, and should hopefully be available soon.

**Note**: While the `fonts/` folder is present in the resources folder, simply overriding these files with new fonts will not work as the font names are hard-coded in the application code. If these font files are deleted or renamed, the program *will* fail to start, so I highly recommend leaving them alone.