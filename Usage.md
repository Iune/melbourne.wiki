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
Below, you can see a screenshot of the spreadsheet I used to generate scoreboards using the Eurovision 1988 results. You can download this spreadsheet [here](https://github.com/iune/melbourne/blob/pyqt/resources/1988.xlsx).

![Screenshot of an example Excel spreadsheet](https://github.com/iune/melbourne/blob/pyqt/resources/sample_spreadsheet.png)