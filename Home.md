The Octopussy project started as a way of exploring the Octopus Smart Energy API with a particular focus on half-hour pricing for grid import and export  

While there are several graphical views available for the current unit pricing (such as https://agile.octopushome.net/dashboard ) what was required for my own use was to know the optimum time to start a task of a known duration (to achieve the lowest price).
It was also desireable to check how much I would be saving compared to the standard fixed rate tariff, currently around 27p.

The basic functionality quickly evolved to capture historical pricing and consumption data and to provide summaries of usage over past days/weeks/months/years all of which is configurable via a properties file.

The project is pure java and the executable is a jar which runs unchanged on Windows or Linux providing a JRE is installed on those operating systems.

The view is rendered on the command line, so no fancy graphics are involved.
On Windows the cmd shell should have ANSI graphics enabled (just so that a few colours can be shown to highlight good times for import/export) and codepage 65001 set for UTF-8 compatibility (rather than default chcp 850).
The code is just as happy on a Raspberry Pi as it is a on a simple NUC running Windows 10.
There is no reason why it wouldn't run anywhere there is a JRE installed.

Have fun and take a look at the README at https://github.com/V999TEC/Octopussy



