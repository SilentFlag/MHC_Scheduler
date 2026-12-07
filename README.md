# MHC Schedular
MHC Schedular is a web-based application for managing after hours shifts. Built with Python and Flask, it provides an intuitive UI for automatic assigning of after hour shifts as well as requests for particular days.

## Why did I build this
I built MHC Schedular as a proof of concept that shifts can be managed using software at the request of a business owner.

### Why aren't the passwords hashed?
It was specifically requested that the passwords be left in plain text within the database rather than hashed. I understand that this is a major security vulnerability but they said the app would be only accessible from with their LAN and the data that the app hosts is not sensitive.
