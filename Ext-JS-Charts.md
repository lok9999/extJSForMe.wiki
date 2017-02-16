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