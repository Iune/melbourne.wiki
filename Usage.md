# Usage

## Input File Format

*Melbourne* processes Excel spreadsheets that are structured in a specific format, which we will discuss below.

The first row in the file is known as the *header row*, and contains the column labels for each column in the file. This row is required in the input file format for *Melbourne*.

**Note**: All of the following six columns are required.

* The first column is used to show the draw/placing of the entries. While you do not need to actually fill out this column (i.e. you can leave the values blank) since Melbourne doesn’t actually read the data in this column, I often include it to make it easier to see the entry rankings.
* The second column is used to put information about who the entry comes from. Usually, this is the user who sent the entry, or the country who sent the entry (if you are generating scoreboards for a contest with countries instead of users).
* The third column is used to put information about the flag you wish to use for the entry. If you don’t want to use flags for the scoreboards, you can leave this column blank, but it still must be present.
  * To use flags of countries of the world, you want to put the string: `World/XX.png` where `XX` is replaced with the country’s two letter ISO code in lowercase. For example, `World/ee.png` for Estonia.
    - To see the list of available flags, as well as how to add custom flags for use in the scoreboards, see Customization.
* The fourth column is used to put information about the entry artist.
* The fifth column is used to put information about the entry song title.
* The sixth column is used as another “helper” column which is not actually read by Melbourne. This column is used to store the total number of points the entry received, and like the first column can be left blank.
* After the six required columns come the various voter columns. Here, we put the name of the voter in the first row (the header row), and the points the voter gave to each of the entries in the appropriate row for the entry.
  - When filling out the voter columns, if you wish to disqualify an entry (ex: if a voter failed to vote), simply put `DQ` in the row for that entry.

### Example File
Below, you can see a screenshot of the spreadsheet I used to generate scoreboards using the Eurovision 1988 results. You can download this spreadsheet [here](https://github.com/Iune/melbourne/raw/master/resources/1988.xlsx).

![Screenshot of an example Excel spreadsheet](https://github.com/iune/melbourne/blob/master/resources/sample_spreadsheet.png)

## Running the Program

![Screenshot of Melbourne](https://github.com/iune/melbourne/blob/master/resources/screenshot.png)

* Select the input file by pressing the “Input File” button or by typing `Ctrl + O` (`⌘ + O` on macOS).
  - If the contents of the input file are updated after it has been selected in *Melbourne*, you will need to refresh the program. To do this, you can either re-select the input file as mentioned above or type `Ctrl + R` (`⌘ + R` on macOS)
* Select the directory to save the generated scoreboards by pressing the “Output Folder” button or by typing `Ctrl + Shift + O` (`⌘ + Shift + O` on macOS).
* Fill out the scoreboards' title in the appropriate input file. Note that “Results” is automatically appended to the input provided here, so you do not need to include it in the title. (Ex: “Eurovision 1988” is displayed in the scoreboards as “Eurovision 1988 Results”.)
* Set the Accent color using the “Accent Color” button. If you wish to go back to the default value, simply press the “Reset” button.
* If you wish to display flags on the scoreboards, toggle “Display Flags”.
  - The program will first check to make sure that all of the flags specified in the input file are present in the `flags/` resource folder. If there are missing flags, they will be displayed in a pop-up message — these missing flags will need to be addressed if you wish to generate scoreboards with flags (non-flag scoreboards can still be generated in the mean time).
By default, there are three set of flags: `ISC`, `World` and `Rect`. To use flags from each of these folders, simply use the format `<folder name>/<flag filename>` in the Excel spreadsheet (ex: `ISC/Kaledonii.png`, `World/ee.png`).
  - `ISC` is the set of flags available for countries in the Internatia and Outernatia Song Contests on escforum.net.
  - `World` is a set of square flags available for real-world countries. Each country's flag is saved with its two letter ISO code in lowercase.
  - `Rect` is a set of rectangular flags available for real-world countries. Similar to `World`, each country's flag is saved with its two letter ISO code in lowercase.
  - For both `World` and `Rect`, the flag for Serbia & Montenegro is available at `rsme.png` — the country's ISO code was “yu” which would otherwise conflict with Yugoslavia.
  - To see which flags are available to use as well as how to add custom flags, see [Customization](https://github.com/Iune/melbourne/wiki/Customization).
* Once the input file, output folder and scoreboard title have been specified, the “Generate” button will become selectable. Press the button when you are ready to generate your scoreboards.
  - The program will now begin to generate scoreboards. If you wish to cancel the process while it is running, press the “Cancel” button.
  - While generation times will vary depending on your computer, but I find that generating roughly 30-40 scoreboards usually takes less than 30 seconds.