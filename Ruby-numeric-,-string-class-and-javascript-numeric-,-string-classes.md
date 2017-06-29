Some research is needed to understand ruby and javascript classes for numeric , string, datatime. Since in google chart tool, we need to pass the `type` in the column of the table to generate the data table. 

Examples : 

```
    data_table = GoogleVisualr::DataTable.new
    data_table.new_column('string'  , 'Name')
    data_table.new_column('number'  , 'Salary')
    data_table.new_column('boolean' , 'Full Time Employee')
    # then rows will be added.
```

In ruby : 

```
Numeric is a base class for other, more specific, types of number objects.
For example:


puts 100.class         # Fixnum
puts (100.2).class     # Float
puts (100**100).class  # Bignum

```
Base class for these will be `Numeric`

```
irb(main):026:0> (100).is_a? Numeric
=> true
irb(main):027:0> (100.2).is_a? Numeric
=> true
irb(main):028:0> (100*100).is_a? Numeric
=> true
```
Simple way to check boolean : 
```
irb(main):041:0> b = true
=> true
irb(main):042:0> !!b == b
=> true
irb(main):043:0> b = 1
=> 1
irb(main):044:0> !!b == b
=> false
irb(main):045:0> b = 1.2
=> 1.2
irb(main):046:0> !!b == b
=> false
irb(main):047:0> b = 100*100
=> 10000
irb(main):048:0> !!b == b
=> false
```

To check string : 

```
irb(main):029:0> ('100*100').is_a? String
=> true
```