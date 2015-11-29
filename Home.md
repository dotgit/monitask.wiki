# Monitask documentation
Monitask is a server performance monitoring software inspired by RRD and Munin tools but designed to be a lightweight, simpler and more flexible alternative.

The main difference is that all the presentation tasks are performed on the client, liberating the server resources for more useful tasks, like handling your database or serving web pages. This also limits the volume of additional software to install on the server, effectively reducing the requirements to vanilla PHP with standard mbstring extension.

After cloning Monitask into a folder of your choice, just create a datafile and you are ready to start collecting your metrics. The datafile is a regular CSV file so you'll be able to have a look at it at any moment.

To display information from the datafile run Monitask with the --template argument. This will output an HTML file which you may save to a web-accessible folder. This needs to be done only once, since all the subsequent exports will only generate json files needed to display graphs and statistics.

An HTML template file is created in a folder, then the static json files will be regenerated in the same folder

The collection and storing of metrics is done regularly