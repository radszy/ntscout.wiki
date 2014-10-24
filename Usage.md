This guide explains how each element of the application works. For detailed information, please refer to source code.

### Main Window

Main window consist of menubar, single page and navigation buttons. Back button goes to previous page and next to next page.

Key navigation (applies to all pages):
* Next button reacts on Return (Enter)
* Back button reacts on Backspace
* Tab changes focus onto next element
* Spacebar presses current element with focus on

### Login Page

Login page only checks if provided username and accesskey are correct. This is a necessary step for searching players or updating application. If the login information is correct, application will switch to next page, otherwise, error will appear with possible explanation, i.e. not authorized (which means wrong username and/or accesskey). If there's no explanation or just question marks, it means program couldn't fetch error message (i.e. no internet connection) or BBAPI is not working at the moment (server error).

### Grid Page

On grid page you select countries you want to search in and nationalities of players you are looking for. To ease selection, you have few tools you can use: sorting, lookup (updates results on each key press), select all countries/nationalities, unselect all and show selected. Clicking on a desired country, shows search dialog.

Key navigation:
* CTRL+F puts focus on search bar
* CTRL+G puts focus on grid

Following shortcuts work only with grid having focus
* Right Arrow moves right in the grid
* Left Arrow moves left in the grid
* Up Arrow moves up in the grid
* Down Arrow moves down in the grid
* C selects highlighted country (with default parameters) as 'country to search in'
* N selects highlighted country (with default parameters) as 'nationality of player'
* CTRL+Spacebar popups search dialog for highlighted country

### Search Dialog

In search dialog you can specify the details of a search for the given country. If you want to search for players in this country, enable the first groupbox by clicking it's checkbox. This will allow you to choose in which divisions exactly you want to search. Keep in mind that, the more divisions you select, the more time it will take to gather data.

Total number of requests for each division (including bot teams):

1. (1 + 1 + 16) = **18**
2. (1 + 4 + 4 * 16) = **69**
3. (1 + 16 + 16 * 16) = **273**
4. (1 + 64 + 64 * 16) = **1089**
5. (1 + 256 + 256 * 16) = **4353**
6. (1 + 512 + 512 * 16) = **8705**

In practice, with the option 'search in bot teams'=no, numbers of requests for division 5 & 6 will be cut down drastically.

Once you are done with selecting divisions, you can save your selection as default. This is useful if you want to select all countries at once (via tool button) or select country through key navigation. Note that the selection will persist even if you close application.

Selecting desired player nationalities is similar, enable the second groupbox by clicking it's checkbox. The selection of parameters does **not** affect program speed. It's fine to set parameters range as broad as possible (you can always filter data in office application). Option 'save as default' in this groupbox works identical as the other one.

By clicking Ok, you apply the changes. Clicking cancel discards any changes.

### Progress Page

### Summary Page