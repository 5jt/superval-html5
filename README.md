superval-html5
==============

An experiment to explore converting the Superval Windows Forms GUI to HTML5.

The APL+Win GUI code relies on `⎕WI` and is generated from tables maintained in Excel workbooks.

This experiment uses Dyalog APL 20 to 

1.  read, parse and process a small table (exported to CSV) 
    and generate an HTML document with the same appearance and function
2.  use the HTML document in a browser to and a Jarvis web server on `localhost` 
    to handle an HTTP POST request and calculate the internal rate of return. 