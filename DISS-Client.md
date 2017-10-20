A graphical support client with a start page similar to Microsoft(R) Windows(TM) Help and Support Center programmed in Python fully integrated cleanly with all our Desktop Environments, that can fallback with most its core functionality to a text based interface. 

## Status
To Do.

# Frontends APIs

## UI
+ [[Curses|Module-Curses-UI]]  
+ [[GTK|Module-GTK-UI]]  
+ [[Readline|Module-Readline-UI]]  
+ [[QT|Module-QT-UI]]  

## Integrated tools
+ [[Bug Reporter|Module-Bug-Reporter]]   
+ [[Chat Client|DISS-Chat-Client]]
+ [[Screenshot Tool|Module-Screenshot-Tool]] 
+ [[Self-Help Diagnostics|Module-Self-Help-Diagnostics]] 

# Backend APIs

## Diagnostics
+ [[DISS Command Executor|Module-Backend-Command-Executor]]  
+ [[DISS Config File Checker|Module-Backend-Config]]  
+ [[DISS Diagnostic Tree Backend|Module-Backend-Diagnostic-Trees]]  
+ [[DISS Logs Backend|Module-Backend-Logs]]  

## Documentation
+ [[Debian Manpages Backend|Module-Backend-Manpages]]  
+ [[Debian Wiki Backend|Module-Backend-Wiki]]  

## Support
+ [[Debian Bug Tracking System (BTS)|Module-Backend-BTS]]  
+ [[Debian Chat (IRC)|DISS-Chat-Client]]  
+ [[Debian Forums|Module-Backend-Forums]]  
+ [[Debian Mailing Lists (l.d.o)|Module-Backend-Mailing-Lists]]  

## Tracking
+ [[DISS IRC Bot|Module-Backend-IRC-Bot]]  
+ [[DISS Tracker|Module-Backend-Tracker]]

# Other
It may simplify initial testing to have modules for picpaste.com and paste.debian.net but its still up for debate if these will be used in the long-term or if the [[Tracker|DISS-Tracker]] will store this data or only metadata pointing to various [[reports|Module-Reports]], bugs, forum threads, mailing-list threads, chat logs, etc. that belong to a particular issue.