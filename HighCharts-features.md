
# HighStock

### API

To use [HighStock](https://www.highcharts.com/stock/demo), daru-view user just need to pass an additional option `chart_class` with its value as 'stock'.

For example:
![HighStock](https://32teethglitter.files.wordpress.com/2018/05/highstock.png)

### Examples
For more examples do visit the following links.
* HighStock - [Chart types](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/5db05fa4d46edb5861124dc5889892f5ebca841c/spec/dummy_iruby/Highstock%20-%20Chart%20types.ipynb)
* HighStock - [General](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/5db05fa4d46edb5861124dc5889892f5ebca841c/spec/dummy_iruby/Highstock%20-%20General.ipynb)
* HighStock - [Various Features](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/5db05fa4d46edb5861124dc5889892f5ebca841c/spec/dummy_iruby/Highstock%20-%20Various%20features.ipynb)
### How daru-view generates the JS code
Following are the steps to know how js code has been generated.
* Firstly, daru-view user will generate the Daru::View::Plot(data, options) object and will call `div`(for web frameworks and `show_in_iruby` for IRuby notebook).
* As `plotting_library` must already be set to :highcharts, transfer goes to [highcharts.rb](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts.rb) and then to the [display.rb](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/display.rb) (when the methods `div` and `show_in_iruby` are called).
* Now, in web frameworks ultimately [to_html](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/display.rb#L34) is called. In `to_html`

  * `load_dependences` is called to load the additional dependencies:
    
    * Modules will be loaded only if any dependencies are provided in `modules` option. These are the additional modules required to draw the chart apart from the ones loaded while setting the plotting_library. Once a `module` is loaded then there is no need afterwards to load it again.
    * If the HighMap is being drawn by the user, then the required map data will be extracted from options[:map][:chart].
  * `chart_class` is extracted and compared.
  * If `class_chart` equals `StockChart`, then [high_stock](https://github.com/michelson/lazy_high_charts/blob/master/lib/lazy_high_charts/layout_helper.rb#L13) method from lazy_high_charts is called.

* In Iruby notebook, ultimately `show_in_iruby` is called in display.rb. In `show_in_iruby`

  * Dependencies are similarly loaded if any.
  * Extracted `chart_class` is passed to [high_chart_iruby](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/layout_helper_iruby.rb#L3) method.
  * All of the code to generate js in IRuby notebook is present in [layout_helper_iruby.rb](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/layout_helper_iruby.rb).


--------

# HighMap

### API

To use [HighMap](https://www.highcharts.com/stock/demo), a daru-view user just need to pass an additional option `chart_class` with its value as 'map'.

For example:
![HighMap](https://32teethglitter.files.wordpress.com/2018/05/highmap_india.png)

### Examples
HighMaps additional official examples for each country can be found [here](https://code.highcharts.com/mapdata/).
For more examples do visit the following links.
* HighMaps - [Countries](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/5db05fa4d46edb5861124dc5889892f5ebca841c/spec/dummy_iruby/HighMaps%20-%20Countries%20with%20data%20as%20DataFrame.ipynb)
* HighMaps - [General](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/5db05fa4d46edb5861124dc5889892f5ebca841c/spec/dummy_iruby/HighMaps%20|%20General.ipynb)
* HighMaps - [Series type](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/5db05fa4d46edb5861124dc5889892f5ebca841c/spec/dummy_iruby/HighMaps%20|%20Series%20Types.ipynb)
* HighMaps - [Dynamic](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/5db05fa4d46edb5861124dc5889892f5ebca841c/spec/dummy_iruby/HighMaps%20-%20Dynamic.ipynb)

### How daru-view generates the JS code
Following are the steps to know how js code has been generated.
* Firstly, daru-view user will generate the Daru::View::Plot(data, options) object and will call `div`(for web frameworks and `show_in_iruby` for IRuby notebook).
* As `plotting_library` must already be set to :highcharts, transfer goes to [highcharts.rb](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts.rb) and then to the [display.rb](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/display.rb) (when the methods `div` and `show_in_iruby` are called).
* Now, in web frameworks ultimately [to_html](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/display.rb#L34) is called. In `to_html`

  * `load_dependences` is called to load the additional dependencies:
    
    * Modules will be loaded only if any dependencies are provided in `modules` option. These are the additional modules required to draw the chart apart from the ones loaded while setting the plotting_library. Once a `module` is loaded then there is no need afterwards to load it again.
    * If the HighMap is being drawn by the user, then the required map data will be extracted from options[:map][:chart].
  * `chart_class` is extracted and compared.
  * If `class_chart` equals `Map`, then `high_map` method is called to generate the js.

* In Iruby notebook, ultimately `show_in_iruby` is called in display.rb. In `show_in_iruby`

  * Dependencies are similarly loaded if any.
  * Extracted `chart_class` is passed to [high_chart_iruby](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/layout_helper_iruby.rb#L3) method.
  * All of the code to generate js in IRuby notebook is present in [layout_helper_iruby.rb](https://github.com/SciRuby/daru-view/blob/master/lib/daru/view/adapters/highcharts/layout_helper_iruby.rb).

### TODOs (Challenges faced - Refer this [comment](https://github.com/SciRuby/daru-view/pull/92#issuecomment-397804159 ))
* If the user provides modules again then it will be loaded again (no matter if it's already been loaded). Similarly, map data is loaded again. So, there is a need to optimize this loading of dependent js files by implementing some appropriate design pattern (like proxy design) to load the modules and map data in HighCharts. Refer this [comment](https://github.com/SciRuby/daru-view/pull/92#discussion_r192598853).
* As HighCharts supports multiple series in a single chart, we can add a feature to visualize multiple Daru::DataFrame and Daru::Vector in a single chart (Need to think how user will provide the data - maybe in the series format or some other).
* Due to a large number of map data, js files have been increased tremendously which makes the gem bulky. Another way round is to completely switch to the online mode to load the js files.


--------

# Custom Styling CSS in HighCharts

### API
To use [custom styling CSS](https://www.highcharts.com/docs/chart-design-and-style/style-by-css) in HighCharts, a daru-view user needs to pass an additional option `css` in which he/she can specify the CSS to apply on that Chart as a String Array.

For example:
![css](https://32teethglitter.files.wordpress.com/2018/05/css0.png)

### Examples
To understand the usage of this feature, check out some more examples [here](http://nbviewer.jupyter.org/github/Prakriti-nith/daru-view/blob/4dd8a7569ba6f9a03f5c381bf0ff9a59a0b84c19/spec/dummy_iruby/HighCharts%20-%20Custom%20styling%20in%20CSS.ipynb).