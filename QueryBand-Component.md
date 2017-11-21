A Query widget that provides a UI wrapper for querying a 4D Database. This component provides a generic widget for querying and acting upon a list of records.

It allows for a user defined query form. It provides buttons for advanced query functionality and the ability to save, and reuse, queries. It also includes a button bar, which can have standard Add/Edit/Delete buttons plus user defined buttons.

The Query Band is simply a UI Component. It does not act when buttons are clicked, all it does is emit events when that happens. The user must subscribe to those events and act accordingly.

![](https://i.gyazo.com/7aa5115f90679bb58245c74f43d4184a.png)

### Query Band Buttons
The Query Band widget includes a customizable set of buttons that provide the following functionality:

* toggle query form

![](https://i.gyazo.com/bf5c03a758fbece31ca54332ceda8a62.gif)

* do an advanced query

![](https://i.gyazo.com/cf0bdd8770f7a0a4168074a943fad5f8.gif)

* save/reuse searches/sets

![](https://i.gyazo.com/6299238f3d8bcb57db50dd21183aeadb.gif)

* run query

![](https://i.gyazo.com/d9dfae9de17ad32e3a32a0017784fd11.gif)

* clear query form

![](https://i.gyazo.com/b5a5ec76c4a14e6aeef91048720a9104.gif)

* export grid contents to Excel

![](https://i.gyazo.com/75511b5f990bf13a7ab9e8f4414c4f0a.gif)

# Inputs
The Query Band Component's *selector* is **&lt;query-band&gt;**, and it has the following Input variables:
- **enableQBE**: enables the Advanced Query button; default is _true_
- **enableSETS**: enables the Save Searches/Sets button; default is _true_
- **enableExportGrid**: enables the Export To Excel button; default is _true_
- **enableButtonBar**: enables the Button Bar on the right hand side; default is _false_
- **enableAddRecord**: enables the Add button on the Button Bar; default is _false_
- **enableEditRecord**: enables the Edit button on the Button Bar; default is _true_
- **enableDeleteRecord**: enables the Delete button on the Button Bar; default is _false_
- **cascadeDeleteRecord**: the _delete_ is a cascade delete, when actioned; default is _false_

# Events
When any of the buttons on the Query Band are clicked, they generate events that user can subscribe to:
- **queryFromQBE**: Advanced Query button clicked
- **queryRefresh**: Refresh Query button clicked; if a Custom Query Form exists, this event's payload will come from the Custom Query Form's _currentQuery_ property 
- **queryExportGrid**: Export to Excel button clicked
- **queryManageSets**: Save/Reuse Searches/Sets button clicked
- **queryAddRecord**: Add button clicked
- **queryEditRecord**: Edit button clicked
- **queryDeleteRecord**: Delete button clicked

# Custom Query Form and Buttons
The QueryBand Component includes two child components, which allow Users to add a custom Query Form and Custom Buttons that will appear in the right place. Those children components are:

- **queryband**: that corresponds to the form area below the query buttons, and should be replaced by a user defined component form users can fill in to run a query on 4D; such component shall include a _currentQuery_ property that returns a **Query String** to be sent to 4D
- **custombuttonbar**: an area to the left of the Add/Edit/Delete buttons, which users can replace by a set of custom buttons

Here is an example on how to replace both Directives with user defined stuff:
```
<query-band [enableSort]="true" [enableQBE]="true" [enableButtonBar]="true" [enableAddRecord]="true" [enableDeleteRecord]="true">
   <queryband class="form-group">
      <features-queryband #customQueryBand class="form-group"></features-queryband>
   </queryband>
   <custombuttonbar>
      <button class="regularButton" style="width:120px;" (click)="checkFeature()">Analyze</button>
   </custombuttonbar>
</query-band>
```

and the resulting Query Band would look like this:

![](https://i.gyazo.com/26e256554b42c432f7e9658b413dcb3c.png)