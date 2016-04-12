# Stuff taken out of the odb 
Nobody likes the odb.
But it played a role in be the repository for parameters that are used in the analysis. These parameters should not be hardcoded as they potentially can change from experiment to experiment. 
Also, the ODB is part of MIDAS, which we are stuck with (granted it could be worse: it could be UK midas!)

However, since Phil's work on adding analysis software for ancilliary detectors, he added the config file to,
amongst other things, keep track of the channel and module numbers of the ADCs and TDCs connected to DSSSD's etc.
We started to migrate a lot of the other experimental parameters that used to be in the ODB to this config file.

This migration is not complete, so apologies for the problems you are still to experience.

The idea is to have nothing in the ODB that is experiment dependent. That way we can always use just
one ODB file and no longer suffer from the pesky commands such as this one whenever you forget to add or
delete a parameter from the odb:
[Analyzer,ERROR] [odb.c:9054:db_open_record,ERROR] struct size mismatch for "/Analyzer/Parameters/main" (expected size: 56, size in ODB: 192)
