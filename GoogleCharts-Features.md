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

## ChartWrapper

### API
ChartWrapper was introduced to ease the js developers as it required less code and is much more convenient to use. So, how this will benefit daru-view?

* Firstly, we can now use another option `view` which provides the facility to visualize only some of the columns. For example,

I created this table and generated the GoogleChart for it:
![cw1](https://32teethglitter.files.wordpress.com/2018/06/chartwrapper1.png)

Now, to visualize combined charts individually:
![cw2](https://32teethglitter.files.wordpress.com/2018/06/chartwrapper2.png)

What if I want to get the chart for Sales v/s Expenses?
![cw3](https://32teethglitter.files.wordpress.com/2018/06/chartwrapper3.png)

* Secondly, further ChartWrapper paves the way for ChartEditor to implement as ChartEditor only works on ChartWrapper.

To generate charts using ChartWrapper, a user needs to set the `class_chart` option as 'Chartwrapper' in the third parameter (we will be implementing all the user options provided by us in the third parameter, will update the HighCharts also).

### Examples
Check out some more [examples](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/7680fd2dce055e495427c07cbc32b2a3b2aae763/spec/dummy_iruby/Google%20Charts%20|%20Chartwrapper.ipynb) of ChartWrapper.

## Handling Events

### API
This feature provides a user with the facility to write their own javascript code in Google Charts in the form of [events and listeners](https://developers.google.com/chart/interactive/docs/events). This improves the interaction of the user with the visualization.

In this example, `select` listener is being used to create an alert whenever the user navigates on Google Datatable's pages.

![handling event](https://32teethglitter.files.wordpress.com/2018/07/handling_events.png)

#### Usage in daru-view:

A user just needs to add the `listeners` option in the third parameter with the event name (as key) and the js code to execute when that event is fired (as value).

### Examples:
Check out these [examples](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/14ecc6371cd8342b4644ade90040597c45ac413e/spec/dummy_iruby/Google%20Charts%20|%20Event%20Handling.ipynb) to have a better understanding of the feature.

## Formatters for Google DataTables

### API
The Google Visualization API provides [formatters](https://developers.google.com/chart/interactive/docs/reference#formatters) that can be used to reformat data in a visualization. These formatters change the formatted value of the specified column in all rows. There are six kinds of formatters available right now: Arrow, Bar, Number, Date, Color, and Pattern.

API looks something like this:
```
user_options = {
    formatters: {
        formatter1: {
            type: 'Arrow',
            options: {
                  base: 30000
            },
            column: [1, 2]
        },
        formatter2: {
                type: 'Number',
                options: {prefix: '$', negativeParens: true},
                column: 2
        },
        formatter3: {
                type: 'Arrow',
                options: {
                      base: 3000
                },
                column: 2
        }
    }
}
table = Daru::View::Table.new(data, {}, user_options)
```
For example,

![formatters](https://32teethglitter.files.wordpress.com/2018/07/for1.png)

### Examples
To understand the API and its usage, do visit these [examples](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/701115fc0d1cc8da332246afc5d28e7ae1393efe/spec/dummy_iruby/GoogleChart%20%7C%20DataTables-Formatters.ipynb).

### Difficulties:
Out of these six formatters, Arrow and Bar are causing some issues and rest are working fine.
Bar formatter is working correctly in rails but in IRuby notebook it generates weird bars. Arrow formatter is neither generating arrows in nbviewer (working fine in localhost) nor in rails.

## ChartEditor

### API
The [ChartEditor](https://developers.google.com/chart/interactive/docs/reference#charteditor-class) class is used to open an in-page dialog box that enables a user to customize a visualization on the fly.

For example, you have drawn a bar chart and you want to try out some modifications on it. Say, its title is pretty small and you want to see it bigger or you want to try out some new Chart type. Poof!! you can do it all on the same chart. :)
![ce1](https://32teethglitter.files.wordpress.com/2018/06/ce_code.png)
![ce2](https://32teethglitter.files.wordpress.com/2018/06/ce.png)

##### How would I use it in daru-view?

Just need to add `chart_class` as Charteditor and done. You can see the edit button to customize the chart.

##### Difficulties

In IRuby notebook, the dialog box appears behind the elements of the notebook. I have tried some ways to figure this out ([refer](https://discourse.ruby-data.org/t/gsoc-2108-project-advance-features-in-daru-view-discussion/43/42?u=prakriti)) but the problem still persists.