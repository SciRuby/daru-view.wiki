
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
![Export highchart](https://32teethglitter.files.wordpress.com/2018/06/export_highchart.png)

#### Loading of different HighCharts modules and HighMap data ([commit1](https://github.com/SciRuby/daru-view/pull/92/commits/dc876d00b038d8f9eac4f65c1e7e70cfb43d9ebd), [commit2](https://github.com/SciRuby/daru-view/pull/92/commits/c242a7cb856802a18b7639f486abe5d04674a392)).
Now, if some particular module is needed to draw a HighChart, it can be provided in the `modules` option. [Examples](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/c242a7cb856802a18b7639f486abe5d04674a392/spec/dummy_iruby/Highcharts%20-%20More%20Chart%20Types%20(Using%20modules).ipynb).

### Features related to GoogleCharts
#### ChartWrapper ([PR](https://github.com/SciRuby/daru-view/pull/95) #95)
With ChartWrapper feature, we can now use another option `view` which provides the facility to visualize only some of the columns. Also, it paves the way for ChartEditor to get implemented as ChartEditor only works on ChartWrapper.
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
The [ChartEditor](https://developers.google.com/chart/interactive/docs/reference#charteditor-class) class enables the user to customize the chart through the in-page dialog box. This dialog box provides numerous features to edit the chart at runtime.
![charteditor](https://32teethglitter.files.wordpress.com/2018/06/ce.png)

##### Difficulties:
In IRuby notebook, the dialog box appears behind the elements of the notebook. I have tried some ways to figure this out ([refer](https://discourse.ruby-data.org/t/gsoc-2108-project-advance-features-in-daru-view-discussion/43/42?u=prakriti)) but the problem still persists.

#### Multiple Charts in a single row ([PR](https://github.com/SciRuby/daru-view/pull/97) #97):
With this feature, a user gets to simultaneously compare its visualization with different chart types and adapters (GoogleCharts, HighCharts and NyaPlot).
![Multiple Charts](https://32teethglitter.files.wordpress.com/2018/07/multiple_gc_hc.png)

#### Exporting of GoogleCharts ([PR](https://github.com/SciRuby/daru-view/pull/98) #98):
GoogleCharts official JS does not provide any way to export the chart. However, we can have access to a PNG image of a chart (only corecharts and geocharts) using the getImageURI() method. By creating a dummy element, I have managed to export the chart in PNG format, however, it is difficult for other formats. I tried other formats (jpg and pdf) in this [PR](https://github.com/SciRuby/daru-view/pull/101) but they do not work in IRuby notebook (see this [blog](https://32teethglitter.wordpress.com/2018/06/24/gsoc-2018-coding-week-5-6/)).
![export](https://32teethglitter.files.wordpress.com/2018/06/download.png)

#### Handling Events in Google Charts ([PR](https://github.com/SciRuby/daru-view/pull/100) #100):
This feature provides a user with the facility to write their own javascript code in Google Charts in the form of events and listeners. This improves the interaction of the user with the visualization.
![Handling Events](https://32teethglitter.files.wordpress.com/2018/07/handling_events.png)

#### Move JS files to assets folder ([PR](https://github.com/SciRuby/daru-view/pull/102) #102, [PR](https://github.com/Shekharrajak/daru-data_tables/pull/18) #18 in daru-data_tables):
Refactored rake tasks to move dependent js and CSS files to the assets folder.

#### Add `access_row_tuples_by_indexs` in daru ([PR](https://github.com/SciRuby/daru/pull/463) #463 in daru):
Faced with a critical issue in daru-view unexpectedly as Travis was failing. This happened because a public method `access_row_tuples_by_indexs` was removed from the daru repository. This method was used in daru-view, so it needs to be reverted.
