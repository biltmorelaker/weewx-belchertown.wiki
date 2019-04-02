# Belchertown Charts #
## Introduction ##
A new methodology for defining and displaying charts has been implemented starting with Version 1.0 of the Belchertown WeeWX skin. This capability provides significantly increased flexibility. To achieve this flexibility and still allow customization to be retained across version upgrades, a new file will be used to define the graphs displayed on the web pages output by the Belchertown.

This file, **graphs.com**, will be located in the **skins/Belchertown** directory and can be modified to define the graphs and charts displayed on the **main** web page as well as the *Today*, *Week*, *Month* and *Year* **"Graphs"** pages.

Although specifying and defining the graphs and charts displayed can seem complex at first, the good news is that even if **graphs.com** does not exist, a default set of graphs will be displayed. Editing **graphs.com**, though, will allow you to define the charts shown, their order and their appearance. The following sections of this document will describe:

- [Belchertown Graphics Quick Start Guide](#quickstart)
- [Capabilities of the new charting methodology built into Belchertown](#capabilities)
- [The key files used for defining plots](#keyfiles)
- [The structure of the **graphs.com** file](#filestructure)
- [The syntax used to define the plots displayed](#syntax)
- Examples of plot definitions
- Tips for displaying some more complicated plots
- How to ask for help if you encounter problems

<a name=quickstart></a>
## Quick Start ##

The Belchertown skin charting system is extremely powerful and flexible. However it is set up so that to get going with it upon installation of the skin, a set of standard graphs will automatically be generated. If you **don't** want **any** graphs generated (not sure why you'd want to do that :confused:), just add `highcharts_enabled = 0` in the `[[Belchertown]] [[[Extras]]]` *stanza* of weewx.conf.

To enable changing the specific observations graphed, their order or details such as type of plot or color of the lines on the charts shown, first make a copy of **graphs.conf.example** and name it **graphs.conf**. This can be done by typing `sudo cp graphs.conf.example graphs.conf` while in the skins/Belchertown directory.

The **graphs.conf.example** (and **graphs.conf** copy of it) have a series of comments at the beginning of the file describing the layout and structure of the file, as well as some of the options you can specify within it.

If you make a mistake changing items in the **graphs.conf** file, you may end up with no graphs being generated. In this case, you can always just delete the file and make a fresh copy of it from **graphs.conf.example**.

<a name="capabilities"></a>
## Capabilities ##

1. Define the timeframe for the graph so it will begin either a specific number of seconds prior to current time, or to start at the beginning of the current day, week, month or year.
2. Choose the order of the graphs displayed.
3. Define the name of the graph.
4. Choose the observation to be plotted (any observation stored in the weewx archive database).
5. Plot multiple observations on a single graph.
6. Specify the type of plot that is graphed (line, spline, area, areaspline, scatter, column, etc.).
7. Specify the color of the plotted observation.
8. Specify which y-axis (left or right) is associated with the plotted observation.
9. Display a special radial wind rose plot that shows the percentage of time  wind was blowing from each of sixteen directions over the plot's duration.

<a name="keyfiles"></a>
## Key Files ##

There are 2 new files related to the new graphing capabilities of the Belchertown skin that users need to be aware of. They are **graphs.conf.example** and **graphs.conf**. Both are located in the Belchertown skins directory. This is typically /etc/weewx/skins/Belchertown in Linux systems where WeeWX was installed using a package via DEB or RPM. For implementations of WeeWX that used setup.py, the files are located in /home/weewx/skins/Belchertown.

Upon installation, **graphs.com.example** is placed in the skins/Belchertown directory. **graphs.conf** does not exist until the user creates it in order to specify changes to the default graphs which are displayed. It is easiest to make a copy of copy of **graphs.conf.example** and name it **graphs.conf** (*e.g.* by typing `sudo cp graphs.conf.example graphs.conf`) while in the skins/Belchertown directory. *Note: If **graphs.conf** does not exist, the default graphs defined in **graphs.conf.example** are displayed on the Belchertown web pages.*

<a name="filestructure"></a> 
## File Structure ##

The file structure of both **graphs.conf.example** and **graphs.conf** are the same and straight-forward. Comment lines are preceded by the `#` symbol. 

At the beginning of the file are detailed comments outlining the chart types and options, a description of the **rainTotal** observation, some tips and tricks, and a description of the Settings options available.

Next come the actual settings for the graphs on each of the four "Graphs" pages: Today (including graphs on the main web page); Week; Month; and Year. These are each located under a corresponding section *stanza* ([day], [week], [month] and [year]).

That's it - very easy to understand! Just note that the syntax of the settings must be carefully followed. That syntax is described in the next section of this document.

<a name="syntax"></a>
## Syntax within graphs.conf  ##

The four *stanzas*: [day], [week], [month] and [year] ***must*** be present and cannot be renamed.

Under each of the four *stanzas* noted above is a series of stanzas for the graphs to be plotted.


- Chart group: this is the name of the json file. Day, week, month and year must stay [day], [week], [month], [year]. 
- Chart group default options: if a chart within the group do not specify an option, it’ll inherit this option.
- Chart ID: this is for highcharts and can be anything we want. I chose chart1, chart2, chart3 for initial, but we could use “raingraph” for example. 
- Under the chart ID are the chart-level options such as title, yAxis parameters, etc.
- Under that are the observations in which to chart. These are case-sensitive and must match the name of the observation in the archive schema. For example outTemp and inTemp.
- Under the observation are specific overrides, such as color, zIndex, name.
- Name shows up in the chart legend. If name is omitted, the default weewx name will be applied. For example instead of default “Outside Temperature”, you can specify just “Temperature” with the name option. 

![Infographic](https://github.com/biltmorelaker/weewx-belchertown/blob/lab/assets/Graphs.org.structure.png)

The syntax of the *stanzas* within **graphs.conf** file ***must*** be carefully followed. If the graphs fail to load, check the syntax for errors. If worse comes to worse, delete **graphs.conf**, ensure that the graphs display with only **graphs.conf.example**. If so, create a fresh version of **graphs.conf** by copying **graphs.conf.example** and try again.