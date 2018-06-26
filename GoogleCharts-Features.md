## Importing Data from Google Spreadsheet

### API
With this feature, a user can visualize its data present in Google spreadsheet. To use this feature just provide the link of the spreadsheet (in a specified format, see [documentation](https://developers.google.com/chart/interactive/docs/spreadsheets)) as data.
The best part is, you get to query the data according to your need. :)

For example:
![Data from spreadsheet](https://32teethglitter.files.wordpress.com/2018/06/import_spreadsheet.png)

### Examples
Check out some more [examples](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/d65555510d7de87a19b93b5ca7fc078280140288/spec/dummy_iruby/Google%20Chart%20|%20Data%20from%20google%20spreadsheet.ipynb) to understand the working of this feature.

### TODOs
* Right now, `plot.table` contains an empty table as DataTable is extracted through javascript when the URL is provided. To extract the table content, we can use the URL of the google spreadsheet (which provides the JSON content) provided by the user and store this content in the DataFrame. (Refer this [comment](https://github.com/SciRuby/daru-view/pull/88#discussion_r195051464))