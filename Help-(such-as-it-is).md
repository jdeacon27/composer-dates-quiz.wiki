### Local versus remote

There are two modes of opertation: local file and remote source. Currently the only remote source is a Dropbox file.

I don't know how to (or even know if I want to) make the file available to all. So the file is - as I suspect is appropriate - personal.

It would appear that anyone would need to set up the app on Dropbox. It's what I had to do. Then you can download an access token.

Put the access token file in the same folder as the local file would have (has) gone; that's the same folder as the jar file. If the access token file is found then the Dropbox file is downloaded; otherwise, we go straight to loading the local file. (If the local file isn't found either, then there is a fatal error message.)

If edits are made (as far as the program can tell) then any downloaded file is uploaded at close. If for any reason the upload doesn't succeed, the local copy of the remote resource is left (currentlly that is `composers.dropbox.csv`).