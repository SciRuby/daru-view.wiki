## Why should I use daru-view ? 

daru-view is plugin gem for [daru](https://github.com/SciRuby/daru) (daru (Data Analysis in RUby) is a library for storage, analysis, manipulation and visualization of data in Ruby). daru is working pretty good, as the data analysis tool and we can see the charts , table in iruby notebook. But still we need better plotting libraries in daru. Currently daru uses the nyaplot, gruff plotting libraries. 

If we want to plot charts in webpages (mostly we will be working on Rails/Sinatra/Nanoc ruby frameworks), then daru plotting system don't provide that functions. Also we want a better plotting system that can generate most of the charts and more interactive.  

daru-view comes into picture, this time , which can generate data tables and charts in iruby notebook as well as webpages. It can work smoothly in Rails/Sinatra/Nanoc web frameworks and I hope it can work in other ruby frameworks as well, since daru-view is generating the html code and javascript code for the chart, which is basic need of the webpage.

## Why not use the plotting libraries directly? 

