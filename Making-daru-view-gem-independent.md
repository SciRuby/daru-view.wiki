We should have daru-view gem independent from 3rd party plotting gems (lazy_high_charts and googlevisualr), since now we have solved the problems like daru  dataframe/vector compatible plotting gem, that can work smoothly in any Ruby web application framework, IRuby notebook as well as terminal.

**Why?**
Because :

- we don't have much control over these gems and also we want to keep adding new features directly from HighCharts and Google Charts official sites.
- we have extended (overload and override) most of the methods from lazy_high_charts and googlevisualr, to make it compatible for IRuby notebook and all ruby frameworks or to add new chart features already presents in HighCharts and Google Charts.
- daru-view should be able to handle future chart types as well without (or very less) modifying code.

