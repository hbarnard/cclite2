Cclite2 November 2026

Package release on 30th November 2026: SMS, QR. rough NFC and draft templates for FR,DE,ES, and ZH. Fairly smooth 15 minute Q&A install.

*Development code, package(s) are on sourceforge at https://sourceforge.net/projects/cclite2/ this is just a placeholder to redirect folks.* When Msoft bought this, we left.

This the second version of Cclite, based on Mojolicious, Postgresql and a native RESTful interface. 
It's designed as an engine rather than a web application, but an html interface is still provided.

Currently testing on Ubuntu 26. It will *not work* as a Windows native now
as Cclite used to (no apologies), it'll *probably* work with `cygwin`, WSL etc. 

The deb package install is or whatever the current deb version is: https://sourceforge.net/projects/cclite2/files/cclite2-0.2-1_all.deb/download
installation instructions in the Readme.

If you want to experiment with intertrading you will need rabbitmq: `https://www.rabbitmq.com/install-debian.html#apt`
We've chosen this, because it's stable and supports many of the pub/sub protocols. `SOAP` and cclite's registry <-> is gone 
as being clumsy, hard to debug and P2P only.  

That's it, for the moment. Watch this space.

