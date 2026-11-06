* Commands that produce no output still wait for maxWait and are reported as a timeout (#11).
* Script paths containing spaces are not quoted (#23, #58).
* A real timeout can leave the session out of sync for subsequent commands.
* close() still relies on taskkill.exe outside Windows (#70).