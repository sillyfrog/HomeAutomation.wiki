# Getting things going

Initially I had to figure out how to got things up and running on my Mac.

The OpenHAB intro guide has a very high level overview, but practically I found it a PITA to get it going.

## Java on the command line

Initially I needed to get Java installed, and the current version. The default install from java.com is for web browsers. There is a `java` program that's installed as part of this (deep in library files), but the way the loader starts meant it could not find it. To get around this issue, installing the "JDK" was the solution (at the time of writing, from here: http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk ).

Once that was installed, I could run OpenHAB from the command line by going to the directory and running `./start.sh`.