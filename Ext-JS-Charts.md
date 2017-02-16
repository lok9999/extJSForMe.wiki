Charts - for visualization can be customized using Themes..
input - charts get data directly from a store, whenever store changes -> chart automatically changes

Parts of chart -? Store (has data), Array of Axes (has boundaries of displaying chart), 1 or more Series (to handle view rendering)

Step1: create store: (for that we need to create a model, here profile).

Ext.define('Weather', {
extend: 'Ext.data.Model',
fields: ['temp','date']
});


to hold all the model instances (either dynamically or inline), we need to create a store. This store will hold the collection of all the instances.

var weatherStore = Ext.create('Ext.data.Store', {
   model: 'Weather', 
   data: [
        { temp: 58, date: new Date(2017, 2, 2, 2) }, 
 { temp: 58, date: new Date(2017, 2, 2, 2) }, 
 { temp: 58, date: new Date(2017, 2, 2, 2) }, 
 { temp: 58, date: new Date(2017, 2, 2, 2) },
   ]
});

2. Create chart object upon the store ie. created in step 1

Ext.create('Ext.chart.Chart',{
     renderTo: Ext.getBody(),
     width: 400,
     height: 300,
     store: weatherStore 
});

Creating chart wont display anything on the UI. For displaying anything on the UI , we still have to configure axes and series

3. Configure the axes (X-axis, and Y-axis)

Ext.create('Ext.chart.Chart',{
    axes:[
       {
           title: 'Temperature',
           type: 'Numeric',
           position: 'left',
           fields: ['temp'],
           minimum: 0,
           maximum: 100
         },
         {
            title: 'Time',
            type: 'Time',
            position: 'bottom',
            fields: ['date'],
            dateFormat: 'ga'
}
]
});



4. Final step, configure the series: Series are responsible to visually represent the data points that are contained in the store. Here, we have only one series, but we can create as many series as we want.

Ext.create('Ext.chart.Chart', {
...
axes:[...],
series:[
{
type: 'line',
xField: 'date',
yField: 'temperature'
}
]
});


NOTE: For more styling options, we can use theme.

ex: Ext.create('Ext.chart.Chart', {
       ...
        theme: 'Green',
});
