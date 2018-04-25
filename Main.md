The main file for the project is TCCherryPickingMain.py. This file can be used to quickly load a newick file and run one of the algorithms on it. It is built to run from terminal with the following command line:

`python TCCherryPickingMain.py -f [filename.newick] -k [max retic number] (-inc/-dec/-clu) (-bin)`

* -inc makes it run TCSeqInc on the input or BTCSeqInc if -bin is also added
* -dec makes it run TCSeqDec on the input or BTCSeqDec if -bin is also added
* -clu makes it run TCSeqCluster on th input. This function currently has no binary version, so -bin does not work together with -clu

