# Overview
This document provides a specification for the proposed new `cko-grid`.

## Current flaws
The current `cko-grid` is incredibly cumbersome to use. Nobody currently at the company was involved in writing it and nobody knows how to use it properly. It is not documented at all and the `cko-grid` directive module and `gridFactory` module are both written in poor style and are very hard to read.

## Motivation
Due to more features being required in the Hub that need to make use of a grid, it is the perfect time to try write one from scratch. Additionally, it allows us to start writing [React](https://facebook.github.io/react/) components.

## Tech
Whilst the Hub is written using Angular, the new `cko-grid` will be written as a React component. It will integrate with the Hub using [ngReact](https://github.com/ngReact/ngReact).

# Spec
* The grid must 'look and feel' the same as the existing `cko-grid` to prevent any inconsistencies in user experience.
* The grid must support multiple methods of operation:
    * _basic_
        * This is as basic as it gets. The user specifies the source data array as an input and header names. The result is a basic grid that just has headers and the data is displayed row-by-row.
    * _sortable_
        * A _sortable_ grid provides the ability to specify which headers are sortable and what way they can be sorted (i.e. ascending, descending, both, or none). Clicking on a sortable header will automatically sort the grid based on that column. Clicking again will sort the column in the opposite direction (if supported).
    * _paginated_
        * A _paginated_ grid will have a pagination bar at the bottom of the grid that shows the following: number of results, current page of total pages, a show X/Y/Z number of results dropdown, buttons to go back/forward through results, the ability to go to a page of results.
    * _filterable_
        * A _filterable_ grid will provide the ability to filter results based on certain criteria. This will behave exactly the same as the existing filtering options in the current grid.
    * _searchable_
        * A _searchable_ grid will provide a text box to input a search string that will allow the user to search for entries in the grid.
    * _selectable_
        * A _selectable_ grid offers the ability to select one or many items in the grid to perform actions on.
    * _expandable_
        * An _expandable_ grid allows the ability for rows in the grid to be expandable/collapsible. For example, the expandable/collapsible rows in the deposits table in the Hub.
    * _datepicker_
        * A grid with a _datepicker_ will allow for grid results to be confined to the given date range.
* The grid functionality must be composable. _basic_ is the minimum requirement for a grid, assuming it doesn't have a custom formatting. i.e. I can have a _basic_ grid that is _sortable_ OR _sortable_ and _paginated_.
* On top of the previous requirement, the grid must also support custom formatting of data (see examples section for more information).

# Code examples

## Basic

In Angular template (Controller `TestController` as `$cmp`)
```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
    >
    </cko-grid>
```

In `TestController`
```javascript
    vm.headers = { name: 'Name', age: 'Age', favouriteFood: 'Favourite Food' };
    vm.data = [
      {name: 'Dave', age: 26, favouriteFood: 'chocolate'}
    ];
```

This is most basic usage of the grid.

## Sorting

In Angular template (Controller  `TestController` as `$cmp`)
```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
    >
    </cko-grid>
```

In `TestController`
```javascript
    vm.headers = [
      {name: 'Name', asc: true, desc: true},
      {name: 'Age', asc: true},
      {name: 'Favourite Food'}
    ];
    vm.data = [
      {name: 'Dave', age: 26, favouriteFood: 'chocolate'}
    ];
```

* The `Name` column can be sorted in ascending or descending order.
* The `Age` column can be sorted in ascending order only.
* The `Favourite food` column can't be sorted in any order.

If a pagination config isn't provided, columns will not be sortable. However, you do not need to have a sorting config in order to have pagination.

## Pagination

In Angular template (Controller  `TestController` as `$cmp`)
```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
      data-url="http://dave.com/api/users"
    >
    </cko-grid>
```

In `TestController`
```javascript
    vm.headers = { name: 'Name', age: 'Age', favouriteFood: 'Favourite Food' };
    vm.data = [
      {name: 'Dave', age: 26, favouriteFood: 'chocolate'}
    ];
```

## Filtering
In Angular template (Controller `TestController` as `$cmp`)
```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
      data-url="http://dave.com/api/users"
    >
    </cko-grid>
```

In `TestController`
```javascript
    vm.headers = [
      {name: 'Name', filterName: 'name'},
      {name: 'Age'},
      {name: 'Favourite Food', filterName: 'favouriteFood'}
    ];
    vm.data = [
      {name: 'Dave', age: 26, favouriteFood: 'chocolate'}
    ]
```

In this example, the `Name` and `Favourite Food` columns will be filterable. The `filterName` value will be what is sent to the API for filtering via querystring parameters.

If a pagination config isn't provided, columns will not be filterable. However, you do not need to have a filtering config in order to have pagination.

## Searching

In Angular template (Controller `TestController` as `$cmp`)
```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
      data-url="http://dave.com/api/users"
      search="true"
      search-query-parameter="search"
    >
    </cko-grid>
```

In `TestController`
```javascript
    vm.headers = { name: 'Name', age: 'Age', favouriteFood: 'Favourite Food' };
    vm.data = [
      {name: 'Dave', age: 26, favouriteFood: 'chocolate'}
    ];
```

This will add a text search box to the grid. Any text entered here will be sent to the `data-url` provided, associated with the query parameter provided (i.e. if the `data-url` is `http://dave.com/api/users` and `search-query-parameter` is `search` and we search for `cats` then the search will take place using `http://dave.com/api/users?search=cats` as the url that a HTTP GET is performed on). 

If a pagination config isn't provided, data will not be searchable. However, you do not need to have a filtering config in order to have pagination.

## Selecting

```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
      select-all="true"
      select-multiple="true"
      select-actions="$cmp.selection"
    >
    </cko-grid>
```

In `TestController`
```javascript
    vm.headers = { name: 'Name', age: 'Age', favouriteFood: 'Favourite Food' };
    vm.data = [
      {name: 'Dave', age: 26, favouriteFood: 'chocolate'}
    ];
    vm.selection = {
      actions: [
        {name: 'Delete', action: deleteStuff}
      ]
    };

    function deleteStuff(thingsToDelete) {
     // ...do stuff here
    }
```

The `selectAll` flag indicates whether the user can select all items in one click. If this is false, the user must check rows individually.

The `multiple` flag indicates whether or not multiple items can be selected at a time.

The `actions` array contains a list of objects that describe the name of the action and the function to call when the action is triggered from the action menu.

## Expandable

```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
    >
    </cko-grid>
```

```javascript
    vm.headers = { name: 'Name', age: 'Age', numberOfChildren: 'Number of Children' };
    vm.data = [{
      name: 'Dave', 
      age: 26, 
      favouriteFood: 'chocolate',
      expand: [{
        numberOfChildren: 0
      }]
    }, {
      name: 'Yann', 
      age: 18, 
      favouriteFood: 'milk',
      expand: 'http://yann.com/children'
    }, {
      name: 'Vlad', 
      age: 26, 
      favouriteFood: 'rainbows'
    }];
```

In this example, if an `expand` property is provided for an entry in the `data` array, the grid will display an expander icon for the row.

If the `expand` property is an array, it is assumed that the data for these expanded rows has already been retrieved and can be shown/hidden right away.

If the `expand` property is a string, the grid will perform a HTTP GET to the URL provided. If results are successfully retrieved, the rows will be displayed. The HTTP GET will only be performed once - i.e. if it have already done it once since the page has loaded, then it will not do it again until the page/view is reloaded. This is to save making unnecessary HTTP requests.

If no `expand` property is given, the expander will not display, and it will be assumed that there will be no expanded rows possible for this entry.

Potential improvements for the future might be to include a config option to allow for specific HTTP headers.

## Datepicker

```html
    <cko-grid 
      data="$cmp.data"
      headers="$cmp.headers"
      datepicker="true"
    >
    </cko-grid>
```

In `TestController`
```javascript
    vm.headers = { name: 'Name', age: 'Age', favouriteFood: 'Favourite Food' };
    vm.data = [
      {name: 'Dave', age: 26, favouriteFood: 'chocolate'}
    ];
```

The `datePicker` flag indicates whether a date picker component will be displayed. This allows the user to filter results based on a date (sent as [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format).
