# A lab for Data Engineering

This lab does not rely on any external access that my break.

You have a Windows machine that has Logs currently being written to.

You have Python on these systems, and it has a module for extracting information from the Eventlog called **win32evtlog**.

See - https://www.blog.pythonlibrary.org/2010/07/27/pywin32-getting-windows-event-logs/   for more help.

In this task we want you to look at the data that you get from the event log, in particular the system and application logs (audit if you're up for it), and identify the key data that will be of use.

Data may be date and time, message, application or service that wrote the message.  There may be other data, so make sure you note your assumptions for using or not using the data.

We then want you to write the data into your Mongo database in a structured way that would allow someone to consume the data.

You should also ensure that you do not duplicate data, so your ETL script should ensure that it knows what the last time you stored data was so that you only pick up the missing data.

## Optional

Think about data cleansing.
- Are there repeated messages
- Are there services or applications that generate more messages than others
- What type of messages are being generated, errors, etc
- Can we MapReduce data that is repeated
- How might you define the MapReduced data, is it minute, hours, days of repeating?
- This might be another collection so that you have the complete data to work from

What about purging data after a number of days or weeks?
- MapReduce data beyond a certain time period
- How do you link this with existing mapReduced data?

# Using other data sources

Maybe you'd like to extract data from different sources and types and build a data product from that data.

Here is a list of free data sources around the world;

https://shellshockuk.com/the-best-free-data-sources-for-content/