
# GSoC 2018 - Progress Report

## Phase 1

## Work completed/ In Progress:

### Features related to HighCharts:
#### HighStock ([PR](https://github.com/SciRuby/daru-view/pull/89) #89)
Implemented the HighStock feature in daru-view. HighStock along with all the core functionalities of HighCharts possess some [additional features](https://www.highcharts.com/docs/chart-concepts/understanding-highstock) like range slider, scrollbar, navigator and scrollbar. For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/HighCharts-features#highstock).
![HighStock](https://32teethglitter.files.wordpress.com/2018/05/highstock.png)

#### HighMap ([PR](https://github.com/SciRuby/daru-view/pull/92) #92)
Implemented the HighMap feature in daru-view. HighMaps are the Highcharts for geo maps. In daru-view, HighMaps have been implemented as a plugin for Highcharts. For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/HighCharts-features#highmap).
![HighMap](https://32teethglitter.files.wordpress.com/2018/05/highmap_india.png)

#### Custom Styling CSS in HighCharts ([PR](https://github.com/SciRuby/daru-view/pull/93) #93)
In custom styling CSS, I have implemented the Styled mode for web frameworks but as there is no method to load CSS files in IRuby notebook, I have kept classic mode for IRuby notebook where some styling can be provided. For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/HighCharts-features#custom-styling-css-in-highcharts).
![CSS styling](https://32teethglitter.files.wordpress.com/2018/05/css0.png)

#### Exporting HighCharts to different formats ([PR](https://github.com/SciRuby/daru-view/pull/94))
Offline exporting is provided in web frameworks while right now online exporting is being provided in IRuby notebook. Four formats are supported (PDF, PNG, JPEG, SVG) to export the HighChart using the code. Need to have some discussion over whether to keep online or offline exporting in IRuby notebook.
For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/Exporting-of-Charts#exporting-of-highcharts).
![Export highchart](https://32teethglitter.files.wordpress.com/2018/06/export_highchart.png)

#### Loading of different HighCharts modules and HighMap data ([commit1](https://github.com/SciRuby/daru-view/pull/92/commits/dc876d00b038d8f9eac4f65c1e7e70cfb43d9ebd), [commit2](https://github.com/SciRuby/daru-view/pull/92/commits/c242a7cb856802a18b7639f486abe5d04674a392)).
Now, if some particular module is needed to draw a HighChart, it can be provided in the `modules` option. [Examples](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/c242a7cb856802a18b7639f486abe5d04674a392/spec/dummy_iruby/Highcharts%20-%20More%20Chart%20Types%20(Using%20modules).ipynb).

### Features related to GoogleCharts
#### ChartWrapper ([PR](https://github.com/SciRuby/daru-view/pull/95) #95)
With ChartWrapper feature, we can now use another option `view` which provides the facility to visualize only some of the columns. Also, it paves the way for ChartEditor to get implemented as ChartEditor only works on ChartWrapper. For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/GoogleCharts-Features#chartwrapper).
![ChartWrapper](https://32teethglitter.files.wordpress.com/2018/06/chartwrapper2.png)

#### Import data from google spreadsheet ([PR](https://github.com/SciRuby/daru-view/pull/88) #88)
Through this feature, a user can create a GoogleChart by providing the link of the spreadsheet and can perform various queries on it. For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/GoogleCharts-Features#importing-data-from-google-spreadsheet).
![spreadsheet](https://32teethglitter.files.wordpress.com/2018/06/import_spreadsheet.png)

### Improving the coverage of daru-view ([PR](https://github.com/SciRuby/daru-view/pull/90) #90, [PR](https://github.com/SciRuby/daru-view/pull/84) #84, [PR](https://github.com/SciRuby/daru-view/pull/82) #82, [PR](https://github.com/SciRuby/daru-view/pull/81) #81, [PR](https://github.com/SciRuby/daru-view/pull/80) #80)
Improved the coverage of googlecharts.rb, highcharts.rb, plot.rb, table.rb and some other files.

### Rails examples of some of the features
* [Rails example](https://github.com/Shekharrajak/demo_daru-view/pull/2) to import data from google spreadsheet in GoogleCharts.
* [Rails example](https://github.com/Shekharrajak/demo_daru-view/pull/3) to demonstrate various examples of HighCharts, HighStock and HighMaps.
* [Rails example](https://github.com/Shekharrajak/demo_daru-view/pull/4) to demonstrate custom CSS in HighCharts.

## Future possibilities in HighCharts (TODOs and challenges faced)
* Implementing some appropriate design pattern to load the modules and map data in HighCharts.
* As HighCharts supports multiple series in a single chart, we can add a feature to visualize multiple Daru::DataFrame and Daru::Vector in a single chart (Need to think how user will provide the data - maybe in the series format or some other).

## Next Plan (Phase 2)
In the next phase (till 10th July), I will put my effort in the implementation of the following tasks:
### GoogleCharts related
* ChartEditor
* Multiple Charts in a single row
* Exporting of GoogleCharts to different formats
* Toolbar (optional)
* Add listeners (optional)
### HighCharts related
* Introducing the third parameter (for user options).
* Transfering js files to assets folder (Refactoring of rake tasks).

## Phase 2

## Work completed/ In Progress:

#### ChartEditor ([PR](https://github.com/SciRuby/daru-view/pull/96) #96):
The [ChartEditor](https://developers.google.com/chart/interactive/docs/reference#charteditor-class) class enables the user to customize the chart through the in-page dialog box. This dialog box provides numerous features to edit the chart at runtime. For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/GoogleCharts-Features#charteditor).
![charteditor](https://32teethglitter.files.wordpress.com/2018/06/ce.png)

##### Difficulties:
In IRuby notebook, the dialog box appears behind the elements of the notebook. I have tried some ways to figure this out ([refer](https://discourse.ruby-data.org/t/gsoc-2108-project-advance-features-in-daru-view-discussion/43/42?u=prakriti)) but the problem still persists.

#### Multiple Charts in a single row ([PR](https://github.com/SciRuby/daru-view/pull/97) #97):
With this feature, a user gets to simultaneously compare its visualization with different chart types and adapters (GoogleCharts, HighCharts and NyaPlot).
For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/Multiple-Charts-using-PlotList).
![Multiple Charts](https://32teethglitter.files.wordpress.com/2018/07/multiple_gc_hc.png)

#### Exporting of GoogleCharts ([PR](https://github.com/SciRuby/daru-view/pull/98) #98):
GoogleCharts official JS does not provide any way to export the chart. However, we can have access to a PNG image of a chart (only corecharts and geocharts) using the getImageURI() method. By creating a dummy element, I have managed to export the chart in PNG format, however, it is difficult for other formats. I tried other formats (jpg and pdf) in this [PR](https://github.com/SciRuby/daru-view/pull/101) but they do not work in IRuby notebook (see this [blog](https://32teethglitter.wordpress.com/2018/06/24/gsoc-2018-coding-week-5-6/)).
![export](https://32teethglitter.files.wordpress.com/2018/06/download.png)

#### Handling Events in Google Charts ([PR](https://github.com/SciRuby/daru-view/pull/100) #100):
This feature provides a user with the facility to write their own javascript code in Google Charts in the form of events and listeners. This improves the interaction of the user with the visualization.
For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/GoogleCharts-Features#handling-events).
![Handling Events](https://32teethglitter.files.wordpress.com/2018/07/handling_events.png)

#### Move JS files to assets folder ([PR](https://github.com/SciRuby/daru-view/pull/102) #102, [PR](https://github.com/Shekharrajak/daru-data_tables/pull/18) #18 in daru-data_tables):
Refactored rake tasks to move dependent js and CSS files to the assets folder.

#### Add `access_row_tuples_by_indexs` in daru ([PR](https://github.com/SciRuby/daru/pull/463) #463 in daru):
Faced with a critical issue in daru-view unexpectedly as Travis was failing. This happened because a public method `access_row_tuples_by_indexs` was removed from the daru repository. This method was used in daru-view, so it needs to be reverted.

## Phase 3

## Work completed/ In Progress:

#### DataTables related ([PR](https://github.com/SciRuby/daru-view/pull/104) #104 in daru-view, [PR](https://github.com/Shekharrajak/daru-data_tables/pull/20) #20 in daru-data_tables):
Visit this [page](https://github.com/SciRuby/daru-view/wiki/DataTables-to-load-large-set-data-in-daru-view-table#api) for the detailed explanation.
Numerous updations have been done in DataTables to carry out the following tasks:

##### Use javascript Array rather than HTML table in DataTables:
Earlier, data was converted in the form of HTML table. This had the limitaion that only ~5000 rows can be added in the DataTable at a time ([refer](https://datatables.net/faqs/#General-initialisation)). Things got better when I shifted to javascript array for the further server-side implementation (as datatable can take Array of Array).

##### Resolved this [issue](https://github.com/Shekharrajak/daru-data_tables/issues/19) in DataTables:
There was an issue the datatables that all the tables were overwritten by the last drawn table. This has been resolved now.

##### Loading a large set of data piece by piece:
I have implemented server-side processing (using ajax option in DataTables) in DataTables for more than 50000 data rows and client-side processing below that. This is done because server-side processing searching is not done properly.

This feature enables the user to load millions of rows in the table.
![dt1](https://user-images.githubusercontent.com/19255749/43045196-9620cb84-8dd1-11e8-8455-0eee1104f232.png)
![dt2](https://user-images.githubusercontent.com/19255749/43045197-9aff7cc2-8dd1-11e8-9536-c1cf2514ea44.png)

##### Updated the API of daru-data_tables:
Lots of updating and refactoring was done to improve the API of daru-data_tables.

##### Added `export_html_file` and `generate_html` methods for datatables:
These methods allow the exporting of HTML code of the DataTable in a file.

##### Added tests and documentation:
Testing and documentation were the need of the hour in daru-data_tables. Along with tests in daru-data_tables, I added specs and documentation for the datatables adapter in daru-view.

##### Added rails examples in daru-data_tables:
To demonstrate the features of this gem, I added some rails examples in the same.

#### Formatters in GoogleCharts ([PR](https://github.com/SciRuby/daru-view/pull/110) #110):
The Google Visualization API provides formatters that can be used to reformat data in a visualization. These formatters change the formatted value of the specified column in all rows. There are six kinds of formatters available right now: Arrow, Bar, Number, Date, Color, and Pattern.
For more details, visit this [page](https://github.com/SciRuby/daru-view/wiki/GoogleCharts-Features#formatters-for-google-datatables).

![formatters](https://32teethglitter.files.wordpress.com/2018/07/for1.png)

#### Added a method to load dependent scripts for multiple adapters ([PR](https://github.com/SciRuby/daru-view/pull/107) #107):
I have added the method `dependent_scripts` to load the dependent script for multiple adapters at once in both IRuby notebook and web frameworks. Have a look at these [examples](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/3fe934451550bfbb4a7fa6accd39f69dc0b11a89/spec/dummy_iruby/Load%20Multiple%20Adapters.ipynb).

#### Rake Task to add new adapter templates ([PR](https://github.com/SciRuby/daru-view/pull/112) #112):
Added a rake task to generate the sample template for the adapter. The template contains all the necessary methods to add an adapter like `init`, `div`, `init_script`, `init_ruby` and `export_html_file` as TODO.

#### Rename Daru::DataTables::DataTable to Daru::View::DataTable ([PR](https://github.com/SciRuby/daru-view/pull/114) #114 in daru-view, [PR](https://github.com/Shekharrajak/daru-data_tables/pull/22) in daru-data_tables):
As daru-data_tables is a plugin gem for daru-view, it needs to be initialized in a different way. Now, it can be instantiated as `Daru::View::DataTable.new(data, options)`.
Add this code in controller:
![dvt1](https://32teethglitter.files.wordpress.com/2018/08/dvt1.png)

to generate this DataTable:
![dvt2](https://32teethglitter.files.wordpress.com/2018/08/dvt2.png)

#### Reduce a bunch of lines due to JS files in source HTML in rails ([PR](https://github.com/SciRuby/daru-view/pull/115) #115 in daru-view, [PR](https://github.com/Shekharrajak/daru-data_tables/pull/23) #23 in daru-data_tables):
This aims to remove a bunch of lines that occur in the head tag in rails. In rails, the one line of code we actually need to write in `daru-view` is for a class called `Engine`, this is going to inherit from `Rails::Engine`, and this is more or less saying that when rails loads this gem, it's going to look for this Engine class, and if it's defined, it's going to treat this gem's directory structure a little bit differently. It's going to work sort of like your rails application, almost as if you had a rails app inside of a rails app. 
To carry this out, dependent JS and CSS files are shifted to vendor/assets/javascripts and vendor/assets/stylesheets respectively, so that, JS can be included in the app/assets/javascripts/application.js file as:

```
//= require highcharts/highcharts                                                           
//= require highcharts/highcharts-more
//= require highcharts/map
//= require jquery-latest.min
//= require jquery.dataTables
```
and CSS files can be included as:
```
 *= require jquery.dataTables
```

Include the below line in the head of the layout file:
```
<%= javascript_include_tag "application" %>
<%= stylesheet_link_tag "application" %>
```

Note: The previous method to use `<%=raw Daru::View.dependent_script(:highcharts) %>` will also work.

##### Difficulties:
Right now this has only been done for rails. Other web frameworks do not provide much flexibility and there are fewer resources available to search. I am trying to reduce lines in Sinatra and nanoc too but still facing many difficulties. Loading JS and CSS files in the app (by keeping these files in the app) can be done, but loading these files from daru-view in the sinatra/nanoc/other frameworks is not an easy task. I have also opened this [issue](https://github.com/sinatra/sinatra/issues/1465) in the sinatra repo.

#### Improved Code Quality ([PR](https://github.com/SciRuby/daru-view/pull/116) #116, [PR](https://github.com/SciRuby/daru-view/pull/76) #76, [PR](https://github.com/SciRuby/daru-view/pull/73) #73, [PR](https://github.com/SciRuby/daru-view/pull/74) #74):
Improved code quality of the project by fixing various rubocop comments in these PRs and also during working in other PRs.

#### Added examples in web frameworks:
##### In [demo_daru-view](https://github.com/Shekharrajak/demo_daru-view/tree/master/demo_rails):
Rails examples:
* Importing data from google spreadsheet in google charts - [#2](https://github.com/Shekharrajak/demo_daru-view/pull/2)
* HighCharts, HighStock, HighMaps examples - [#3](https://github.com/Shekharrajak/demo_daru-view/pull/3)
* Custom CSS in highcharts example - [#4](https://github.com/Shekharrajak/demo_daru-view/pull/4)
* ChartWrapper examples - [#6](https://github.com/Shekharrajak/demo_daru-view/pull/6)
* Multiple Charts using PlotList examples - [#8](https://github.com/Shekharrajak/demo_daru-view/pull/8)
* DataTables examples - [#10](https://github.com/Shekharrajak/demo_daru-view/pull/10)
* ChartEditor examples - [#9](https://github.com/Shekharrajak/demo_daru-view/pull/9)
* Formatters examples - [#11](https://github.com/Shekharrajak/demo_daru-view/pull/11)
* Handling events examples - [#12](https://github.com/Shekharrajak/demo_daru-view/pull/12)

Sinatra Examples:
* Importing data from google spreadsheet in google charts - [#5 commit](https://github.com/Shekharrajak/demo_daru-view/pull/15/commits/dfddd1479a0fdc558b7383826fe3be85005a1c8a)
* HighCharts, HighStock, HighMaps examples - [#14](https://github.com/Shekharrajak/demo_daru-view/pull/14)
* Custom CSS in highcharts examples - [#13](https://github.com/Shekharrajak/demo_daru-view/pull/13)
* ChartWrapper examples - [#5 commit](https://github.com/Shekharrajak/demo_daru-view/pull/15/commits/000d5628d9b5a1b2cca5577e40b457390f730fb5)
* Multiple Charts using PlotList examples - [#5 commit](https://github.com/Shekharrajak/demo_daru-view/pull/15/commits/ea1e25ffcfe146806e5acaa6514071bba49bb007)
* DataTables examples - [#5 commit](https://github.com/Shekharrajak/demo_daru-view/pull/15/commits/cfb50da810294e29cf66c8e3a7b4c0e40493d9ec)
* Handling events examples - [#5 commit](https://github.com/Shekharrajak/demo_daru-view/pull/15/commits/687404cdc90cbf1091514e65512c87cdde976cbf)
* Formatters examples - [#16](https://github.com/Shekharrajak/demo_daru-view/pull/16)
* ChartEditor examples - [#17](https://github.com/Shekharrajak/demo_daru-view/pull/17)

##### In [daru_examples_io_view_rails](https://github.com/Shekharrajak/daru_examples_io_view_rails):
* Added examples for various countries data - [#18](https://github.com/Shekharrajak/daru_examples_io_view_rails/pull/18)