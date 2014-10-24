This guide explains how each element of the application works. For detailed information, please refer to source code.

### Main Window

Main window consist of menubar, single page and navigation buttons. Back button goes to previous page and next to next page.

### Login Page

Login page only checks if provided username and accesskey are correct. This is necessary step for searching players or updating application. If the login information is correct, application will switch to next page, otherwise, error will appear with possible explanation, like not authorized (which means wrong username and/or accesskey). If there's no explanation or just question marks, it means program couldn't fetch error message (i.e. no internet connection) or BBAPI is not working at the moment (server error).

### Grid Page

### Progress Page

### Summary Page