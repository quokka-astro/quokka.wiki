## Running on Gadi (NCI Australia)

Use openmpi/4.1.2 or newer.

It is currently *not* recommended to use async output (i.e., `amrex.async_out=1` is not recommended).

### Using VisIt

You can use VisIt in client/server mode with the following server-side [patch for the launcher script](https://gist.github.com/BenWibking/15645ff90819f2808fdb7a04b50b4a1e).

A host file is provided [here](https://gist.github.com/BenWibking/5fa4d6d419dd0adf5da0435e5057b335). You must change the username, project code, and server-side VisIt path.