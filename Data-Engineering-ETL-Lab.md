# A lab for Data Engineering

This lab does not rely on any external access that my break.

You have a Windows machine that has Logs currently being written to.

You have Python on these systems, and it has a module for extracting information from the Eventlog called **win32evtlog**.

See - https://www.blog.pythonlibrary.org/2010/07/27/pywin32-getting-windows-event-logs/   for more help.

In this task we want you to look at the data that you get from the event log, in particular the system and application logs (audit if you're up for it), and identify the key data that will be of use.

Data may be date and time, message, application or service that wrote the message.  There may be other data, so make sure you note your assumptions for using or not using the data.

We then want you to write the data into your Mongo database in a structured way that would allow someone to consume the data.